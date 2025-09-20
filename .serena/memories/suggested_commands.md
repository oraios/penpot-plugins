# Development Commands for Penpot Plugins

## Essential Commands

### Installation and Setup
```bash
npm install                    # Install all dependencies
```

### Development Server
```bash
npm start                      # Start the plugins runtime (port 4200)
npm run start:app:runtime      # Alternative way to start runtime
```

### Running Individual Plugins
Each plugin can be started with its specific command:
```bash
npm run start:plugin:contrast         # Contrast plugin (port 4302)
npm run start:plugin:icons            # Icons plugin (port 4303)
npm run start:plugin:loremipsum       # Lorem ipsum plugin (port 4304)
npm run start:plugin:palette          # Create palette plugin (port 4305)
npm run start:plugin:table            # Table plugin (port 4306)
npm run start:plugin:renamelayers     # Rename layers plugin (port 4307)
npm run start:plugin:colors-to-tokens # Colors to tokens plugin (port 4308)
npm run start:plugin:poc-state        # POC state plugin (port 4301)
npm run start:plugin:all              # Start all plugins simultaneously
```

### Example Applications
```bash
npm run start:app:styles-example      # Styles showcase (port 4201)
```

### Building
```bash
npm run build                         # Build plugins runtime
npm run build:plugins                 # Build all plugins (excluding poc-state)
npm run build:styles-example          # Build styles example
```

### Testing
```bash
npm run test                          # Run unit tests for specific projects
npm run test:e2e                      # Run end-to-end tests
```

### Quality Assurance
```bash
npm run lint                          # Lint all projects
npm run lint:affected                 # Lint only affected projects
```

### Plugin Development (Nx Commands)
```bash
# Create new plugin
npx nx g @nx/web:application example-plugin --directory=apps/example-plugin

# Build specific plugin
npx nx run <plugin-name>:build

# Serve specific plugin in development
npx nx run <plugin-name>:serve

# Build plugin script only
npx nx run <plugin-name>:buildPlugin
```

### Utility Commands
```bash
npm run registry                      # Start local npm registry
npm run create:api-docs              # Generate API documentation
npm run release                      # Release packages
npm prepare                          # Setup git hooks (husky)
```

## Windows-Specific Commands
Since this is a Windows environment, standard commands work:
- `dir` - List directory contents
- `cd` - Change directory
- `git` - Git operations
- `grep` - Text search (if Git Bash is available)
- Use PowerShell or Command Prompt for file operations
