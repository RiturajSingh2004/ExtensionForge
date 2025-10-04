# ExtensionForge - Streamlined Extension Development Framework

## Overview

ExtensionForge is a focused NPM library inspired by shadcn's component-based approach, designed to facilitate the creation of browser extensions and VS Code extensions with multiple technology stacks. It provides a modular, interactive CLI experience that allows developers to build extensions progressively.

## Core Philosophy

### Component-Based Architecture
- **Modular Components**: Each extension feature (popup, content script, background worker) is an installable component
- **Multi-Stack Support**: Frontend in JS/TS, backend in Node.js/Python/Go
- **Progressive Enhancement**: Start minimal, add components as needed
- **Framework Flexibility**: Support for React, Vue, Svelte, and vanilla JS/TS

### Shadcn-Inspired Experience
- **Minimal Initial Setup**: No overwhelming configuration
- **Smart Defaults**: Sensible defaults with easy customization
- **Interactive Selection**: Intuitive CLI for component discovery and installation
- **Component Registry**: Curated ecosystem of official components

## Project Structure

```
extensionforge/
├── packages/
│   ├── cli/                          # Main CLI package (@extensionforge/cli)
│   │   ├── src/
│   │   │   ├── commands/
│   │   │   │   ├── init.js           # Project initialization
│   │   │   │   ├── add.js            # Component installation
│   │   │   │   ├── browse.js         # Component discovery
│   │   │   │   ├── dev.js            # Development server
│   │   │   │   ├── build.js          # Build system
│   │   │   │   └── package.js        # Extension packaging
│   │   │   ├── generators/
│   │   │   │   ├── project-scaffold.js
│   │   │   │   ├── component-installer.js
│   │   │   │   └── framework-adapter.js
│   │   │   ├── utils/
│   │   │   │   ├── dependency-resolver.js
│   │   │   │   ├── config-manager.js
│   │   │   │   ├── template-engine.js
│   │   │   │   └── validation.js
│   │   │   ├── prompts/
│   │   │   │   ├── init-wizard.js
│   │   │   │   └── component-selector.js
│   │   │   └── index.js
│   │   └── package.json
│   │
│   ├── core/                         # Shared utilities (@extensionforge/core)
│   │   ├── src/
│   │   │   ├── config/
│   │   │   ├── builders/             # Webpack, Vite builders
│   │   │   ├── adapters/             # Framework adapters
│   │   │   ├── validators/
│   │   │   └── helpers/
│   │   └── package.json
│   │
│   └── dev-server/                   # Development server (@extensionforge/dev-server)
│       ├── src/
│       │   ├── frontend-server.js
│       │   ├── backend-proxy.js
│       │   └── hot-reload.js
│       └── package.json
│
├── components/                       # Component registry
│   ├── ui/                          # Frontend UI components
│   │   ├── popup/
│   │   │   ├── vanilla/
│   │   │   ├── react/
│   │   │   ├── vue/
│   │   │   └── svelte/
│   │   ├── content-script/
│   │   ├── background-worker/
│   │   ├── options-page/
│   │   ├── sidebar/                  # VS Code sidebar
│   │   └── context-menu/
│   │
│   ├── backend/                     # Backend components
│   │   ├── auth/
│   │   │   ├── nodejs-express/
│   │   │   ├── python-flask/
│   │   │   ├── python-fastapi/
│   │   │   └── go-fiber/
│   │   ├── storage/
│   │   │   ├── chrome-storage/
│   │   │   ├── local-storage/
│   │   │   └── file-storage/         # For VS Code
│   │   ├── api-client/
│   │   └── database/
│   │       ├── sqlite/
│   │       └── postgresql/
│   │
│   └── platforms/                   # Platform-specific
│       ├── browser-extension/
│       │   ├── chrome-mv3/
│       │   └── firefox/
│       └── vscode-extension/
│           ├── command/
│           ├── tree-view/
│           └── webview/
│
├── templates/                       # Base project templates
│   ├── browser-extension/
│   │   ├── minimal/
│   │   └── full-featured/
│   └── vscode-extension/
│       ├── basic/
│       └── advanced/
│
├── docs/                           # Documentation
└── examples/                       # Example projects
```

