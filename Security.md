## Overview
> Security for this app operates at four levels:
1. **Authentication** - verifying who the user is
2. **Session Management** - keeping track of how long they-ve been authenticated
3. **Data Protection** - keeping stored credentials safe on the device 
4. **Transport Security** - protecting data in transit between the app and backend

---

### Authentication
#### **Email and Password**
Users register and log in with an email address and password. The password is never stored or transmitted in plain text - the backend hashes it with bcrypt before it ever touches the database. The flutter app sends the password over HTTPs only, so it is encrypted in transit and immediately discarded once the backend responds. 

> On a successful login or registration the backend returns a **JSON Web Token (JWT)**. This token is the app's proof of identity for every subsequent request. 

#### **JSON Web Token (JWT)**

A JWT is a digitally signed string that encodes the user's ID and an expiry timestamp. The backend signs it with a secret key - this means the token cannot be forged or tampered with without invalidating the signature.
**Token Properties:**
- Contains the user's UUID
- Signed with `JWT_SECRET` on the backend
- Expires after **7 days**
- Sent in the `Authorization: Bearer <token>` header on every protected API request

> When a token expires the backend returns a `401 Unauthorized` response. The `AuthProvider.checkAuth()` method detects this, clears the stored token, and routes the user back to the login screen. 

---

### Secure Token Storage
The JWT is stored on the device using `flutter_secure_storage` - not in plain `SharedPreferences`. The difference matters... 
| Storage | Encryption | Risk |
|---------|-------------|-------------|
`SharedPreferences` | None - plain text | Anyone with file access can read the token
`flutter_secure_storage` | Android Keystore encryption | Token is encrypted at the OS level 

> **Android Keystore** system encrypts the token before writing it to disk. The encryption key is hardware backed on supported devices, meaning it cannot be extracted even with root access

The token is written on login, read on every API call by `ApiClient`, and deleted on logout or account deletion.  

---

### AuthGate
`main.dart` contains an **AuthGate** widget that runs on every app launch. It is the single entry point that decides where the user goes based on their authentication state. 

### Flow 
---

<img width="339" height="606" alt="Bones-Security drawio" src="https://github.com/user-attachments/assets/18eaf9a1-447f-41df-a73c-5d528da55bd0" />


---

#### **Token Verification**
`checkAuth()` does not just check if a token exists - it verifies the token is still valid by making a request to `/api/profile`. If the backend returns `401` the token has expired and is cleared immediately. This prevents a scenario where an old stored token could be used to access the app after it should have expired. 
> If the network is unreachable during `checkAuth()` the app fails open - it keeps the user logged in rather than logging them out due to connectivity issues. This is intentional since a network error does not mean the token is invalid. 

---

### Biometric Authentication
Biometric login is an optional second layer of protection on top of JWT authentication. It does not replace the JWT - it acts as a device-level lock that prevents someone with physical access to the phone from opening the app

#### How it works
1. The user enables biometric in Settings
2. `BiometricService.authenticate()` is called - this shows the system fingerprint or PIN prompt
3. On success `BiometricService.saveLastAuthTime()` records the current timestamp
4. On subsequent app launch **AuthGate** checks if 15 minutes have passed since the last successful authentication 
5. If yes, **BiometricScreen** is shown and the user must authenticate again before reaching **MainScreen**

#### 15-minute session timer
The session timer is stored in **SharedPreferences** as a Unix timestamp. It is checked on every app launches by `BiometricService.needsAuthentication()`

```
final diff = DateTime.now().millisecondsSinceEpoch - lastAuth;
return diff > 15 * 60 * 1000; // 15 minutes in milliseconds
```

If the user authenticates successfully the timer resets. If biometric fails the user is shown a retry button and a "Log in with email instead" option — they are never silently denied access.

#### Biometric vs PIN fallback
**local_auth** is configured with `biometricOnly: false` which means if fingerprint fails or is unavailable the system automatically falls back to the device PIN or pattern. This ensures the feature remains usable even if the fingerprint sensor is dirty, wet, or unavailable.


**What biometric protects against**
> - Someone picking up an unlocked phone and opening the app
> - Physical access to the device by someone who knows the screen lock

**What biometric does not protect against**
> - A compromised JWT token being used from another device
> - Server-side data breaches — that is handled by the backend's bcrypt and SSL

--- 

### Transport Security
All communication between the Flutter app and the backend uses HTTPS — HTTP over TLS. This means:
- All data is encrypted in transit and cannot be read by anyone intercepting network traffic
- The server's identity is verified by its SSL certificate — the app cannot be tricked into sending data to a fake server
- JWT tokens sent in request headers are protected by the same encryption

**ApiClient** always uses the production HTTPS URL in release builds. The local development URL (`http://10.0.2.2:3000`) is only used when `AppConfig.useLocalBackend = true` which must be set to `false` before building a release APK.

---

### API Request Security
Every protected API request goes through ApiClient which automatically:

1. Reads the JWT from encrypted storage
2. Attaches it to the `Authorization: Bearer <token> header`
3. Enforces a 10-second timeout — returning a 408 response rather than hanging indefinitely

This means JWT injection happens in exactly one place. There is no risk of accidentally making an unauthenticated request to a protected endpoint.

---

### Logout and Account Deletion
**Logout**
Calling `AuthProvider.logout()`

1. Deletes the JWT from `flutter_secure_storage`
2. Sets `isLoggedIn = false`
3. Navigates to **LandingScreen** removing all previous routes

The JWT is gone from the device immediately. Even if someone recovered the token string from memory it would still expire on the backend within 7 days.

**Account deletion**
Calling `ProfileApi.deleteAccount()`
1. Sends `DELETE /api/profile` to the backend
2. The backend deletes the user and all associated data via CASCADE
3. `AuthProvider.logout()` is called — JWT cleared, routed to LandingScreen

There is no soft delete — account deletion is permanent and immediate.

---

### `AuthProvider` (`providers/auth_provider.dart`)
Manages authentication state across the entire app.

| Method | Description |
|--------|-------------|
| `checkAuth()` | Reads stored JWT, verifies with backend, sets `isLoggedIn` |
| `login(email, password)` | Calls login API, stores JWT, sends FCM token |
| `register(email, password)` | Calls register API, stores JWT, sends FCM token |
| `logout()` | Clears JWT from secure storage, sets `isLoggedIn = false` |

---
### Security Checklist

| Protection | Implementation | Status |
|-----------|---------------|--------|
| Encrypted token storage | `flutter_secure_storage` + Android Keystore | ✅ |
| Token expiry | JWT expires after 7 days | ✅ |
| Token verification on launch | `checkAuth()` calls `/api/profile` | ✅ |
| Biometric device lock | `local_auth` with PIN fallback | ✅ |
| Session timeout | 15-minute inactivity timer | ✅ |
| Encrypted transport | HTTPS/TLS on all requests | ✅ |
| Single JWT injection point | `ApiClient` handles all headers | ✅ |
| Secure logout | JWT deleted from device storage | ✅ |
| Account deletion | Full CASCADE delete on backend | ✅ |
| Password never stored | Sent once over HTTPS, hashed by backend | ✅ |

