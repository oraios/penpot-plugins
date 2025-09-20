# Penpot Plugins Project Overview

## Purpose
This is a monorepo for developing Penpot plugins. Penpot is an open-source design and prototyping platform, and this repository provides:
- A plugin runtime system for loading and executing plugins
- A collection of example plugins demonstrating various capabilities
- Shared libraries for plugin development
- Development tools and utilities for creating new plugins

## Project Structure

### Main Directories
- **`apps/`** - Contains individual plugin applications and examples
  - Sample plugins: contrast-plugin, icons-plugin, lorem-ipsum-plugin, table-plugin, etc.
  - Each plugin is a standalone application with its own configuration
  - e2e testing application for plugin testing
  - example-styles app for showcasing Penpot styles

- **`libs/`** - Shared libraries and utilities
  - `plugins-runtime` - Core runtime for initializing plugins and setting up listeners
  - `plugins-styles` - CSS library with Penpot styles for plugin development
  - `plugin-types` - TypeScript type definitions for the Penpot plugin API

- **`tools/`** - Development tools and build scripts
- **`docs/`** - Documentation for plugin development

## Tech Stack
- **Language**: TypeScript (primary), JavaScript (ES modules)
- **Framework**: Angular (for UI-heavy plugins)
- **Build System**: Nx monorepo with Vite bundler
- **Testing**: Vitest with happy-dom/jsdom environment
- **Linting**: ESLint with TypeScript support
- **Formatting**: Prettier
- **Package Manager**: npm
- **CI/CD**: GitHub Actions

## Plugin Architecture
Each plugin consists of:
1. **Plugin script** (`plugin.ts`) - Main plugin logic that interacts with Penpot API
2. **UI application** (Angular app) - Optional user interface for the plugin
3. **Manifest** (`manifest.json`) - Plugin metadata and permissions
4. **Assets** - Icons and other static resources

## Key Features
- Hot reloading during development
- Shared styling system across plugins
- Type-safe plugin API
- Comprehensive example plugins covering various use cases
- E2E testing framework for plugins
