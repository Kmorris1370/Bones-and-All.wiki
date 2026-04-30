## `screens/`
> Contains one file per screen the user navigates to, keeping UI logic self-contained. 


| Screen | File | Description |
|---------|-------------|-------------|
Landing | `landing_screen.dart` | Entry point for unauthenticated users
Login | `login_screen.dart` | Email and password login
Register | `register_screen.dart` | New account creation, routes to onboarding
Onboarding | `onboarding_screen.dart` | First-run block selection
Notification Prompt | `notification_prompt_screen.dart` | First-run notification setup
Main | `main_screen.dart` | Dashboard — lists all blocks, drawer menu
Block Detail | `block_detail_screen.dart` | Options for a single block
Add Block | `add_block_screen.dart` | Create a new block with custom questions
Customize Block | `manage_question_screen.dart` | Edit the custom block after its been created
Questionnaire | `questionnaire_screen.dart` | Daily questionnaire form
Summary | `summary_screen.dart` | Review answers before confirming
Records | `records_screen.dart` | List of past log entries
Log Detail | `log_detail_screen.dart` | View a single log entry
Graphs | `graphs_screen.dart | Pain trend and frequency charts
Profile | `profile_screen.dart` | Display name, profile picture, logout
Settings | `settings_screen.dart` | Notifications and biometric settings
Biometric | `biometric_screen.dart` | Fingerprint/PIN auth gate
Manual | `manual_screen.dart` | Accordion-style FAQ and user guide
