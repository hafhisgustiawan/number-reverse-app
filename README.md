# Number Reverse App

A simple Flutter application that calculates the positive difference between a number and its reversed value.

## 📱 Features

- Input a whole number
- Reverse the number automatically
- Display the positive difference between the original number and reversed number
- Result always positive using absolute value
- Clean and responsive UI
- Clear button to reset input and result

## 🧮 Example

| Input | Reversed | Result |
|------|----------|--------|
| 21   | 12       | 9      |
| 30   | 3        | 27     |
| 120  | 21       | 99     |
| 1000 | 1        | 999    |

## 🛠 Tech Stack

- Flutter
- Dart
- Material 3

## 🚀 Getting Started

### Prerequisites

Make sure Flutter SDK is installed.

```bash
flutter doctor
```

### Run Project

```bash
flutter pub get
flutter run
```

### Build APK

```bash
flutter build apk
```

APK output:

```bash
build/app/outputs/flutter-apk/app-release.apk
```

## 📂 Project Structure

```bash
lib/
 └── main.dart
```

## 💡 Logic Overview

1. User enters a number  
2. Number is reversed using string manipulation  
3. App calculates:

```text
abs(original - reversed)
```

4. Result is displayed after pressing Submit

## 👨‍💻 Author

Developed as part of Flutter technical assessment.
