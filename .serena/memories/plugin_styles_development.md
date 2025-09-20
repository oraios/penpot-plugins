# Plugin Styles Development Workflow

## Working with Plugin Styles Library

### Development Commands
```bash
# Build the CSS library
npm run build                     # Builds plugins-runtime (includes styles)
node tools/scripts/build-css.mjs  # Direct CSS build script

# Build styles example app (for testing)
npm run build:styles-example

# Run styles showcase
npm run start:app:styles-example  # View at http://localhost:4201
```

### File Structure for Development
```
libs/plugins-styles/
├── src/lib/
│   ├── styles.css              # Main import file - modify import order here
│   ├── core/                   # Design tokens and base styles
│   │   ├── generic.css         # Reset + theme system
│   │   ├── swatches.css        # Color variables
│   │   ├── fonts.css           # Typography classes
│   │   └── spacing.css         # Spacing scale
│   ├── components/             # Component-specific styles
│   │   ├── button.css          # EMPTY (intentional)
│   │   ├── checkbox.css
│   │   ├── icon.css
│   │   ├── input.css
│   │   ├── radio-button.css
│   │   ├── select.css
│   │   └── switch.css
│   └── icons/                  # SVG assets
│       └── chevron-bottom.svg
├── package.json                # Package metadata
├── project.json                # Nx configuration
└── README.md
```

### Making Changes to Plugin Styles

#### Adding New Components
1. Create new CSS file in `src/lib/components/`
2. Add import to `src/lib/styles.css`
3. Follow existing patterns for theme variables
4. Test in styles example app
5. Update documentation

#### Modifying Existing Components
1. Edit the relevant component CSS file
2. Test across both light and dark themes
3. Verify accessibility (focus states, contrast)
4. Check examples in `apps/example-styles`

#### Adding New Colors/Tokens
1. Add variables to `src/lib/core/swatches.css`
2. Follow naming convention: `--{theme}{type}-{variant}`
3. Update theme mappings in `generic.css`
4. Document in color section of example app

#### Typography Changes
1. Modify `src/lib/core/fonts.css`
2. Update font variables and classes
3. Test rendering across components
4. Verify font loading from CDN

### Testing Changes

#### Local Development
```bash
# Start the example styles app
npm run start:app:styles-example

# In another terminal, rebuild styles on changes
npm run build  # or watch mode if available
```

#### Integration Testing
```bash
# Test with actual plugins
npm run start:plugin:contrast     # Test with contrast plugin
npm run start:plugin:icons        # Test with icons plugin
# etc.
```

#### Visual Testing
1. Check light/dark theme switching
2. Verify component states (hover, focus, disabled)
3. Test responsive behavior
4. Validate accessibility with screen readers

### Build Process Details

#### Custom Build Script
The `tools/scripts/build-css.mjs` script:
1. Bundles all CSS using ESBuild
2. Processes SVG imports as data URLs
3. Minifies for production
4. Copies metadata files

#### Output Location
Built files go to `dist/plugins-styles/`:
- `styles.css` - Main bundled CSS
- `package.json` - Package metadata
- `README.md` - Documentation
- `LICENSE` - License file

### Component Development Patterns

#### Theme Support Pattern
```css
/* Base styles */
.component {
  /* theme-agnostic properties */
}

/* Dark theme */
[data-theme='dark'] {
  .component {
    background-color: var(--db-primary);
    color: var(--df-primary);
  }
}

/* Light theme */
[data-theme='light'] {
  .component {
    background-color: var(--lb-primary);
    color: var(--lf-primary);
  }
}
```

#### State Management Pattern
```css
.component {
  /* default state */
  
  &:hover {
    /* hover styles */
  }
  
  &:focus {
    /* focus styles */
  }
  
  &:disabled {
    /* disabled styles */
    cursor: not-allowed;
  }
  
  &.error {
    /* error state */
  }
  
  &.success {
    /* success state */
  }
}
```

#### Accessibility Pattern
```css
.component-label-hidden {
  /* Screen reader only styles */
  position: absolute;
  width: 1px;
  height: 1px;
  clip: rect(1px, 1px, 1px, 1px);
  overflow: hidden;
}
```

### Release Process
1. Update version in `package.json`
2. Test thoroughly with example app
3. Build distribution files
4. Update documentation if needed
5. Follow npm release workflow

### Integration with Plugins
Plugins import the styles library via:
```css
/* In plugin styles.css */
@import url("libs/plugins-styles/src/lib/styles.css");
```

Or in production:
```css
@import '@penpot/plugin-styles/styles.css';
```
