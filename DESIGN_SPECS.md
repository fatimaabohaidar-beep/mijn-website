# LuxeWardrobe Design Specifications 🎨

## Design Philosophy

LuxeWardrobe embodies elegance, femininity, and modern luxury. The design creates a premium feel while maintaining usability and clarity.

## Color Palette

### Primary Colors

| Color Name | Hex Code | RGB | Usage |
|------------|----------|-----|-------|
| Soft Pink | `#FFC9D4` | rgb(255, 201, 212) | Primary gradient, buttons, accents |
| Light Pink | `#FFB6C1` | rgb(255, 182, 193) | Button gradient start |
| Beige | `#F5E6D3` | rgb(245, 230, 211) | Gradient middle, backgrounds |
| Cream | `#FFF8F0` | rgb(255, 248, 240) | Gradient end, light backgrounds |

### Accent Colors

| Color Name | Hex Code | RGB | Usage |
|------------|----------|-----|-------|
| Gold | `#D4AF37` | rgb(212, 175, 55) | Borders, icons, premium accents |

### Text Colors

| Color Name | Hex Code | RGB | Usage |
|------------|----------|-----|-------|
| Dark Gray | `#4A4A4A` | rgb(74, 74, 74) | Primary text, headings |
| Medium Gray | `#6B6B6B` | rgb(107, 107, 107) | Secondary text, subtitles |
| Light Gray | `#5A5A5A` | rgb(90, 90, 90) | Body text, descriptions |

## Typography

### Font Families

1. **Playfair Display** (Google Fonts)
   - Usage: App title, main headings
   - Weight: Bold (700)
   - Characteristics: Elegant, serif, luxury feel

2. **Lato** (Google Fonts)
   - Usage: Body text, buttons, subtitles
   - Weights: Regular (400), Medium (500), Bold (700)
   - Characteristics: Clean, modern, readable

### Font Sizes

| Element | Font | Size | Weight | Letter Spacing |
|---------|------|------|--------|----------------|
| App Title | Playfair Display | 42px | Bold | 1.2px |
| Subtitle | Lato | 18px | Medium | 0.5px |
| Body Text | Lato | 16px | Regular | 0.3px |
| Button Text | Lato | 18px | Bold | 1.0px |
| Small Text | Lato | 15px | Medium | 0px |
| Icon Labels | Lato | 11px | Regular | 0px |

## Layout & Spacing

### Container Dimensions

- **Logo Circle**: 100x100px
- **Logo Icon**: 50px
- **Fashion Icons**: 28px
- **Icon Container**: 12px padding, circular
- **Button Height**: 60px
- **Button Border Radius**: 30px (fully rounded)
- **Card Border Radius**: 16-20px

### Spacing System

- **Extra Large**: 50px (between major sections)
- **Large**: 40px (section spacing)
- **Medium**: 24px (card padding)
- **Regular**: 20px (between elements)
- **Small**: 16px (tight spacing)
- **Extra Small**: 8px (icon labels)

### Padding

- **Screen Horizontal**: 32px
- **Screen Vertical**: 40px
- **Card Padding**: 24px
- **Icon Container**: 12px

## Components

### Logo

```
Type: Circle Container
Size: 100x100px
Background: White
Shadow: 0px 10px 20px rgba(0,0,0,0.1)
Icon: checkroom_rounded
Icon Size: 50px
Icon Color: Gold (#D4AF37)
```

### Primary Button (Start Styling)

```
Width: 100% (full width)
Height: 60px
Border Radius: 30px
Background: Linear Gradient
  - Start: #FFB6C1
  - End: #FFC9D4
Border: 2px solid #D4AF37 (Gold)
Shadow: 0px 10px 20px rgba(255,182,193,0.4)
Text: Lato Bold, 18px, #4A4A4A
Letter Spacing: 1px
```

### Text Button (Login)

```
Text: Lato Medium, 15px, #6B6B6B
Decoration: Underline
Padding: Default
```

### Fashion Icon Cards

```
Container:
  - Padding: 12px
  - Background: rgba(255,201,212,0.3)
  - Shape: Circle

Icon:
  - Size: 28px
  - Color: Gold (#D4AF37)

Label:
  - Font: Lato Regular, 11px
  - Color: #6B6B6B
  - Margin Top: 8px
```

### Content Cards

```
Background: rgba(255,255,255,0.6-0.7)
Border Radius: 16-20px
Padding: 24px
Shadow: 0px 5px 15px rgba(0,0,0,0.05)
```

## Shadows

### Elevation Levels

1. **Low Elevation** (Cards)
   ```
   Shadow: 0px 5px 15px rgba(0,0,0,0.05)
   ```

2. **Medium Elevation** (Logo)
   ```
   Shadow: 0px 10px 20px rgba(0,0,0,0.1)
   ```

3. **High Elevation** (Button)
   ```
   Shadow: 0px 10px 20px rgba(255,182,193,0.4)
   ```

## Gradients

### Background Gradient

```
Type: Linear Gradient
Direction: Top to Bottom
Colors:
  - Top: #FFC9D4 (Soft Pink)
  - Middle: #F5E6D3 (Beige)
  - Bottom: #FFF8F0 (Cream)
```

### Button Gradient

```
Type: Linear Gradient
Direction: Left to Right
Colors:
  - Start: #FFB6C1 (Light Pink)
  - End: #FFC9D4 (Soft Pink)
```

## Icons

### Material Icons Used

- `checkroom_rounded` - Main logo, clothing
- `dry_cleaning` - Jackets
- `shopping_bag` - Bags
- `watch` - Accessories

### Icon Styling

- All icons use rounded variants when available
- Primary color: Gold (#D4AF37)
- Background: Soft pink with opacity
- Consistent sizing within categories

## Responsive Design

### Breakpoints

- **Mobile**: < 600px (default)
- **Tablet**: 600px - 900px
- **Desktop**: > 900px

### Adaptations

- Single column layout on mobile
- Centered content with max-width on larger screens
- Scrollable content with SafeArea
- Touch-friendly button sizes (minimum 44x44px)

## Accessibility

### Contrast Ratios

- Text on light backgrounds: Minimum 4.5:1
- Large text: Minimum 3:1
- Interactive elements: Clear focus states

### Touch Targets

- Minimum size: 44x44px
- Adequate spacing between interactive elements
- Clear visual feedback on interaction

## Animation Guidelines

### Transitions

- Duration: 200-300ms
- Easing: Ease-in-out
- Properties: Opacity, transform, color

### Hover States (Web/Desktop)

- Slight scale increase (1.02-1.05)
- Opacity change (0.8-0.9)
- Smooth transitions

## Material Design 3

### Features Used

- Color schemes from seed colors
- Material 3 elevation system
- Rounded corners and soft shadows
- Modern component styling

## Brand Guidelines

### Voice & Tone

- Elegant and sophisticated
- Friendly and approachable
- Empowering and confident
- Modern and trendy

### Visual Style

- Clean and minimal
- Soft and feminine
- Luxurious and premium
- Modern and fresh

## Implementation Notes

### Flutter Widgets

- `Container` with `BoxDecoration` for styled containers
- `LinearGradient` for background and buttons
- `BoxShadow` for elevation
- `GoogleFonts` for typography
- `Material3` theme system

### Performance

- Optimize images and assets
- Use `const` constructors where possible
- Minimize rebuilds with proper state management
- Lazy load content when needed

---

This design system ensures consistency across the LuxeWardrobe app and provides a premium, elegant user experience.
