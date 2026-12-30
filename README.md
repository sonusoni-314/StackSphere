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

- Flutter SDK installed and available on your `PATH`
- A Dart SDK version allowed by [`pubspec.yaml`](pubspec.yaml): `>=2.18.2 <3.0.0`
- The companion Node.js and MongoDB backend
- For Android builds: Android Studio and the Android SDK
- For iOS builds: macOS with Xcode and CocoaPods

The backend source and installation instructions are in the [question-answer API repository](https://github.com/akaanuzman/learn_node/tree/master/question-answer-api). Follow its instructions to install and start the backend and MongoDB.

## Getting started

### 1. Get the app

Clone this repository and enter the project directory:

```bash
git clone https://github.com/sonusoni-314/StackSphere.git
cd StackSphere
```

### 2. Configure and start the backend

Set up the backend and MongoDB by following the instructions in the [question-answer API repository](https://github.com/akaanuzman/learn_node/tree/master/question-answer-api).

The API client in [`lib/core/helpers/api.dart`](lib/core/helpers/api.dart) currently uses:

```dart
String baseUrl = "http://localhost:3030/api";
```

Change this URL if your backend is listening elsewhere. It must be reachable from the device running the app:

- **Android emulator:** `localhost` refers to the emulator itself. To reach a backend on the development computer, use the emulator's host-loopback address (commonly `10.0.2.2`).
- **iOS simulator:** `localhost` can be used when the backend is running on the same Mac.
- **Physical device:** use the development computer's LAN IP address, and ensure the device and computer can reach each other.

Use HTTPS when connecting to a deployed backend.

### 3. Install dependencies and run

From the project directory, fetch dependencies:

```bash
flutter pub get
```

If Flutter reports a missing SDK or platform toolchain, run `flutter doctor` and follow its instructions. Start the app with:

```bash
flutter run
```

If multiple devices are connected, list them with `flutter devices` and choose one:

```bash
flutter run -d <device-id>
```

## Run tests

```bash
flutter test
```

## Future improvements

- **Environment-based API configuration:** support separate development, staging, and production endpoints instead of editing the API URL in source.
- **More ways to explore questions:** add sorting, topic filters, and pagination alongside the existing title search.
- **Broader test coverage:** add focused unit, widget, and integration tests for authentication and question-and-answer workflows.
- **More resilient networking:** improve request error handling, retry guidance, and feedback when the backend is unavailable.
- **Accessibility and localization:** expand language support and continue improving screen-reader labels, text scaling, and contrast.
- **Automated checks:** run formatting, analysis, tests, and platform build checks in CI.

## Troubleshooting

- **Requests fail:** confirm the backend is running and `baseUrl` points to an address reachable from the selected device.
- **The app cannot connect using `localhost`:** use the appropriate emulator or physical-device address described above.
- **Flutter reports a version conflict:** check that the active Dart SDK satisfies the constraint in [`pubspec.yaml`](pubspec.yaml).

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