## CLI Command Structure

### Core Commands

```bash
# Installation & Initialization
npm install -g @extensionforge/cli
extensionforge init [project-name]

# Component Management
extensionforge add <component>          # Install component
extensionforge remove <component>       # Remove component
extensionforge list                     # List installed components

# Component Discovery
extensionforge browse                   # Browse all components
extensionforge search <query>           # Search components

# Development
extensionforge dev                      # Start development server
extensionforge dev --backend python     # Start with specific backend

# Building & Packaging
extensionforge build                    # Build for production
extensionforge build --platform firefox # Platform-specific build
extensionforge package                  # Create extension package

# Utilities
extensionforge upgrade                  # Upgrade project
extensionforge validate                 # Validate project structure
```

## Interactive Selection Experience

### Initialization Wizard

```
✨ Welcome to ExtensionForge!

? What type of extension are you building?
❯ Browser Extension (Chrome, Firefox)
  VS Code Extension

? Choose your frontend framework:
❯ React + TypeScript
  Vue + TypeScript
  Svelte + TypeScript
  Vanilla JavaScript
  Vanilla TypeScript

? Do you need a backend? (y/N)

? Select backend stack:
❯ Node.js + Express
  Python + FastAPI
  Python + Flask
  Go + Fiber

? Which components do you want to start with?
◯ Popup window
◯ Content scripts
◯ Background worker
◯ Options page
◯ Storage management
◯ Context menus

✓ Creating your extension...
✓ Installing dependencies...
✓ Setting up development environment...

🎉 Project ready!
```

### Component Browser

```bash
extensionforge browse

┌─ ExtensionForge Components ──────────────────────────────────────┐
│                                                                  │
│  🎨 Frontend Components                                          │
│  ├─ popup              - Extension popup interface              │
│  ├─ content-script     - Page content manipulation              │
│  ├─ options-page       - Settings and configuration             │
│  ├─ background-worker  - Background processing                  │
│  └─ context-menu       - Right-click menu items                │
│                                                                  │
│  ⚙️  Backend Components                                          │
│  ├─ auth               - User authentication                    │
│  ├─ storage            - Data persistence                       │
│  ├─ api-client         - External API integration               │
│  └─ database           - Database integration                   │
│                                                                  │
│  📱 Platform Specific (VS Code)                                 │
│  ├─ command            - Command palette integration            │
│  ├─ tree-view          - Custom tree view provider             │
│  └─ webview            - Custom webview panel                  │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

## Configuration System

### Main Configuration

```javascript
// extensionforge.config.js
export default {
  // Project basics
  name: "My Extension",
  version: "1.0.0",
  platform: "browser", // browser | vscode
  
  // Frontend
  framework: "react",
  language: "typescript",
  
  // Backend (optional)
  backend: {
    runtime: "nodejs",     // nodejs | python | go
    framework: "express",  // express | flask | fastapi | fiber
    port: 3001
  },
  
  // Build settings
  build: {
    bundler: "webpack",    // webpack | vite
    minify: true,
    sourceMaps: true
  },
  
  // Components
  components: {
    popup: {
      enabled: true,
      framework: "react"
    },
    storage: {
      enabled: true,
      type: "chrome.storage"
    }
  }
}
```

## Technology Stack Support

### Frontend Options
- **React + TypeScript** (Primary)
- **Vue + TypeScript**
- **Svelte + TypeScript**  
- **Vanilla JavaScript**
- **Vanilla TypeScript**

### Backend Options
- **Node.js**
  - Express
  - Fastify
- **Python**
  - FastAPI
  - Flask
- **Go**
  - Fiber

### Platform Support
- **Browser Extensions**
  - Chrome (Manifest V3)
  - Firefox (WebExtension)
- **VS Code Extensions**
  - Commands
  - Tree Views
  - Webviews

## Component System

### Frontend Components

**Browser Extension Components:**
- `popup` - Extension popup window
- `content-script` - Page content manipulation
- `background-worker` - Service worker/background script
- `options-page` - Settings and configuration page
- `context-menu` - Right-click context menu items

**VS Code Extension Components:**
- `command` - Command palette commands
- `tree-view` - Custom sidebar tree view
- `webview` - Custom webview panels
- `status-bar` - Status bar items

### Backend Components

- `auth` - User authentication system
- `storage` - Data persistence layer
- `api-client` - External API integration
- `database` - Database integration (SQLite, PostgreSQL)

### Component Installation Flow

```bash
extensionforge add popup

