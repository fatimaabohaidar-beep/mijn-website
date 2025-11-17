# LuxeWardrobe 👗✨

A beautiful Flutter onboarding screen for a fashion styling app that helps users generate outfits automatically based on the clothes they own.

## Features

- 🎨 **Elegant Design**: Feminine, modern design with soft pink, beige, and cream colors with gold accents
- 📱 **Material 3**: Built with the latest Material Design 3 principles
- 🎭 **Google Fonts**: Uses Playfair Display for titles and Lato for body text
- 🌈 **Gradient Background**: Soft pink to beige gradient for a luxurious feel
- ✨ **Smooth Animations**: Soft shadows and elegant transitions
- 📐 **Responsive Layout**: Centered design that works on all screen sizes

## Design Elements

- **App Logo**: Circular icon with fashion symbol
- **Title**: "LuxeWardrobe" in elegant Playfair Display font
- **Subtitle**: "Smart outfit generator for your real wardrobe"
- **Fashion Icons**: Visual representation of clothing categories (tops, jackets, bags, accessories)
- **Description**: Clear explanation of the app's purpose
- **CTA Button**: Large "Start Styling" button with gold border
- **Secondary Action**: "Login with Email" text button

## Color Palette

- **Soft Pink**: `#FFC9D4`
- **Beige**: `#F5E6D3`
- **Cream**: `#FFF8F0`
- **Gold Accent**: `#D4AF37`
- **Text Dark**: `#4A4A4A`
- **Text Medium**: `#6B6B6B`

## Prerequisites

Before running this project, make sure you have:

- Flutter SDK (3.0.0 or higher) installed
- Dart SDK
- Android Studio / Xcode (for mobile development)
- Chrome (for web development)

## Installation

1. **Clone or download this project**

2. **Install Flutter dependencies**:
   ```bash
   flutter pub get
   ```

3. **Run the app**:
   
   For mobile (Android/iOS):
   ```bash
   flutter run
   ```
   
   For web:
   ```bash
   flutter run -d chrome
   ```
   
   For a specific device:
   ```bash
   flutter devices  # List available devices
   flutter run -d <device-id>
   ```

## Project Structure

```
luxe_wardrobe/
├── lib/
│   └── main.dart              # Main app and onboarding screen
├── assets/
│   └── images/                # Place your custom images here
├── android/                   # Android-specific files
├── ios/                       # iOS-specific files (create if needed)
├── web/                       # Web-specific files
├── pubspec.yaml              # Dependencies and assets
└── README.md                 # This file
```

## Dependencies

- **flutter**: SDK
- **google_fonts**: ^6.1.0 - For Playfair Display and Lato fonts
- **cupertino_icons**: ^1.0.2 - iOS-style icons

## Customization

### Change Colors

Edit the color values in `lib/main.dart`:

```dart
// Gradient colors
Color(0xFFFFC9D4), // Soft pink
Color(0xFFF5E6D3), // Beige
Color(0xFFFFF8F0), // Cream

// Gold accent
Color(0xFFD4AF37)
```

### Change Fonts

Modify the Google Fonts in `lib/main.dart`:

```dart
GoogleFonts.playfairDisplay(...)  // For titles
GoogleFonts.lato(...)             // For body text
```

### Add Custom Logo

1. Place your logo image in `assets/images/`
2. Update `pubspec.yaml` to include the asset
3. Replace the Icon widget with an Image widget in `main.dart`

## Building for Production

### Android APK
```bash
flutter build apk --release
```

### iOS
```bash
flutter build ios --release
```

### Web
```bash
flutter build web --release
```

## Screenshots

The onboarding screen includes:
- Circular logo with fashion icon
- Elegant title and subtitle
- Fashion category icons (tops, jackets, bags, accessories)
- Descriptive text in a card
- Prominent "Start Styling" button with gold border
- "Login with Email" text button

## Next Steps

To complete the app, you would typically add:

1. **Main App Screen**: Wardrobe management interface
2. **Upload Feature**: Camera/gallery integration for clothing photos
3. **Outfit Generator**: AI/algorithm to create outfit combinations
4. **User Authentication**: Email/social login implementation
5. **Profile Management**: User preferences and saved outfits
6. **Backend Integration**: API for storing user data and outfits

## License

This project is created for demonstration purposes.

## Support

For Flutter documentation and resources:
- [Flutter Documentation](https://docs.flutter.dev/)
- [Flutter Cookbook](https://docs.flutter.dev/cookbook)
- [Material Design 3](https://m3.material.io/)

---

Made with ❤️ using Flutter
