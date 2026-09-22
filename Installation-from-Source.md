# Installation from Source

This guide explains how to build and run **ContractEnd** directly from the source code on Windows.

## 📋 Requirements

The application is currently developed and tested on:

* Windows 10
* Windows 11
* Flutter 3.47.4
* Dart 3.13.3
* Git

The project currently uses the following Dart SDK constraint:

```yaml
environment:
  sdk: ^3.13.2
```

A compatible Flutter installation is therefore required.

### Flutter

Verify your Flutter installation with:

```bash
flutter --version
```

The development environment used for the current version of ContractEnd is:

```text
Flutter 3.47.4
Dart 3.13.3
DevTools 2.60.0
```

Make sure that Windows desktop development is enabled:

```bash
flutter config --enable-windows-desktop
```

You can verify the development environment with:

```bash
flutter doctor
```

Any issues reported by `flutter doctor` should be resolved before building the application.

## 📥 Clone the Repository

Clone the repository using Git:

```bash
git clone https://github.com/darioszhub/ContractEnd.git
```

Enter the project directory:

```bash
cd ContractEnd
```

If you want to work with a specific branch, switch to it before continuing.


## 📦 Install Dependencies

Install all project dependencies with:

```bash
flutter pub get
```

The project uses several Flutter/Dart packages, including:

* `file_picker`
* `sqflite_common_ffi`
* `path_provider`
* `path`
* `flutter_desktop_notifications`
* `flutter_secure_storage`
* `http`

The exact versions resolved for the project are defined in `pubspec.lock`.

## ▶️ Run the Application

To run ContractEnd in Windows development mode:

```bash
flutter run -d windows
```

Flutter will compile the Windows application and launch it.

## 🏗️ Build a Release Version

To create a Windows release build:

```bash
flutter build windows --release
```

The generated application will be located in:

```text
build\windows\x64\runner\Release\
```

The entire contents of this directory are required to run the compiled application correctly.

The executable is:

```text
contractend.exe
```

## 🤖 Gemini Configuration

ContractEnd can optionally use **Google Gemini** to analyze PDF contracts and automatically extract information from them.

Gemini is **not required** to run the application.

The API key can be configured directly from:

```text
Impostazioni → Gemini
```

The API key is stored using the application's secure storage mechanism and is not stored directly in the source code.

## 🔔 Notifications

ContractEnd includes a notification system for contract expiration dates.

Notifications can be configured from:

```text
Impostazioni → Notifiche
```

Available notification intervals include:

* 90 days before expiration
* 60 days before expiration
* 30 days before expiration
* 15 days before expiration
* 7 days before expiration
* 1 day before expiration
* On the expiration date
* For already expired contracts

Notifications can also be enabled or disabled globally.

## 💾 Application Data

ContractEnd stores its local application data in the Windows user's roaming application data directory.

The default location is:

```text
C:\Users\YOUR_USER\AppData\Roaming\com.example\ContractEnd
```

Replace `YOUR_USER` with the name of the current Windows user.

The directory contains the application's local data, including:

### Database

The SQLite database used by ContractEnd is stored inside the application data directory.

### Secure Storage

The `secure_storage.dat` file is used for data managed through the application's secure storage system, including the Gemini API key.

### Documents

The `documents` directory contains the PDF documents associated with contracts.

Unlike storing only the original file path, ContractEnd copies the selected PDF documents into this application-managed directory.

The resulting structure is approximately:

```text
C:\Users\YOUR_USER\AppData\Roaming\com.example\ContractEnd\
│
├── contractend.db
├── secure_storage.dat
└── documents\
    ├── document1.pdf
    ├── document2.pdf
    └── ...
```

The SQLite database is automatically created as:

```text
contractend.db
```

## 🗄️ SQLite Database

ContractEnd uses SQLite for local data persistence.

The database is created automatically when the application starts and does not require an external database server.

No separate database installation is required.

## 📄 PDF Documents

PDF documents associated with contracts are managed locally by ContractEnd.

When a document is selected, the application stores a copy inside its `documents` directory.

This allows the application to continue managing the document even if the original file is moved or deleted from its original location.

## 🧪 Running Tests

The project includes Flutter widget tests.

Run the test suite with:

```bash
flutter test
```

## 🔍 Useful Development Commands

Check the Flutter environment:

```bash
flutter doctor
```

Check the installed Flutter version:

```bash
flutter --version
```

Install dependencies:

```bash
flutter pub get
```

Run the application:

```bash
flutter run -d windows
```

Run tests:

```bash
flutter test
```

Build the Windows release:

```bash
flutter build windows --release
```

Check for outdated dependencies:

```bash
flutter pub outdated
```

## ⚠️ Important Notes

* ContractEnd is currently a Windows desktop application.
* SQLite is used as a local database; no external database server is required.
* Gemini integration is optional and requires a valid Gemini API key.
* The Gemini API key should be configured through the application settings rather than hard-coded into the source code.
* Application data is stored locally under the Windows user's roaming application data directory.
* PDF files are copied into the application's managed `documents` directory.
* Third-party packages remain subject to their respective licenses.

## 📄 License

The ContractEnd source code is distributed under the **MIT License**.

Third-party packages and libraries used by the project remain subject to their respective licenses.
