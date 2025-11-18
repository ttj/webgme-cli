# WebGME CLI - AI Assistant Guide

## Project Overview

**WebGME CLI** is a command-line interface tool for managing WebGME applications. It provides commands for creating, removing, installing, and managing WebGME components including plugins, decorators, visualizers, addons, seeds, routers, and layouts.

- **Language**: JavaScript (Node.js)
- **Package Manager**: npm
- **Version**: 2.8.5
- **License**: MIT
- **Repository**: https://github.com/webgme/webgme-cli

## Purpose and Core Functionality

This tool allows developers to:
- Initialize new WebGME applications
- Create new components (plugins, addons, decorators, visualizers, etc.)
- Import components from other WebGME projects
- Manage and configure WebGME projects
- Start WebGME applications
- Generate Docker configurations for deployment

## Codebase Structure

```
webgme-cli/
├── bin/                      # Executable scripts for CLI commands
│   ├── webgme               # Main CLI entry point
│   ├── webgme-new*          # Create new components
│   ├── webgme-import*       # Import components
│   ├── webgme-ls*           # List components
│   ├── webgme-rm*           # Remove components
│   ├── webgme-enable*       # Enable components
│   ├── webgme-disable*      # Disable components
│   └── ...                  # Other CLI commands
├── src/                     # Source code
│   ├── BaseManager.js       # Base class for all managers
│   ├── ComponentManager.js  # Base for component-specific managers
│   ├── PluginManager.js     # Plugin management
│   ├── AddonManager.js      # Addon management
│   ├── DecoratorManager.js  # Decorator management
│   ├── VisualizerManager.js # Visualizer management
│   ├── SeedManager.js       # Seed project management
│   ├── RouterManager.js     # Router management
│   ├── LayoutManager.js     # Layout management
│   ├── DockerizeManager.js  # Docker configuration generation
│   ├── utils.js             # Utility functions
│   ├── Logger.js            # Logging utilities
│   ├── BinUtils.js          # CLI utilities
│   ├── shim/                # Shim layer for WebGME generators
│   │   ├── PluginGenerator.js
│   │   ├── AddonGenerator.js
│   │   └── ...
│   ├── mixins/              # Reusable mixins for components
│   │   └── Enableable/      # Enable/disable functionality
│   └── res/                 # Resource templates
│       ├── config/          # Configuration templates
│       ├── package.template.json
│       ├── app.js
│       ├── globals.js
│       └── *.ejs            # EJS templates for generation
├── test/                    # Test files
│   ├── *.spec.js            # Test specifications
│   ├── res/                 # Test resources
│   └── plugins/             # Plugin-specific tests
├── index.js                 # Module entry point
└── package.json             # Project metadata and dependencies
```

## Architecture and Design Patterns

### Manager Pattern

The codebase uses a **Manager pattern** where each component type has its own manager class:

1. **BaseManager** - Provides base functionality for all managers:
   - Project initialization (`init`)
   - Starting WebGME apps (`start`)
   - Creating base file structures
   - Package.json management

2. **ComponentManager** - Extends BaseManager for component-specific operations:
   - Listing components (`ls`)
   - Removing components (`rm`)
   - Importing components (`import`)
   - Configuration management
   - Preprocessing actions

3. **Specific Managers** - Extend ComponentManager:
   - `PluginManager` - Manages plugins
   - `AddonManager` - Manages addons
   - `DecoratorManager` - Manages decorators
   - `VisualizerManager` - Manages visualizers
   - `SeedManager` - Manages seed projects
   - `RouterManager` - Manages routers
   - `LayoutManager` - Manages layouts

### Key Design Principles

1. **Convention over Configuration**: Public methods (not starting with `_`) are automatically exposed as CLI actions
2. **Preprocessing**: All public methods are wrapped with `_preprocess` to ensure proper setup
3. **Singular/Plural Naming**: Managers use singular names (`plugin`), config uses plural (`plugins`)
4. **Template-based Generation**: Uses EJS templates for generating boilerplate code
5. **Configuration-centric**: All component metadata stored in `webgme-setup.json`

## Configuration Files

### webgme-setup.json

This is the **central configuration file** for a WebGME CLI project. Structure:

```json
{
  "components": {
    "plugins": {},
    "addons": {},
    "decorators": {},
    "visualizers": {},
    "seeds": {},
    "routers": {},
    "layouts": {}
  },
  "dependencies": {
    "plugins": {},
    "addons": {},
    "decorators": {},
    "visualizers": {},
    "seeds": {},
    "routers": {},
    "layouts": {}
  }
}
```

- **components**: Local components created in this project
- **dependencies**: Components imported from other projects

