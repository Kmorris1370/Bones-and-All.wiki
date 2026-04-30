### `FcmService` (`services/fcm_service.dart`)
Initializes Firebase, requests notification permissions, and listens for foreground notifications. Call `FcmService.initialize()` once in `main()` before `runApp`.

### `BiometricService` (`services/biometric_service.dart`)
Handles fingerprint/PIN authentication and session timing.

| Method | Description |
|--------|-------------|
| `isAvailable()` | Returns true if biometric hardware is available |
| `authenticate()` | Shows system biometric prompt, returns success/failure |
| `saveLastAuthTime()` | Saves current timestamp to shared preferences |
| `needsAuthentication()` | Returns true if more than 15 minutes have passed |
| `isBiometricEnabled()` | Returns user's biometric preference |
| `setBiometricEnabled(bool)` | Saves user's biometric preference |