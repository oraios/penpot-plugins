# Task Completion Workflow

## When a Development Task is Complete

### 1. Code Quality Checks
Run these commands before considering a task complete:

```bash
# Lint all affected code
npm run lint:affected

# Or lint everything if unsure
npm run lint

# Fix any linting errors that can be auto-fixed
npx nx run <project-name>:lint --fix
```

### 2. Testing
```bash
# Run relevant tests
npm run test

# For plugin-specific testing
npx nx run <plugin-name>:test

# Run E2E tests if UI changes were made
npm run test:e2e
```

### 3. Building
```bash
# Build the specific project/plugin
npx nx run <project-name>:build

# Or build all plugins
npm run build:plugins

# Verify runtime builds successfully
npm run build
```

### 4. Manual Testing
- Start the development server: `npm start`
- Start your plugin: `npm run start:plugin:<plugin-name>`
- Test the plugin functionality in a local Penpot instance
- Verify the plugin loads correctly via the manifest URL
- Test different themes (light/dark) if applicable
- Test edge cases and error scenarios

### 5. Documentation Updates
If applicable:
- Update plugin README files
- Update API documentation if new features were added
- Add or update code comments for complex logic
- Update manifest.json if permissions changed

### 6. Git Workflow
```bash
# Stage changes
git add .

# Commit with conventional commit format and sign-off
git commit -s -m "feat(plugin-name): add new functionality"

# Or for bug fixes
git commit -s -m "fix(plugin-name): resolve issue with X"

# Push changes
git push origin <branch-name>
```

### 7. Pre-PR Checklist
- [ ] All tests pass
- [ ] No linting errors
- [ ] Code builds successfully
- [ ] Manual testing completed
- [ ] Documentation updated
- [ ] Conventional commit format used
- [ ] DCO sign-off included
- [ ] No sensitive information in commits

### 8. Performance Considerations
- Check bundle size if significant code was added
- Ensure no memory leaks in plugin lifecycle
- Verify smooth performance during UI interactions
- Test with large datasets if applicable

### 9. Plugin-Specific Validation
For new plugins:
- [ ] Manifest.json is properly configured
- [ ] Plugin icon is included and displays correctly
- [ ] Required permissions are minimal and appropriate
- [ ] Plugin works in both development and production builds
- [ ] Plugin handles Penpot API errors gracefully

### 10. Release Preparation (if applicable)
```bash
# Update version numbers if needed
# Run release script if publishing
npm run release
```

## Common Issues to Check
- **TypeScript errors**: Ensure all types are properly defined
- **Module boundaries**: Verify imports follow Nx dependency rules
- **Plugin permissions**: Ensure manifest.json has correct permissions
- **Theme support**: Test with both light and dark themes
- **Error handling**: Verify graceful handling of API failures
- **Memory usage**: Check for proper cleanup of event listeners