### config/config.webgme.js

Generated WebGME configuration file that gets updated automatically when components are added/removed.

## Development Workflows

### Adding a New Component Type Manager

When adding a new manager:

1. Create `src/NewComponentManager.js` extending `ComponentManager`
2. Set `this._name` to singular form (e.g., "widget")
3. Implement component-specific methods (e.g., `new`)
4. Add to exports in `index.js`
5. Create corresponding bin scripts in `bin/` directory
6. Add generator shim in `src/shim/` if needed

### Testing Workflow

Tests are written using **Mocha** with **Chai** assertions:

```javascript
// Test structure
describe('Component tests', function() {
  before(function(done) {
    // Setup test project
  });

  describe('new component', function() {
    it('should create component', function(done) {
      // Test implementation
    });
  });
});
```

**Running Tests**:
```bash
npm test              # Run all tests
npm run test-basic    # Run basic tests only
npm run test-cover    # Run with coverage
```

**Test Environment**:
- Tests create temporary projects in `test-tmp/`
- Uses `test/res/` for test fixtures
- Tests clean up after themselves

### Code Style

- **Linter**: JSHint (configured in `.jshintrc`)
- **Formatter**: Prettier (automatically runs on PRs)
- **Style**: "use strict" mode, consistent naming conventions
- **Indentation**: 2 spaces

### Git Workflow

1. **Branches**: Feature branches for development
2. **PRs**: All changes via pull requests
3. **CI**: Travis CI for automated testing (Node 8, 10)
4. **Prettier**: Automatic code formatting on PRs
5. **Publishing**: GitHub Actions publishes to npm on release

## Key Utilities and Functions

### src/utils.js

Critical utility functions:

- `getRootPath(startPath)` - Find project root (looks for webgme-setup.json)
- `changeToRootDir(startPath)` - Navigate to project root
- `getConfig(startPath)` - Read webgme-setup.json
- `saveConfig(config)` - Write webgme-setup.json
- `updateWebGMEConfig(root)` - Regenerate config.webgme.js
- `installProject(project, isDev, callback)` - Install npm dependency
- `getPackageName(project)` - Extract package name from project identifier
- `getConfigPath(pkgName)` - Get path to project's webgme-setup.json
- `getGMEConfigPath(pkgName)` - Get path to project's config.webgme.js

### src/Logger.js

Logging interface with event emitter for testability:

```javascript
logger.write(msg)   // Standard output
logger.info(msg)    // Info level
logger.error(msg)   // Error level
```

## Common Operations

### Creating a New WebGME Project

```javascript
const BaseManager = require('./src/BaseManager');
const manager = new BaseManager();
manager.init({ name: 'MyProject' }, callback);
```

This creates:
- Directory structure (src/, test/, config/)
- package.json
- webgme-setup.json
- config files
- .gitignore

### Adding a Component

```javascript
const PluginManager = require('./src/PluginManager');
const manager = new PluginManager();
manager.new({ pluginID: 'MyPlugin' }, callback);
```

This:
1. Generates component files from templates
2. Updates webgme-setup.json
3. Updates config.webgme.js
4. Creates src/ and test/ directories

### Importing from Another Project

```javascript
manager.import({
  name: 'ComponentName',
  project: 'github-user/repo'  // or npm package name
}, callback);
```

This:
1. Installs the project as npm dependency
2. Reads the project's config
3. Adds component reference to dependencies
4. Updates config.webgme.js

## Important Conventions

### File Naming

- **Managers**: `{Component}Manager.js` (e.g., PluginManager.js)
- **Tests**: `{component}.spec.js` (e.g., plugin.spec.js)
- **CLI scripts**: `webgme-{action}-{component}` (e.g., webgme-new-plugin)
- **Generators**: `{Component}Generator.js` in `src/shim/`

### Method Naming

- **Public actions**: No underscore prefix (exposed as CLI commands)
- **Private helpers**: Underscore prefix `_methodName`
- **Reserved**: `init` is reserved by BaseManager

### Configuration Keys

- **this._name**: Singular form used in CLI (e.g., "plugin")
- **this._group**: Plural form used in config (e.g., "plugins")
- **this._webgmeName**: Name used in WebGME config (usually same as _name)

### Path Conventions

- **Component paths**: Stored as forward-slash paths in config (cross-platform)
- **File operations**: Use `path.sep` and `path.join()` for actual operations
- **Relative paths**: Always relative to project root in config

## Dependencies

### Core Dependencies