? Choose framework for popup:
❯ React + TypeScript
  Vue + TypeScript
  Vanilla TypeScript

? Select features:
◯ Authentication integration
◯ Dark/light theme support
◯ Form validation

✓ Installing popup component...
✓ Updated manifest.json
✓ Updated build configuration
✓ Added component files

📁 Files created:
  src/popup/Popup.tsx
  src/popup/popup.html
  src/popup/popup.css
```

## Development Workflow

### 1. Quick Start

```bash
# Create new extension
extensionforge init my-extension
cd my-extension

# Add components
extensionforge add popup
extensionforge add storage

# Start development
extensionforge dev
```

### 2. Development Features

- **Hot Reload**: Automatic code reload
- **Extension Reload**: Browser extension auto-reload
- **Backend Integration**: Automatic backend server startup
- **Error Overlay**: Clear error reporting
- **Component Preview**: Test components in isolation

### 3. Build and Package

```bash
# Development build
extensionforge build

# Production build  
extensionforge build --prod

# Create extension package
extensionforge package

# Platform-specific builds
extensionforge build --platform firefox
```

## Integration with React Apps

### Generated Bridge Code

```typescript
// Auto-generated when using React components
import { useExtension } from '@extensionforge/react-hooks';

function MyPopup() {
  const { sendMessage, storage } = useExtension();
  
  const handleSaveData = async () => {
    await storage.set({ userData: data });
    await sendMessage({ type: 'DATA_SAVED' });
  };
  
  return (
    <div>
      <button onClick={handleSaveData}>
        Save Data
      </button>
    </div>
  );
}
```

## Package Structure

### Main Packages

```json
{
  "@extensionforge/cli": "Main CLI package",
  "@extensionforge/core": "Core utilities and builders", 
  "@extensionforge/dev-server": "Development server",
  "@extensionforge/react-hooks": "React integration hooks",
  "@extensionforge/vue-composables": "Vue integration composables"
}
```

### Component Dependencies

Components automatically manage their dependencies:
- Framework-specific packages (React, Vue, Svelte)
- Build tool configurations (Webpack, Vite)
- Type definitions
- Testing utilities

## Success Metrics

### Developer Experience
- **Time to First Extension**: < 5 minutes from init to working extension
- **Component Installation**: < 30 seconds per component
- **Build Performance**: Fast development builds
- **Error Resolution**: Clear error messages and suggestions

### Adoption Metrics  
- CLI downloads and usage
- Most popular components
- Community contributions
- GitHub stars and issues

## Implementation Phases

### Phase 1: Core Foundation (Months 1-2)
- Basic CLI with init, add, build commands
- Browser extension support (Chrome MV3)
- React + TypeScript support
- Core components (popup, content-script, background)

### Phase 2: Multi-Stack Support (Months 3-4)
- Vue and Svelte support
- Backend integration (Node.js, Python, Go)
- Firefox extension support
- Storage and auth components

### Phase 3: VS Code Extensions (Months 5-6)
- VS Code extension platform support
- VS Code specific components
- Enhanced development tools
- Testing framework integration

This streamlined plan focuses on the essential features you want: browser extensions, VS Code extensions, multi-stack backend support, and a great developer experience inspired by shadcn's approach.

## Detailed File and Folder Structure Explanation

### Root Level Structure

```
extensionforge/
├── packages/          # Monorepo packages (different npm packages)
├── components/        # Component templates and registry
├── templates/         # Base project scaffolds
├── docs/             # Documentation website
└── examples/         # Sample extension projects
```

### Packages Directory (`/packages/`)

#### CLI Package (`/packages/cli/`)
**Purpose**: Main command-line interface that users install globally

```
packages/cli/
├── src/
│   ├── commands/              # Individual CLI commands
│   │   ├── init.js           # "extensionforge init" - creates new project
│   │   ├── add.js            # "extensionforge add popup" - adds components
│   │   ├── browse.js         # "extensionforge browse" - shows component list
│   │   ├── dev.js            # "extensionforge dev" - starts dev server
│   │   ├── build.js          # "extensionforge build" - builds extension
│   │   └── package.js        # "extensionforge package" - creates .zip/.crx
│   │
│   ├── generators/           # Code generation logic
│   │   ├── project-scaffold.js    # Creates initial project structure
│   │   ├── component-installer.js # Installs individual components  
│   │   └── framework-adapter.js   # Adapts components to React/Vue/etc
│   │
│   ├── utils/               # Helper utilities
│   │   ├── dependency-resolver.js # Figures out which npm packages to install
│   │   ├── config-manager.js     # Reads/writes extensionforge.config.js
│   │   ├── template-engine.js    # Processes template files with variables
│   │   └── validation.js         # Validates project structure
│   │
│   ├── prompts/             # Interactive CLI prompts
│   │   ├── init-wizard.js        # Questions during "extensionforge init"
│   │   └── component-selector.js # Questions during "extensionforge add"
│   │
│   └── index.js            # Main CLI entry point
│
└── package.json           # npm package config for CLI
```

#### Core Package (`/packages/core/`)
**Purpose**: Shared utilities used by CLI and other packages

```
packages/core/
├── src/
│   ├── config/              # Configuration management
│   │   ├── schema.js        # Defines valid config options
│   │   ├── defaults.js      # Default configuration values
│   │   └── validation.js    # Validates user config
│   │
│   ├── builders/            # Build system implementations
│   │   ├── webpack-builder.js   # Webpack configuration generator
│   │   ├── vite-builder.js      # Vite configuration generator
│   │   └── manifest-builder.js  # Creates manifest.json for extensions
│   │
│   ├── adapters/            # Framework-specific code generators
│   │   ├── react-adapter.js     # Generates React components
│   │   ├── vue-adapter.js       # Generates Vue components
│   │   ├── svelte-adapter.js    # Generates Svelte components
│   │   └── vanilla-adapter.js   # Generates vanilla JS components
│   │
│   ├── validators/          # Code and structure validation
│   │   ├── manifest-validator.js    # Validates extension manifest
│   │   ├── component-validator.js  # Validates component structure
│   │   └── compatibility-checker.js # Checks component compatibility
│   │
│   └── helpers/            # General utilities
│       ├── file-utils.js        # File system operations
│       ├── dependency-utils.js  # npm dependency management
│       └── platform-utils.js    # Platform-specific helpers
│
└── package.json
```

#### Dev Server Package (`/packages/dev-server/`)
**Purpose**: Development server for hot reload and backend integration

```
packages/dev-server/
├── src/
│   ├── frontend-server.js   # Serves frontend files with hot reload
│   ├── backend-proxy.js     # Proxies API calls to backend server
│   └── hot-reload.js        # WebSocket server for live reload
│
└── package.json
```

### Components Directory (`/components/`)
**Purpose**: Registry of installable components with templates

#### UI Components (`/components/ui/`)

```
components/ui/popup/react/
├── component.json          # Metadata about this component
├── template/              # Files to copy when installing
│   ├── Popup.tsx          # Main React component
│   ├── popup.html         # HTML file for extension
│   ├── popup.css          # Styles
│   └── index.ts           # Entry point
├── config.js              # Installation configuration
└── hooks/                 # Scripts that run during installation
    ├── pre-install.js     # Runs before copying files
    └── post-install.js    # Runs after copying files (updates configs)
