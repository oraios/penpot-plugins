# Code Style and Conventions

## TypeScript Configuration
- **Target**: ES2015
- **Module**: ESNext (ES modules)
- **Strict mode**: Enabled with experimental decorators
- **Source maps**: Enabled for debugging
- **Lib**: ES2022 + DOM

## ESLint Rules
### General Rules
- **Quotes**: Single quotes preferred (`'hello'` not `"hello"`)
- **Semicolons**: Required (enforced by TypeScript)
- **Unused variables**: Error - all variables must be used
- **Multiple empty lines**: Maximum 1 empty line allowed
- **Deprecation warnings**: Enabled to catch deprecated API usage

### TypeScript-Specific Rules
- `@typescript-eslint/no-unused-vars`: Error
- `@typescript-eslint/recommended`: Enabled
- `@typescript-eslint/recommended-requiring-type-checking`: Enabled
- Type safety enforced throughout

### Test Files (.spec.ts)
More relaxed rules for test files:
- `@typescript-eslint/no-unsafe-*` rules disabled
- `@typescript-eslint/no-explicit-any` disabled
- `@typescript-eslint/no-unsafe-argument` disabled

### Nx Module Boundaries
Strict enforcement of module boundaries:
- `type:plugin` can only depend on `type:util`, `type:ui`, `type:feature`
- `type:app` can only depend on `type:util`, `type:ui`, `type:feature`
- `type:ui` can only depend on `type:ui`, `type:util`
- `type:util` can only depend on `type:util`

## Prettier Configuration
- **Single quotes**: `true`
- Consistent formatting across all files

## File Naming Conventions
### Plugin Files
- `plugin.ts` - Main plugin entry point
- `model.ts` - Type definitions and interfaces
- `app.component.ts` - Angular component files
- `*.spec.ts` - Test files
- `manifest.json` - Plugin configuration

### Directory Structure
- `src/app/` - Angular application code
- `src/assets/` - Static assets (icons, manifest)
- `src/app/components/` - Reusable components
- `src/app/utils/` - Utility functions

## Import Conventions
- **ES modules**: Use `import/export` syntax
- **Path mapping**: Use TypeScript path mapping for internal libraries
  - `@penpot/plugin-types` for plugin type definitions
  - `plugins-runtime` for runtime library
  - `plugins-styles/*` for styling

## Component Conventions (Angular)
- **Prefix**: `app` for application components
- **Naming**: PascalCase for component classes, kebab-case for selectors
- **Files**: Separate `.ts`, `.css`, and `.html` files for components

## Plugin API Conventions
- **Global object**: Use `penpot` global for plugin API access
- **Message types**: Define clear message interfaces in `model.ts`
- **Event handling**: Use `penpot.ui.onMessage()` for UI communication
- **Theme support**: Handle theme changes with `penpot.on('themechange')`

## Git Conventions
- **Conventional Commits**: Follow conventional commit specification
- **DCO**: All commits must be signed off (`git commit -s`)
- **Husky hooks**: Pre-commit hooks enforce linting and formatting

## Global Variables
The following globals are available in plugin contexts:
- `penpot` - Main plugin API
- `repairIntrinsics`, `hardenIntrinsics`, `Compartment`, `harden` - SES (Secure ECMAScript) globals
