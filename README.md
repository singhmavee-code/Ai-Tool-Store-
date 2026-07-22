# AI Tool Store - Android APK

A mobile application that provides easy access to the AI Tool Store through a native Android wrapper.

## 📱 Overview

This Android application loads the AI Tool Store web application (https://aiappstore-5948h40.public.builtwithrocket.new) within a WebView, providing a seamless mobile experience with professional UI/UX.

## ✨ Features

- 📲 Native Android application (API 21+)
- 🌐 WebView-based access to AI Tool Store
- 🎬 Beautiful splash screen with gradient background
- 🔄 Refresh button to reload content
- 📤 Share functionality to promote the app
- 🔗 Open in browser option
- ⏳ Loading progress indicator
- 🎨 Material Design 3 theming
- 🔙 Full back navigation support
- 🚀 Release build ready for Google Play Store

## 🛠️ Tech Stack

- **Language:** Java
- **SDK:** Android 21 (Lollipop) - 33 (Tiramisu)
- **Build Tool:** Gradle 7.4.2
- **Framework:** AndroidX + Material Components
- **UI:** WebView + Native Android Components

## 📋 Requirements

- Android SDK 21 or higher
- Gradle 7.4.2 or compatible
- Android Studio (latest version recommended)
- Java 8 or higher
- Minimum 500MB free disk space

## 🚀 Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/singhmavee-code/Ai-Tool-Store-.git
cd Ai-Tool-Store-
```

### 2. Install Android Studio

Download from: https://developer.android.com/studio

### 3. Open Project

- Launch Android Studio
- Click "Open an Existing Project"
- Select the cloned folder
- Wait for Gradle sync

### 4. Build Debug APK

```bash
./gradlew assembleDebug
```

**Output Location:**
```
app/build/outputs/apk/debug/app-debug.apk
```

### 5. Build Release APK

#### Step 1: Create Keystore (First time only)

```bash
keytool -genkey -v -keystore release.keystore \
  -keyalg RSA -keysize 2048 -validity 10000 \
  -alias release_key
```

#### Step 2: Update keystore.properties

Edit `keystore.properties`:

```properties
storeFile=release.keystore
storePassword=YOUR_PASSWORD
keyAlias=release_key
keyPassword=YOUR_KEY_PASSWORD
```

#### Step 3: Build Release

```bash
./gradlew assembleRelease
```

**Output Location:**
```
app/build/outputs/apk/release/app-release.apk
```

## 📁 Project Structure

```
Ai-Tool-Store-/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/aitoolstore/app/
│   │   │   │   ├── MainActivity.java          # Main activity with WebView
│   │   │   │   └── SplashActivity.java        # Splash screen
│   │   │   ├── res/
│   │   │   │   ├── layout/
│   │   │   │   │   ├── activity_main.xml      # Main UI layout
│   │   │   │   │   └── activity_splash.xml    # Splash screen layout
│   │   │   │   ├── menu/
│   │   │   │   │   └── menu_main.xml          # Action menu items
│   │   │   │   ├── drawable/
│   │   │   │   │   ├── gradient_background.xml
│   │   │   │   │   ├── splash_background.xml
│   │   │   │   │   └── progress_bar_drawable.xml
│   │   │   │   ├── values/
│   │   │   │   │   ├── colors.xml             # Color definitions
│   │   │   │   │   ├── strings.xml            # String resources
│   │   │   │   │   └── themes.xml             # App themes
│   │   │   │   ├── mipmap/                    # App icons
│   │   │   │   └── AndroidManifest.xml        # App configuration
│   │   │   └── ...
│   │   └── ...
│   ├── build.gradle                           # App-level configuration
│   └── proguard-rules.pro                     # Code obfuscation rules
├── build.gradle                               # Project-level configuration
├── settings.gradle                            # Gradle settings
├── keystore.properties                        # Release signing config
├── .gitignore                                 # Git ignore rules
└── README.md                                  # This file
```

## 🔧 Configuration

### Change App URL

Edit `app/src/main/java/com/aitoolstore/app/MainActivity.java`:

```java
private static final String AI_TOOL_STORE_URL = "https://your-url-here.com";
```

### Customize App Branding

**App Name:**
```xml
<!-- app/src/main/res/values/strings.xml -->
<string name="app_name">Your App Name</string>
```

**App Icon:**
Replace files in `app/src/main/res/mipmap/`:
- `ic_launcher.png` (108x108)
- `ic_launcher_round.png` (108x108)

**App Theme:**
Edit `app/src/main/res/values/colors.xml` and `themes.xml`

### App Permissions

Current permissions (in `AndroidManifest.xml`):
- `INTERNET` - For web access
- `ACCESS_NETWORK_STATE` - For network detection

Add more if needed:

```xml
<uses-permission android:name="android.permission.CAMERA" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
```

## 📦 Installation

### On Physical Device

1. **Enable Developer Mode:**
   - Settings → About Phone → Tap Build Number 7 times

2. **Enable USB Debugging:**
   - Settings → Developer Options → USB Debugging

3. **Connect via USB:**
   - Connect phone to computer

4. **Run via Android Studio:**
   - Click "Run" or press `Shift + F10`
   - Select your device

### Using ADB (Command Line)

```bash
adb install app/build/outputs/apk/debug/app-debug.apk
```

### On Emulator

- Android Studio will automatically install on active emulator
- Go to Run → Run 'app'

## 🐛 Troubleshooting

### Build Fails

**Problem:** Gradle sync fails

**Solution:**
```bash
./gradlew clean
./gradlew assembleDebug
```

### App Crashes on Launch

**Problem:** App crashes immediately

**Solution:** Check logcat for errors:
```bash
adb logcat | grep aitoolstore
```

### WebView Not Loading

**Problem:** Blank white screen

**Solutions:**
1. Check internet connection
2. Verify URL is accessible
3. Check AndroidManifest.xml has INTERNET permission
4. Verify WebView settings in MainActivity.java

### Cannot Build Release

**Problem:** Release build fails

**Solution:**
1. Verify keystore file exists
2. Check keystore.properties has correct credentials
3. Ensure keystore file is in project root
4. Try: `./gradlew clean assembleRelease`

## 📊 Dependencies

```gradle
androidx:appcompat:1.6.1
com.google.android.material:material:1.9.0
androidx.constraintlayout:constraintlayout:2.1.4
```

## 🎯 Menu Actions

| Action | Function |
|--------|----------|
| 🔄 Refresh | Reload the current page |
| 📤 Share | Share app link via messaging apps |
| 🌐 Open in Browser | Open URL in default browser |
| ℹ️ About | Show app version and URL |

## 📈 Google Play Store Submission

### Before Publishing

1. ✅ Create a Google Play Developer account ($25 one-time)
2. ✅ Generate signed release APK
3. ✅ Create app listing with screenshots
4. ✅ Write compelling description
5. ✅ Set privacy policy
6. ✅ Configure pricing (free/paid)

### Steps

1. Go to [Google Play Console](https://play.google.com/console)
2. Create new app
3. Fill in app details
4. Upload signed release APK
5. Add content rating questionnaire
6. Review and submit

## 🔐 Security Considerations

- ✅ Keep keystore.properties private (in .gitignore)
- ✅ Use strong password for keystore
- ✅ Don't commit private keys to Git
- ✅ Verify HTTPS URLs are used
- ✅ Enable ProGuard for releases
- ✅ Test on multiple Android versions

## 📚 Resources

- [Android Developers](https://developer.android.com/)
- [Material Design](https://material.io/design/)
- [WebView Guide](https://developer.android.com/guide/webapps/webview)
- [Play Store Publishing](https://support.google.com/googleplay/android-developer/)

## 🤝 Support

For issues or questions:
1. Check the Troubleshooting section
2. Review Android Logcat output
3. Open an issue on GitHub
4. Contact: singhmavee@gmail.com

## 📄 License

See LICENSE.md for details.

## 🎉 You're All Set!

Your Android app is ready to build and deploy. Follow the Quick Start guide above to get started!

---

**Happy coding! 🚀**
