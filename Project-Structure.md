## Structure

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