- **commander**: CLI framework (custom fork from brollb/commander.js)
- **webgme-engine**: WebGME core engine
- **lodash**: Utility functions
- **ramda**: Functional programming utilities
- **q**: Promise library
- **fs-extra**: Enhanced file system operations
- **rimraf**: Recursive file deletion
- **mkdirp**: Recursive directory creation

### Dev Dependencies

- **mocha**: Test framework
- **chai**: Assertion library
- **sinon**: Test doubles
- **istanbul**: Code coverage
- **webgme**: Full WebGME (for testing)

## AI Assistant Guidelines

### When Making Changes

1. **Always check project root**: Use `utils.getRootPath()` to verify you're in a WebGME project
2. **Update both configs**: When adding/removing components, update both `webgme-setup.json` and regenerate `config.webgme.js`
3. **Follow naming conventions**: Use singular for manager names, plural for config keys
4. **Write tests**: Add corresponding test in `test/` directory
5. **Use preprocessing**: Public methods in managers are auto-wrapped with preprocessing

### Common Pitfalls to Avoid

1. **Don't skip config updates**: Always call `utils.updateWebGMEConfig()` after config changes
2. **Don't use backslashes in paths**: Store paths with forward slashes in config
3. **Don't forget cleanup**: Tests should clean up temporary directories
4. **Don't modify require cache carelessly**: Only clear cache when you control the file lifecycle
5. **Don't assume webgme-engine vs webgme**: Projects may use either package

### Testing Guidelines

1. **Setup**: Use `utils.getCleanProject()` for test projects
2. **Isolation**: Each test suite should be independent
3. **Cleanup**: Use `after()` hooks to remove test artifacts
4. **Async**: Use callbacks or promises consistently
5. **Mocking**: Use sinon for external dependencies

### Code Organization

1. **Keep managers focused**: One manager per component type
2. **Extract common logic**: Use ComponentManager for shared functionality
3. **Utilities in utils.js**: General helper functions go in utils.js
4. **Generators in shim/**: WebGME generator wrappers go in shim directory
5. **Templates in res/**: All template files in src/res/

### Documentation

1. **JSDoc comments**: Add for public APIs
2. **Inline comments**: Explain complex logic
3. **README updates**: Update main README.md for user-facing changes
4. **Changelog**: Document breaking changes

### Error Handling

1. **Validate inputs**: Check required parameters early
2. **Provide context**: Error messages should be actionable
3. **Use callbacks**: Follow Node.js error-first callback pattern
4. **Log appropriately**: Use logger methods for user feedback

### Working with Templates

Templates are in `src/res/` and use EJS:

```javascript
const template = _.template(fs.readFileSync(templatePath));
const output = template({ name: 'MyComponent' });
```

Common template variables:
- `name`: Component name
- `webgmeVersion`: Version from package.json
- Project-specific metadata

## CLI Command Structure

Commands follow the pattern: `webgme [action] [component] [name] [options]`

Examples:
```bash
webgme init MyProject
webgme new plugin MyPlugin
webgme import plugin PluginName user/repo
webgme ls plugin
webgme rm addon MyAddon
webgme start
```

## Project Root Detection

WebGME CLI identifies project roots by looking for `webgme-setup.json`:

```javascript
// Walks up directory tree until finding webgme-setup.json
const root = utils.getRootPath();
if (!root) {
  throw new Error('Not in a WebGME project');
}
```

This allows running commands from any subdirectory within a WebGME project.

## Version Information

- **Current Version**: 2.8.5
- **Node.js Support**: >= 8
- **WebGME Engine**: ^2.23.0
- **Travis CI**: Tests on Node 8 and 10

## Additional Resources

- **WebGME Wiki**: https://github.com/webgme/webgme/wiki
- **Extensions**: https://webgme.org/?tab=extensions
- **Documentation**: https://webgme.readthedocs.io/

---

## Quick Reference for Common Tasks

### Initialize a new project
```javascript
const BaseManager = require('./src/BaseManager');
new BaseManager().init({ name: 'ProjectName' }, callback);
```

### Create a new plugin
```javascript
const PluginManager = require('./src/PluginManager');
new PluginManager().new({ pluginID: 'PluginName' }, callback);
```

### List all plugins
```javascript
const PluginManager = require('./src/PluginManager');
new PluginManager().ls({}, callback);
```

### Import a component
```javascript
const PluginManager = require('./src/PluginManager');
new PluginManager().import({
  name: 'ComponentName',
  project: 'npm-package-or-github-repo'
}, callback);
```

### Remove a plugin
```javascript
const PluginManager = require('./src/PluginManager');
new PluginManager().rm({ name: 'PluginName' }, callback);
```

---

*Last Updated: 2025-11-18*
*Generated for AI assistants working with the webgme-cli codebase*
