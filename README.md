# StackSphere

StackSphere is a Flutter question-and-answer app inspired by community Q&A platforms. Users can create questions, share answers, like posts, and manage their profile.

## Features

- Register, sign in, and recover or reset a password
- Browse questions and view their answers
- Create, edit, and delete questions
- Add, edit, and delete answers
- Like questions and answers
- View and edit a user profile
- Store authentication tokens with secure storage

## Built with

- **Flutter** and **Dart**
- **Provider** for state management
- **MVVM-style** separation of views, view models, and models
- **Dio** for HTTP requests
- **flutter_secure_storage** for on-device token storage

## Requirements

- Flutter SDK with a Dart version allowed by `pubspec.yaml` (`>=2.18.2 <3.0.0`)
- The companion Node.js and MongoDB backend running locally or at a reachable URL

The backend source and setup instructions are available in the [question-answer API repository](https://github.com/akaanuzman/learn_node/tree/master/question-answer-api).

## Getting started

1. Clone this repository and open the project directory.
2. Set up and start the backend using its installation instructions.
3. Configure the API URL in [`lib/core/helpers/api.dart`](lib/core/helpers/api.dart). It currently defaults to:

   ```dart
   String baseUrl = "http://localhost:3030/api";
   ```

   Use an address reachable from the device or emulator running the app.

4. Fetch dependencies and launch the app:

   ```bash
   flutter pub get
   flutter run
   ```

## Run tests

```bash
flutter test
```

## Project structure

```text
lib/
  core/       Shared API, navigation, theme, helpers, and utilities
  features/   Reusable feature-level components
  products/   App models, view models, and screens
  uikit/      Reusable UI elements
assets/       Images and localization resources
test/         Flutter tests
```

The app's state is managed with Provider. Screens are organized by feature, with view models handling presentation logic and models representing application data.
