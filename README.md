# AI Tool Store - Android APK

A mobile application that provides easy access to the AI Tool Store through a native Android wrapper.

## Overview

This Android application loads the AI Tool Store web application (https://aiappstore-5948h40.public.builtwithrocket.new) within a WebView, providing a seamless mobile experience.

## Features

- 📱 Native Android application
- 🌐 WebView-based access to AI Tool Store
- 🔗 Direct URL loading: `https://aiappstore-5948h40.public.builtwithrocket.new`
- 🎯 Back navigation support
- 📡 Full internet access enabled
- 🛡️ Secure mixed content handling

## Requirements

- Android SDK 21 (Lollipop) or higher
- Gradle 7.4.2 or compatible
- Android Studio (latest version recommended)
- Java 8 or higher

## Build Instructions

### Prerequisites

1. Install [Android Studio](https://developer.android.com/studio)
2. Set up Android SDK (API level 33 or higher recommended)
3. Clone this repository

### Building the APK

1. Open the project in Android Studio
2. Sync Gradle files (Android Studio will prompt you)
3. Go to **Build** → **Build Bundle(s) / APK(s)** → **Build APK(s)**
4. Wait for the build to complete
5. The APK will be generated at: `app/build/outputs/apk/debug/app-debug.apk`

### Building Release APK

1. Go to **Build** → **Build Bundle(s) / APK(s)** → **Build App Bundle(s)**
2. Or manually run: `./gradlew assembleRelease`
3. Sign the APK with your keystore when prompted

## Project Structure

```
.
├── app/
│   ├── src/
│   │   └── main/
│   │       ├── java/com/aitoolstore/app/
│   │       │   └── MainActivity.java       # Main activity with WebView
│   │       ├── res/
│   │       │   ├── layout/
│   │       │   │   └── activity_main.xml   # UI layout
│   │       │   ├── values/
│   │       │   │   ├── strings.xml        # String resources
│   │       │   │   ├── colors.xml         # Color palette
│   │       │   │   └── themes.xml         # App theme
│   │       │   └── mipmap/                # App icons
│   │       └── AndroidManifest.xml        # App configuration
│   ├── build.gradle                       # App-level build config
│   └── proguard-rules.pro                # Code obfuscation rules
├── build.gradle                           # Project-level build config
├── settings.gradle                        # Gradle settings
└── README.md                              # This file
```

## Configuration

### Changing the App URL

To point the app to a different URL, edit `app/src/main/java/com/aitoolstore/app/MainActivity.java`:

```java
String aiToolStoreUrl = "https://your-url-here.com";
```

### App Metadata

Edit the following files to customize the app:

- **App Name**: `app/src/main/res/values/strings.xml`
- **App Icon**: Replace images in `app/src/main/res/mipmap/`
- **App Theme**: `app/src/main/res/values/themes.xml`
- **Permissions**: `app/src/main/AndroidManifest.xml`

## Installation

### On Physical Device

1. Enable Developer Mode on your Android device
2. Connect via USB and enable USB Debugging
3. In Android Studio: **Run** → **Run 'app'**
4. Select your device

### Using ADB

```bash
adb install app/build/outputs/apk/debug/app-debug.apk
```

## Troubleshooting

### Build Fails

1. Ensure Android SDK is installed (API 33+)
2. Run `./gradlew clean` to clear cache
3. Rebuild with `./gradlew assembleDebug`

### App Crashes on Launch

1. Check internet connectivity
2. Verify the URL is accessible
3. Check logcat for error messages: `adb logcat`

### WebView Not Loading

1. Ensure `INTERNET` permission is granted in AndroidManifest.xml
2. Check if the URL is reachable from your network
3. Verify mixed content settings in MainActivity.java

## Dependencies

- AndroidX AppCompat: 1.6.1
- Material Components: 1.9.0
- ConstraintLayout: 2.1.4
- JUnit: 4.13.2 (testing)
- Espresso: 3.5.1 (testing)

## License

See LICENSE.md for details.

## Support

For issues or questions, please open an issue on GitHub.
