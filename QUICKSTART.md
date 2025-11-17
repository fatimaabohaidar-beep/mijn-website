# LuxeWardrobe - Quick Start Guide ⚡

Get your LuxeWardrobe app running in 3 simple steps!

## Prerequisites

- Flutter SDK installed ([Download here](https://docs.flutter.dev/get-started/install))
- A device/emulator/simulator ready, or Chrome browser for web

## Quick Start

### 1️⃣ Install Dependencies

```bash
flutter pub get
```

### 2️⃣ Run the App

```bash
flutter run
```

That's it! 🎉

## Choose Your Platform

### 📱 Mobile (Android/iOS)
```bash
flutter run
```

### 🌐 Web
```bash
flutter run -d chrome
```

### 🖥️ Desktop
```bash
# macOS
flutter run -d macos

# Windows
flutter run -d windows

# Linux
flutter run -d linux
```

## What You'll See

The onboarding screen features:

✨ **Elegant Design**
- Soft pink to beige gradient background
- Gold accents throughout
- Luxury, modern aesthetic

👗 **Fashion Elements**
- Circular logo with fashion icon
- "LuxeWardrobe" title in Playfair Display
- Fashion category icons (tops, jackets, bags, accessories)
- Clear app description

🎯 **Call to Action**
- Large "Start Styling" button with gold border
- "Login with Email" option below

## Hot Reload

While the app is running, make changes to the code and press:
- `r` - Hot reload (fast)
- `R` - Hot restart (full restart)
- `q` - Quit

## Troubleshooting

### Problem: "flutter: command not found"
**Solution:** Install Flutter SDK and add to PATH

### Problem: No devices found
**Solution:** 
- For mobile: Start an emulator or connect a device
- For web: Use `flutter run -d chrome`

### Problem: Dependencies not found
**Solution:** Run `flutter pub get`

## Next Steps

1. ✅ Run the app
2. 📖 Read [README.md](README.md) for full documentation
3. 🎨 Check [DESIGN_SPECS.md](DESIGN_SPECS.md) for design details
4. 🔧 See [SETUP_GUIDE.md](SETUP_GUIDE.md) for detailed setup

## Customize

Want to change colors, fonts, or layout? 

Edit `lib/main.dart` - all the styling is clearly organized and commented!

## Build for Production

```bash
# Android
flutter build apk --release

# iOS
flutter build ios --release

# Web
flutter build web --release
```

---

Need help? Check the [SETUP_GUIDE.md](SETUP_GUIDE.md) for detailed instructions!

Happy styling! 💅✨
