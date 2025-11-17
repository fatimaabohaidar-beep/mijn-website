# LuxeWardrobe Setup Guide 🚀

This guide will help you set up and run the LuxeWardrobe Flutter app on your local machine.

## Prerequisites

### 1. Install Flutter

**Windows:**
1. Download Flutter SDK from [flutter.dev](https://docs.flutter.dev/get-started/install/windows)
2. Extract the zip file to a location (e.g., `C:\src\flutter`)
3. Add Flutter to your PATH environment variable
4. Run `flutter doctor` to verify installation

**macOS:**
```bash
# Using Homebrew
brew install flutter

# Or download from flutter.dev
# Extract and add to PATH in ~/.zshrc or ~/.bash_profile
export PATH="$PATH:/path/to/flutter/bin"
```

**Linux:**
```bash
# Download Flutter SDK
cd ~/development
wget https://storage.googleapis.com/flutter_infra_release/releases/stable/linux/flutter_linux_3.x.x-stable.tar.xz
tar xf flutter_linux_3.x.x-stable.tar.xz

# Add to PATH in ~/.bashrc or ~/.zshrc
export PATH="$PATH:$HOME/development/flutter/bin"
```

### 2. Verify Flutter Installation

```bash
flutter doctor
```

This command checks your environment and displays a report. Install any missing dependencies.

### 3. Install Platform-Specific Tools

**For Android Development:**
- Install [Android Studio](https://developer.android.com/studio)
- Install Android SDK
- Set up an Android emulator or connect a physical device

**For iOS Development (macOS only):**
- Install [Xcode](https://apps.apple.com/us/app/xcode/id497799835)
- Install CocoaPods: `sudo gem install cocoapods`
- Set up iOS Simulator or connect a physical device

**For Web Development:**
- Install [Chrome](https://www.google.com/chrome/)

## Running the App

### Step 1: Navigate to Project Directory

```bash
cd /path/to/luxe_wardrobe
```

### Step 2: Get Dependencies

```bash
flutter pub get
```

This downloads all the required packages including Google Fonts.

### Step 3: Check Available Devices

```bash
flutter devices
```

You should see available devices/emulators/simulators.

### Step 4: Run the App

**On Android Emulator/Device:**
```bash
flutter run
```

**On iOS Simulator/Device (macOS only):**
```bash
flutter run -d ios
```

**On Chrome (Web):**
```bash
flutter run -d chrome
```

**On a Specific Device:**
```bash
flutter run -d <device-id>
```

### Step 5: Hot Reload

While the app is running:
- Press `r` to hot reload
- Press `R` to hot restart
- Press `q` to quit

## Building for Production

### Android APK

```bash
# Build release APK
flutter build apk --release

# Output: build/app/outputs/flutter-apk/app-release.apk
```

### Android App Bundle (for Google Play)

```bash
flutter build appbundle --release

# Output: build/app/outputs/bundle/release/app-release.aab
```

### iOS (macOS only)

```bash
flutter build ios --release

# Then open in Xcode to archive and upload to App Store
open ios/Runner.xcworkspace
```

### Web

```bash
flutter build web --release

# Output: build/web/
# Deploy this folder to any web hosting service
```

## Troubleshooting

### Issue: "flutter: command not found"

**Solution:** Add Flutter to your PATH:
```bash
export PATH="$PATH:/path/to/flutter/bin"
```

### Issue: Google Fonts not loading

**Solution:** 
1. Ensure you have internet connection (fonts are downloaded on first use)
2. Run `flutter pub get` again
3. Clear cache: `flutter clean && flutter pub get`

### Issue: Android licenses not accepted

**Solution:**
```bash
flutter doctor --android-licenses
```

### Issue: iOS build fails

**Solution:**
```bash
cd ios
pod install
cd ..
flutter clean
flutter run
```

### Issue: Gradle build fails

**Solution:**
```bash
cd android
./gradlew clean
cd ..
flutter clean
flutter pub get
flutter run
```

## Development Tips

### 1. Enable Hot Reload

Hot reload is enabled by default. Make changes to your code and press `r` in the terminal to see changes instantly.

### 2. Use Flutter DevTools

```bash
flutter pub global activate devtools
flutter pub global run devtools
```

### 3. Check Performance

```bash
flutter run --profile
```

### 4. Analyze Code

```bash
flutter analyze
```

### 5. Format Code

```bash
flutter format lib/
```

## Customization Guide

### Change App Name

1. **Android**: Edit `android/app/src/main/AndroidManifest.xml`
   ```xml
   android:label="Your App Name"
   ```

2. **iOS**: Edit `ios/Runner/Info.plist`
   ```xml
   <key>CFBundleName</key>
   <string>Your App Name</string>
   ```

3. **Web**: Edit `web/index.html` and `web/manifest.json`

### Change App Icon

Use the `flutter_launcher_icons` package:

1. Add to `pubspec.yaml`:
   ```yaml
   dev_dependencies:
     flutter_launcher_icons: ^0.13.1
   
   flutter_launcher_icons:
     android: true
     ios: true
     image_path: "assets/icon/app_icon.png"
   ```

2. Run:
   ```bash
   flutter pub get
   flutter pub run flutter_launcher_icons
   ```

### Add New Screens

Create new files in `lib/screens/` and import them in `main.dart`.

## Resources

- [Flutter Documentation](https://docs.flutter.dev/)
- [Dart Language Tour](https://dart.dev/guides/language/language-tour)
- [Material Design 3](https://m3.material.io/)
- [Google Fonts Package](https://pub.dev/packages/google_fonts)
- [Flutter Community](https://flutter.dev/community)

## Need Help?

- Check [Flutter FAQ](https://docs.flutter.dev/resources/faq)
- Visit [Stack Overflow](https://stackoverflow.com/questions/tagged/flutter)
- Join [Flutter Discord](https://discord.gg/flutter)

---

Happy Coding! 💙
