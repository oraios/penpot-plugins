# Architecture and Design Patterns

## Plugin Architecture

### Core Components
1. **Plugin Runtime** (`libs/plugins-runtime`)
   - Manages plugin lifecycle
   - Provides secure sandbox environment using SES (Secure ECMAScript)
   - Handles communication between Penpot and plugins
   - Creates plugin modals and UI containers

2. **Plugin Types** (`libs/plugin-types`)
   - TypeScript definitions for the Penpot plugin API
   - Ensures type safety across plugin development
   - Provides intellisense and documentation

3. **Plugin Styles** (`libs/plugins-styles`)
   - Shared CSS library with Penpot design system
   - Consistent styling across all plugins
   - Components: buttons, inputs, checkboxes, selects, icons

### Plugin Communication Pattern
```
Penpot App <-> Plugin Runtime <-> Plugin Script <-> Plugin UI
```

### File Structure Pattern (for each plugin)
```
apps/plugin-name/
├── src/
│   ├── app/                 # Angular UI application
│   │   ├── components/      # Reusable UI components
│   │   ├── utils/          # Utility functions
│   │   ├── app.component.ts # Main app component
│   │   └── app.config.ts   # Angular configuration
│   ├── assets/
│   │   ├── manifest.json   # Plugin metadata & permissions
│   │   └── icon.png       # Plugin icon
│   ├── plugin.ts          # Main plugin logic (Penpot API)
│   ├── model.ts           # TypeScript interfaces
│   ├── main.ts           # Angular bootstrap
│   └── styles.css        # Plugin-specific styles
├── project.json          # Nx project configuration
├── tsconfig.*.json       # TypeScript configurations
├── eslint.config.js      # Linting configuration
└── vite.config.ts        # Build configuration
```

## Design Patterns Used

### 1. Monorepo Pattern (Nx)
- Centralized dependency management
- Shared libraries and utilities
- Consistent build and test processes
- Code reuse across plugins

### 2. Plugin Pattern
- Each plugin is an isolated application
- Plugin manifest defines capabilities and permissions
- Standardized plugin lifecycle hooks
- Event-driven communication

### 3. Message Passing Pattern
```typescript
// Plugin to UI communication
penpot.ui.sendMessage({ type: 'theme', content: theme });

// UI to Plugin communication
penpot.ui.onMessage<PluginUIEvent>((message) => {
  if (message.type === 'insert-icon') {
    // Handle message
  }
});
```

### 4. Factory Pattern
Used in plugin creation and shape generation:
```typescript
const icon = penpot.createShapeFromSvg(svg);
```

### 5. Observer Pattern
Event handling throughout the plugin system:
```typescript
penpot.on('themechange', (theme) => {
  // Handle theme change
});
```

## Security Architecture

### SES (Secure ECMAScript)
- Plugins run in a secure sandbox
- Global intrinsics are hardened
- Prevents access to sensitive browser APIs
- Compartmentalized execution environment

### Permission System
Plugins declare required permissions in manifest.json:
- `content:write` - Modify design content
- `library:write` - Access component libraries
- `user:read` - Access user information
- `comment:read` - Read comments
- `allow:downloads` - Download functionality

## Build Architecture

### Multi-Target Builds
Each plugin has multiple build targets:
- **buildPlugin**: Builds plugin script (ESBuild)
- **build**: Builds UI application (Angular/Vite)
- **serve**: Development server with hot reload
- **init**: Combined build + serve for development

### Bundle Optimization
- Tree shaking for minimal bundle size
- Separate plugin script and UI bundles
- Shared dependencies through monorepo
- Development vs production optimizations

## Testing Architecture

### Unit Testing (Vitest)
- Component testing for UI elements
- Utility function testing
- Mock Penpot API for isolated testing

### E2E Testing (Puppeteer)
- Full plugin workflow testing
- Integration with Penpot environment
- Visual regression testing
- API interaction validation

## Development Guidelines

### Separation of Concerns
- **Plugin script**: Penpot API interactions only
- **UI application**: User interface and state management
- **Models**: Type definitions and interfaces
- **Utilities**: Pure functions and helpers

### State Management
- Plugin state managed through message passing
- UI state managed by Angular components
- No shared global state between plugin and UI

### Error Handling
- Graceful degradation for API failures
- User-friendly error messages
- Proper error boundaries in UI components
- Logging for debugging purposes
