## Structure
The app is organized into seven folders
> | Folder | Description |
> |---------|-------------|
> | api/ | Contains one file per backend resource. Each file knows how to talk to one part of the REST API, keeping all network logic out of the screens |
> | models/ | Defines the shape of data returned from the API, converting raw JSON into typed Dart objects the rest of the app can use safely |
> | providers/ | Manages global state (specifically authentication) so any screen can check login status without making an API call |
> | screens/ | Contains one file per screen the user navigates to, keeping UI logic self-contained |
> | services/ | Handles third-party integrations like Firebase and biometric authentication that don't fit neatly into API layer |
> | utils/ | Holds shared helpers like the debug logger |
> | widgets/ | Contains reusable UI components used across multiple screens, so they're built once and never duplicated |

```
lib/
├── main.dart                           # App entry point, AuthGate routing
├── theme.dart                          # AppColors — centralized color palette
├── config.dart                         # Environment config (prod/local)
├── api/
│   ├── api_client.dart                 # Shared HTTP client with JWT injection
│   ├── auth_api.dart                   # Register and login
│   ├── blocks_api.dart                 # Trackable blocks CRUD
│   ├── questions_api.dart              # Questions CRUD
│   ├── logs_api.dart                   # Daily log entries CRUD
│   ├── questionnaire_api.dart          # Questionnaire responses
│   ├── notifications_api.dart          # Notification preferences
│   └── profile_api.dart                # User profile management
├── models/
│   ├── block.dart                      # Block data model
│   └── question.dart                   # Question data model
├── providers/
│   └── auth_provider.dart              # Global auth state
├── services/
│   ├── biometric_service.dart          # Fingerprint auth + session timer
│   └── fcm_service.dart                # Firebase push notification init
├── utils/
│   └── logger.dart                     # Tagged debug logging
├── screens/
│   ├── landing_screen.dart             # Unauthenticated entry
│   ├── login_screen.dart               # Login form
│   ├── register_screen.dart            # Registration form
│   ├── onboarding_screen.dart          # First-run setup
│   ├── main_screen.dart                # Dashboard — lists all blocks
│   ├── block_detail_screen.dart        # Block options and notification toggle
│   ├── add_block_screen.dart           # Block and question creation
│   ├── questionnaire_screen.dart       # Daily questionnaire form
│   ├── summary_screen.dart             # Submission confirmation
│   ├── manage_questions_screen.dart    # Edit custom block
│   ├── records_screen.dart             # Historical log list
│   ├── log_detail_screen.dart          # Single log entry detail
│   ├── graphs_screen.dart              # Data visualization charts
│   ├── profile_screen.dart             # Profile management
│   ├── settings_screen.dart            # Notifications and biometric settings
│   ├── biometric_screen.dart           # Biometric auth gate
│   ├── notification_prompt_screen.dart # Notification permission request
│   └── manual_screen.dart              # Manual and FAQ
└── widgets/
    ├── auth_form.dart                  # Reusable login/register form
    ├── body_map_widget.dart            # 12-area interactive body selector
    └── tags_selector_widget.dart       # Multi-select tag chips

```

--- 

## Architecture 
> The app follows a layered architecture 
> - Each layer has one job and only talks to the layer directly below it
> - Each layer can change independently without breaking the others

```
Screen
  └── Provider (state)
        └── API class
              └── ApiClient (HTTP + JWT)
                    └── Backend REST API
```
### **Screen** - the visual layer 
What the user sees and interacts with. When something happens (a button tap, a form submission) the screen asks the next layer to handle it. The screen doesn't know or care how data is fetched or stored, it just displays what is recieves. 

### **Provider** - the state layer
Sits between screens and the API for anything that needs to be shared globally across the whole app. In this app the only provider is `AuthProvider` which tracks whether the user is logged in. Any screen can check `auth.isLoggedIn` without making an API call because the Provider already has the answer in memory. 

### **API Class** - the service layer
Each API class (BlocksApi, LogsApi, QuestionnaireApi etc.) knows how to talk to one specific part of the backend. It takes simple inputs like a block ID and returns clean Dart objects. It doesn't know about HTTP headers, tokens, or low-level network - it just says "get me this data."

### **API Client** - the network layer
The only place in the entire app that deals with raw HTTP. It reads the stored JWT token, attaches it to every request header automatically, sets timeouts, and returns the raw response. Every API class uses API Client - so JWT injection happens in exactly one place and nowhere else. 

### **Backend REST API** - the server
Receives the request, validates the JWT, queries PostgreSQL, and returns JSON. Lives entirely outside the Flutter app on Railway's servers.  