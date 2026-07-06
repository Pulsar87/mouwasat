# Flutter Login App

A simple Flutter application with a login page and a welcome page.

## Features

- **Login Page**: 
  - Email and password input fields with validation
  - Loading state during login simulation
  - Material Design 3 UI
  
- **Welcome Page**:
  - Success message after login
  - Logout button to return to login page

## Project Structure

```
flutter_login_app/
├── lib/
│   └── main.dart          # Main app with LoginPage and WelcomePage
├── pubspec.yaml           # Project dependencies
└── analysis_options.yaml  # Linter rules
```

## Getting Started

### Prerequisites

- Flutter SDK (3.0.0 or higher)
- Dart SDK

### Installation

1. Navigate to the project directory:
   ```bash
   cd flutter_login_app
   ```

2. Get dependencies:
   ```bash
   flutter pub get
   ```

3. Run the app:
   ```bash
   flutter run
   ```

## Usage

1. Enter a valid email (must contain @)
2. Enter a password (at least 6 characters)
3. Click "Sign In" to navigate to the welcome page
4. Click "Logout" to return to the login page
