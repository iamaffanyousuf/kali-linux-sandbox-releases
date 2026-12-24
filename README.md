# Kali Linux Sandbox

**A Kali Linux sandbox environment for Android, powered by a web-based interface and Capacitor.**

Kali Linux Sandbox brings a Kali-inspired Linux environment experience to Android through a modern, mobile-friendly application.

Built with TypeScript and wrapped with Capacitor, the project aims to make a Linux sandbox interface accessible directly from an Android device.

> **Note:** This application is not automatically equivalent to a full native Kali Linux installation. Actual Linux command execution, filesystem access, and tool availability depend on the sandbox implementation.

## Features

- **Mobile-first experience** — Designed to work on Android devices.
- **Modern interface** — Built using TypeScript.
- **Android support** — Packaged as a native Android application using Capacitor.
- **Sandbox environment** — Provides an isolated environment interface.
- **Open development** — Source code and releases available through GitHub.

## Screenshots

<!-- Add application screenshots here -->

## Download

Download the latest Android APK from the project's GitHub Releases page.

**[Download Latest Release](../../releases/latest)**

### Installation

1. Download the latest APK.
2. Open the downloaded APK on your Android device.
3. Allow installation from unknown sources if Android asks.
4. Complete installation and launch Kali Linux Sandbox.

## Technology Stack

| Technology | Purpose |
|---|---|
| TypeScript | Application development |
| Capacitor | Android application wrapper |
| Gradle | Android build system |
| pnpm | Package management |

## Development Setup

### Prerequisites

- Node.js
- pnpm
- Android Studio
- Android SDK
- Java JDK

### Clone the repository

```bash
git clone YOUR_REPOSITORY_URL
cd kali-linux-sandbox
```

### Install dependencies

```bash
pnpm install
```

### Run development server

```bash
pnpm dev
```

### Build the application

```bash
pnpm build
```

### Android setup

```bash
pnpm exec cap add android
pnpm exec cap sync android
```

### Build APK

```bash
cd android
```

Windows:

```powershell
.\gradlew.bat assembleDebug
```

Release build:

```powershell
.\gradlew.bat assembleRelease
```

## Security & Disclaimer

This project is intended for educational, development, and sandbox experimentation purposes.

- The application should not be assumed to provide a complete Kali Linux operating system.
- Available functionality depends on the implemented sandbox backend.
- Users are responsible for ensuring their activities comply with applicable laws and regulations.

## Contributing

Contributions, bug reports, and feature suggestions are welcome.

Feel free to open an issue or submit a pull request.

## License

See the [LICENSE](LICENSE) file for licensing information.