```

**What each UI component does:**
- `popup/` - Creates the extension's popup window (when you click the extension icon)
- `content-script/` - Creates scripts that run on web pages to modify content
- `background-worker/` - Creates service worker for background processing
- `options-page/` - Creates settings/preferences page for the extension
- `context-menu/` - Adds right-click menu items to web pages

#### Backend Components (`/components/backend/`)

```
components/backend/auth/nodejs-express/
├── component.json          # Component metadata
├── template/              # Backend code templates
│   ├── auth-middleware.js  # Express middleware for authentication
│   ├── auth-routes.js     # API routes for login/logout
│   ├── jwt-utils.js       # JWT token utilities
│   └── config.js          # Auth configuration
├── config.js              # Installation config
└── hooks/
    └── post-install.js    # Updates backend server configuration
```

**What each backend component does:**
- `auth/` - User authentication system (login, JWT tokens, sessions)
- `storage/` - Data persistence (save/load user data, settings)
- `api-client/` - Makes HTTP requests to external APIs
- `database/` - Database integration (SQLite for simple, PostgreSQL for complex)

#### Platform Components (`/components/platforms/`)

```
components/platforms/browser-extension/chrome-mv3/
├── component.json
├── template/
│   ├── manifest.json      # Chrome extension manifest template
│   ├── webpack.config.js  # Build configuration for Chrome
│   └── permissions.js     # Chrome permission helpers
└── config.js
```

**What platform components do:**
- `browser-extension/chrome-mv3/` - Chrome extension specific configuration
- `browser-extension/firefox/` - Firefox extension specific configuration  
- `vscode-extension/` - VS Code extension specific setup

### Templates Directory (`/templates/`)
**Purpose**: Complete project templates for quick start

```
templates/browser-extension/minimal/
├── src/                   # Source code structure
├── public/               # Static assets
├── package.json          # Dependencies
├── extensionforge.config.js  # Default configuration
├── webpack.config.js     # Build configuration
└── README.md            # Getting started guide
```

**What templates provide:**
- **Minimal**: Basic project structure with essential files
- **Full-featured**: Complete setup with multiple components pre-installed

### Examples Directory (`/examples/`)
**Purpose**: Working example extensions for learning

```
examples/todo-extension/
├── src/                  # Complete working extension
├── backend/             # Optional backend code
├── README.md           # How to run this example
└── package.json
```

## How It All Works Together

### 1. When User Runs `extensionforge init`:
```javascript
// packages/cli/src/commands/init.js
1. Shows interactive prompts (prompts/init-wizard.js)
2. User selects platform, framework, components
3. Copies base template (templates/browser-extension/minimal/)
4. Installs selected components (generators/component-installer.js)
5. Generates configuration files (utils/config-manager.js)
6. Installs npm dependencies (utils/dependency-resolver.js)
```

### 2. When User Runs `extensionforge add popup`:
```javascript
// packages/cli/src/commands/add.js
1. Finds popup component (components/ui/popup/react/)
2. Reads component.json metadata
3. Checks compatibility with existing project
4. Copies template files to user's project
5. Runs post-install hooks to update configs
6. Installs any new dependencies
```

### 3. When User Runs `extensionforge dev`:
```javascript
// packages/cli/src/commands/dev.js
1. Starts frontend dev server (packages/dev-server/)
2. Starts backend server if configured
3. Sets up hot reload for extension files
4. Watches for file changes and rebuilds
```

### 4. When User Runs `extensionforge build`:
```javascript
// packages/cli/src/commands/build.js
1. Uses appropriate builder (core/builders/webpack-builder.js)
2. Generates manifest.json (core/builders/manifest-builder.js)
3. Bundles all frontend code
4. Creates extension package structure
```

This architecture allows users to start simple and add complexity progressively, just like shadcn's approach with UI components.
