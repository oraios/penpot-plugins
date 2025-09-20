# Plugin Styles Library Deep Dive

## Overview
The `libs/plugins-styles` library provides a comprehensive CSS design system for Penpot plugins, ensuring visual consistency across all plugin interfaces.

## Library Structure

### Package Information
- **Name**: `@penpot/plugin-styles`
- **Version**: 1.3.2
- **Type**: Pure CSS library (no dependencies)
- **Build**: Custom build script using ESBuild with CSS bundling

### File Organization
```
libs/plugins-styles/src/lib/
├── styles.css              # Main entry point (imports all)
├── core/                   # Design system fundamentals
│   ├── generic.css         # Base resets and theme system
│   ├── swatches.css        # Color palette and variables
│   ├── fonts.css           # Typography system
│   └── spacing.css         # Spacing scale
├── components/             # UI component styles
│   ├── button.css          # Empty (intentionally)
│   ├── checkbox.css        # Checkbox component
│   ├── icon.css            # Icon component
│   ├── input.css           # Text input component
│   ├── radio-button.css    # Radio button component
│   ├── select.css          # Select dropdown component
│   └── switch.css          # Toggle switch component
└── icons/                  # SVG icons
    └── chevron-bottom.svg  # Dropdown arrow icon
```

## Design System Specifications

### Color System
**Theme-based color variables with dark/light variants:**

#### Background Colors
- **Dark Theme**: `--db-primary` (#18181a), `--db-secondary` (#000000), `--db-tertiary` (#212426), `--db-quaternary` (#2e3434)
- **Light Theme**: `--lb-primary` (#ffffff), `--lb-secondary` (#e8eaee), `--lb-tertiary` (#f3f4f6), `--lb-quaternary` (#eef0f2)

#### Foreground Colors
- **Dark Theme**: `--df-primary` (#ffffff), `--df-secondary` (#8f9da3)
- **Light Theme**: `--lf-primary` (#000000), `--lf-secondary` (#495e74)

#### Accent Colors
- **Dark Theme**: `--da-primary` (#7EFFF5), `--da-primary-muted` (#426158), `--da-secondary` (#BB97D8), `--da-tertiary` (#00D1B8), `--da-quaternary` (#ff6fe0)
- **Light Theme**: `--la-primary` (#6911d4), `--la-primary-muted` (#e1d2f5), `--la-secondary` (#1345aa), `--la-tertiary` (#8c33eb), `--la-quaternary` (#ff6fe0)

#### Status Colors (theme-agnostic)
- **Success**: 50, 500, 950 variants (#f0f8ff to #0a2927)
- **Warning**: 50, 500, 950 variants (#fff4ed to #440806) 
- **Error**: 50, 200, 500, 700, 950 variants (#fff0f3 to #500124)
- **Info**: 50, 500, 950 variants (#f0f8ff to #082c49)

#### App Colors (semantic colors)
- Special purpose colors: white, black, pink, blue, gold, indigo, red, yellow, purple, lemon, orange

### Typography System
**Font**: Work Sans (loaded from Bunny Fonts CDN)

#### Font Variables
- **Weights**: Regular (400), Bold (500)
- **Sizes**: xs (10px), s (12px), m (14px), l (16px)
- **Line Heights**: s (1.2), m (1.4), l (1.5)

#### Typography Classes
- **Display**: 36px, regular weight, tight line height
- **Titles**: title-s (14px), title-m (20px), title-l (24px)
- **Headlines**: headline-s (12px, bold, uppercase), headline-m (16px, uppercase), headline-l (18px, uppercase)
- **Body**: body-xs (10px), body-s (12px), body-m (14px), body-l (16px)
- **Caption**: 12px, tight line height
- **Code**: 12px, Work Sans font family

### Spacing System
**Base unit**: 0.25rem (4px)
**Scale**: Multiplicative from base unit
- `--spacing-4`: 0.25rem (4px)
- `--spacing-8`: 0.5rem (8px)
- `--spacing-12`: 0.75rem (12px)
- `--spacing-16`: 1rem (16px)
- `--spacing-20`: 1.25rem (20px)
- `--spacing-24`: 1.5rem (24px)
- `--spacing-28`: 1.75rem (28px)
- `--spacing-32`: 2rem (32px)
- `--spacing-36`: 2.25rem (36px)
- `--spacing-40`: 2.5rem (40px)

## Theme System Implementation

### Theme Switching
Themes are applied via `data-theme` attribute on containers:
- `[data-theme="dark"]` - Dark theme styles
- `[data-theme="light"]` - Light theme styles

### Dynamic Theme Variables
The system uses CSS custom properties that change based on theme:
```css
[data-theme='dark'] {
  --background-primary: var(--db-primary);
  --foreground-primary: var(--df-primary);
  --accent-primary: var(--da-primary);
}
```

## Component System

### Available Components
1. **Input Fields** (`.input`)
   - States: default, hover, focus, disabled, success, error
   - Full theme support with proper contrast
   - Hidden label utility (`.input-label-hidden`)

2. **Checkboxes** (`.checkbox-container`, `.checkbox-input`)
   - Custom styled with CSS ::after pseudo-elements
   - Accessible with hidden label support
   - Smooth transition animations

3. **Radio Buttons** (`.radio-container`, `.radio-input`)
   - Circular design with inner dot on selection
   - Proper focus and hover states
   - Semantic label association

4. **Select Dropdowns** (`.select`)
   - Custom chevron icon (SVG data URL)
   - Consistent styling across browsers
   - Disabled state support

5. **Toggle Switches** (`.switch-container`, `.switch-slider`)
   - Smooth sliding animation
   - Accessible implementation
   - Theme-aware styling

6. **Icons** (`.icon`)
   - 16px standard size
   - Flexbox centered
   - Consistent alignment system

### Component Conventions
- **Accessibility**: Proper labeling, focus states, ARIA support
- **Hidden Labels**: `.{component}-label-hidden` classes for screen reader accessibility
- **State Management**: Consistent hover, focus, disabled, and error states
- **Animation**: Smooth 120ms transitions for interactive elements

## Build Process
**Custom Build Script** (`tools/scripts/build-css.mjs`):
- Bundles all CSS files into single `styles.css`
- Minifies output for production
- Inlines SVG icons as data URLs
- Copies package metadata to dist folder

## Usage Integration
**Import Method**:
```css
@import '@penpot/plugin-styles/styles.css';
```

**Theme Application**:
```html
<div data-theme="dark">
  <!-- Plugin content with dark theme -->
</div>
```

**Component Usage**:
```html
<input class="input" type="text" placeholder="Enter text">
<div class="checkbox-container">
  <input class="checkbox-input" type="checkbox" id="cb1">
  <label for="cb1">Label text</label>
</div>
```

## External Documentation
- **Live Documentation**: https://penpot-plugins-styles.pages.dev
- **Icon Recommendation**: Feather Icons (https://feathericons.com/)
- **Consistency**: Maintains visual alignment with main Penpot application
