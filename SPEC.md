# Color Palette Selector Generator - Specification

## 1. Project Overview
- **Project Name**: ChromaHarmony - Color Palette Generator
- **Type**: Single-page Web Application (HTML/CSS/JS)
- **Core Functionality**: Users pick a base color, and the app generates harmonious color palettes based on color theory principles (complementary, analogous, triadic, split-complementary, tetradic)
- **Target Users**: Designers, developers, artists, and anyone needing color scheme inspiration

## 2. UI/UX Specification

### Layout Structure
- **Header**: App title and tagline, centered
- **Main Section**:
  - Color picker area with large interactive color input
  - Current color display with hex code
  - Palette generation sections organized in a grid
- **Footer**: Credits and color theory info

### Responsive Breakpoints
- Mobile: < 640px (single column)
- Tablet: 640px - 1024px (2 columns)
- Desktop: > 1024px (3 columns for palettes)

### Visual Design

#### Color Palette
- **Background**: `#0d0d0d` (deep black)
- **Card Background**: `#1a1a1a` (dark gray)
- **Card Border**: `#2a2a2a` (subtle border)
- **Text Primary**: `#f5f5f5` (off-white)
- **Text Secondary**: `#888888` (muted gray)
- **Accent**: Dynamic - uses the selected color for accents
- **Hover State**: `rgba(255,255,255,0.1)`

#### Typography
- **Font Family**: 'Outfit' from Google Fonts (modern geometric sans-serif)
- **Title**: 48px, weight 700
- **Subtitle**: 18px, weight 400
- **Section Headers**: 20px, weight 600
- **Body/Labels**: 14px, weight 400
- **Hex Codes**: 13px, monospace (JetBrains Mono)

#### Spacing System
- Container max-width: 1200px
- Section padding: 32px
- Card padding: 24px
- Gap between palette cards: 24px
- Color swatches margin: 8px

#### Visual Effects
- Cards: subtle box-shadow `0 4px 24px rgba(0,0,0,0.4)`
- Color swatches: rounded corners (12px), smooth scale on hover (1.05)
- Transitions: all 0.3s cubic-bezier(0.4, 0, 0.2, 1)
- Page load: staggered fade-in animation for palette cards
- Color swatches: slight glow effect matching the color

### Components

#### Color Picker Section
- Large circular color input (120px diameter)
- Current color display square next to picker
- Hex code input field (editable)
- RGB/HSL values display
- "Random Color" button

#### Palette Cards (5 total)
Each card contains:
- Title with icon
- Description text explaining the color theory
- Color swatches in a horizontal row
- Each swatch shows:
  - Color block (60px height, flexible width)
  - Hex code below
  - Color name (optional)

#### Palette Types
1. **Complementary**: Base + opposite (180°)
2. **Analogous**: Base + 2 adjacent colors (±30°)
3. **Triadic**: Base + 2 colors at 120° intervals
4. **Split-Complementary**: Base + 2 colors adjacent to complement
5. **Tetradic**: Base + 3 colors at 90° intervals (rectangle)

## 3. Functionality Specification

### Core Features
1. **Color Input Methods**:
   - Native color picker (click to open)
   - Hex code input (manual entry with validation)
   - Random color button

2. **Color Conversion**:
   - Hex to HSL conversion for calculations
   - HSL to Hex for display
   - Validate hex input format

3. **Palette Generation Algorithms**:
   - Calculate hue rotations on color wheel
   - Maintain saturation and lightness percentages
   - Handle hue wraparound (0-360°)

4. **Copy to Clipboard**:
   - Click on any color swatch to copy hex code
   - Show toast notification on copy

5. **Color Info Display**:
   - Show HSL values for selected color
   - Display color name (closest named color)

### User Interactions
- Click/tap color picker → opens native picker
- Type hex code → updates palette in real-time
- Click random button → generates random color
- Click color swatch → copies hex to clipboard
- Hover on swatch → scale up with glow effect

### Edge Cases
- Invalid hex input → show error state, don't update
- Very light/dark colors → ensure text contrast on labels
- Same color swatches → still display (monochromatic fallback)

## 4. Acceptance Criteria

### Visual Checkpoints
- [ ] Dark theme with clean, modern aesthetic
- [ ] Color picker is prominent and easily accessible
- [ ] All 5 palette types visible and organized
- [ ] Smooth animations on page load and interactions
- [ ] Responsive layout works on all screen sizes

### Functional Checkpoints
- [ ] Selecting a color updates all palettes instantly
- [ ] Hex input validates and updates palettes
- [ ] Random button generates valid colors
- [ ] Click-to-copy works on all swatches
- [ ] Color theory calculations are accurate
