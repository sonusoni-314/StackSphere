# Setup Guide

This guide covers the tools, backend, and steps needed to run StackSphere locally.

## Requirements

- Flutter SDK installed and available on your `PATH`
- A Dart SDK version allowed by the project: `>=2.18.2 <3.0.0` (see [`pubspec.yaml`](pubspec.yaml))
- A running instance of the companion Node.js and MongoDB backend
- For Android builds: Android Studio and the Android SDK
- For iOS builds: macOS with Xcode and CocoaPods

The backend source and its installation instructions are in the [question-answer API repository](https://github.com/akaanuzman/learn_node/tree/master/question-answer-api). Follow its instructions to install and start the backend and MongoDB.

## 1. Get the app

Clone the repository and enter the project directory:

```bash
git clone https://github.com/sonusoni-314/StackSphere.git
cd StackSphere
```

## 2. Configure the API address

The API client is in [`lib/core/helpers/api.dart`](lib/core/helpers/api.dart). Its current default is:

```dart
String baseUrl = "http://localhost:3030/api";
```

Change this URL if your backend is listening elsewhere. The address must be reachable from the device running the app:

- **Android emulator:** `localhost` refers to the emulator itself. To reach a backend on the development computer, use the emulator's host-loopback address (commonly `10.0.2.2`).
- **iOS simulator:** `localhost` can be used when the backend is running on the same Mac.
- **Physical device:** use the development computer's LAN IP address, and ensure the device and computer can reach each other.

Use HTTPS when connecting to a deployed backend.

## 3. Install Flutter dependencies

From the project directory, run:

```bash
flutter pub get
```

If Flutter reports a missing SDK or platform toolchain, run `flutter doctor` and follow its instructions.

## 4. Start the backend and app

Start the backend and MongoDB as described in the backend repository. Then launch the Flutter app:

```bash
flutter run
```

If more than one device is connected, list available targets with `flutter devices`, then choose one:

```bash
flutter run -d <device-id>
```

## 5. Run tests

Run the Flutter test suite from the project directory:

```bash
flutter test
```

## Troubleshooting

- **Requests fail:** confirm the backend is running and that `baseUrl` points to an address reachable from the selected device.
- **The app cannot connect using `localhost`:** use the appropriate emulator or physical-device address described above.
- **Flutter reports a version conflict:** check that the active Dart SDK satisfies the constraint in [`pubspec.yaml`](pubspec.yaml).
