# CLAUDE.md - DropKick.js Repository Guide

## Project Overview

**DropKick** is a JavaScript plugin for creating beautiful, graceful, and painless custom dropdowns. It enhances native HTML `<select>` elements with customizable styling and advanced features while maintaining accessibility and fallback to native selects on mobile devices.

- **Version**: 2.0.3
- **Main Files**: `dropkick.js` (945 lines), `dropkick.css`
- **Authors**: Wil Wilsman (@wilwilsman), Robert DeLuca (@robdel12)
- **Repository**: robdel12/DropKick

## Repository Structure

```
DropKick/
├── dropkick.js              # Main source file (945 lines)
├── css/
│   ├── dropkick.scss        # SASS source for styling
│   └── dropkick.css         # Compiled CSS
├── production/
│   ├── dropkick.min.js      # Minified JS (built by Gulp)
│   └── css/
│       └── dropkick.css     # Production CSS
├── tests/
│   ├── src/
│   │   ├── runner.html      # QUnit test runner
│   │   ├── iframe.html      # iFrame-specific test runner
│   │   ├── qunit-1.14.0.js  # QUnit framework
│   │   └── qunit-1.14.0.css
│   └── unit/
│       ├── tests.js         # Main unit tests
│       └── tests_iframe.js  # iFrame-specific tests
├── examples/                # Example implementations
├── gulpfile.js             # Build configuration
├── package.json            # NPM dependencies
├── bower.json              # Bower configuration
└── readme.md               # User-facing documentation
```

## Architecture & Code Organization

### Main Source File (`dropkick.js`)

The source file is organized as a single IIFE (Immediately Invoked Function Expression) with the following structure:

1. **IE Polyfills** (lines 9-10): Array.indexOf, Array.forEach, Event.preventDefault, Event.stopPropagation, addEventListener, CustomEvent
2. **Global Detection**: `window.isMobile`, `window.isIframe`
3. **DK Cache**: `dkCache` object stores all DropKick instances
4. **Dropkick Constructor**: Main object constructor (line 24)
5. **Utilities Object** (`_`): Helper functions for DOM manipulation (line 74)
   - `hasClass`, `addClass`, `removeClass`, `toggleClass`
   - `extend` (shallow object merge)
   - Other DOM utilities
6. **Default Options** (line 55): `initialize`, `change`, `open`, `close`, `search`
7. **Prototype Methods**: All public API methods

### Key Design Patterns

- **Constructor Pattern**: `new Dropkick(selector, options)`
- **Safety Check**: Works with or without `new` keyword
- **Data Attribute Caching**: Uses `data-dkcacheid` to prevent duplicate initialization
- **Event-Driven**: Callbacks for `initialize`, `change`, `open`, `close`
- **Mobile Detection**: Automatically falls back to native select on mobile (unless `mobile: true` option is set)
- **Vanilla JS**: No dependencies (jQuery plugin wrapper included)

### CSS/SCSS Structure

- **SASS Variables**: Customizable colors, borders, border-radius
- **Prefixed Mixins**: Custom mixins (`dk-pre`, `dk-bxsz`, `dk-txtflow`) for vendor prefixes
- **Box-Sizing**: All elements use `border-box`
- **Class Naming**: `.dk-select`, `.dk-selected`, `.dk-option`, `.dk-option-selected`, `.dk-option-disabled`

## Development Setup

### Prerequisites

- Node.js >= 0.10.0
- npm (comes with Node.js)

### Installation

```bash
npm install
```

This installs all development dependencies:
- gulp (build system)
- gulp-qunit (test runner)
- gulp-jshint (linting)
- gulp-sass (SASS compilation)
- gulp-uglify (minification)
- gulp-concat, gulp-rename (file manipulation)

## Build System (Gulp)

### Available Tasks

Run from command line using `gulp [task-name]`:

- **`gulp`** (default): Runs `sass`, `test`, and `scripts` tasks in sequence
- **`gulp lint`**: Runs JSHint on `dropkick.js`
- **`gulp sass`**: Compiles SCSS to CSS
  - Input: `css/*.scss`
  - Output: `css/` and `production/css/`
- **`gulp scripts`**: Minifies JS
  - Input: `dropkick.js`
  - Output: `production/dropkick.min.js`
- **`gulp test`**: Runs QUnit tests via `tests/src/runner.html`
- **`gulp watch`**: Watches for changes
  - Watches `dropkick.js` → runs `lint` and `scripts`
  - Watches `css/*.scss` → runs `sass`

### Build Workflow

1. Make changes to `dropkick.js` or `css/dropkick.scss`
2. Run `gulp` to build, test, and minify
3. Check that all tests pass
4. Production files are automatically generated

## Testing

### Test Framework

- **QUnit 1.14.0**: Unit testing framework
- **Test Location**: `tests/unit/tests.js`
- **Test Runner**: `tests/src/runner.html`
- **iFrame Tests**: `tests/unit/tests_iframe.js`, `tests/src/iframe.html` (currently disabled in gulpfile.js:41-42)

### Test Structure

```javascript
QUnit.test("Test name", expectedAssertions, function(assert) {
  var dk = new Dropkick("#normal_select");
  assert.equal(dk.length, 52);
});
```

### Test Conventions

- Tests use a select with `id="normal_select"` (52 options - US states)
- Each test creates a new Dropkick instance
- Tests verify:
  - Initialization and DOM insertion
  - Opening/closing behavior
  - Option selection
  - Search functionality
  - Add/remove options
  - Disable/enable functionality
  - Reset behavior

### Testing Requirements for Contributions

**CRITICAL**: When adding features or fixing bugs:

1. **Write Tests First or Alongside**: Every feature needs a test
2. **Bug Fixes Require Tests**: Reproduce the bug in a test, then fix it
3. **Run Full Test Suite**: Execute `gulp` before submitting changes
4. **All Tests Must Pass**: PRs with failing tests will not be accepted

## Code Style & Conventions

### JavaScript Style

Based on analysis of `dropkick.js`:

1. **Indentation**: 2 spaces (no tabs)
2. **Semicolons**: Always use semicolons
3. **Quotes**: Double quotes for strings
4. **Spacing**:
   - Space after keywords: `if (`, `function (`, `for (`
   - Space around operators: `var i = 0`
   - No space before function parentheses in definitions: `function()`
5. **Variable Declarations**: Multiple vars with commas
   ```javascript
   var
     dkCache = {},
     dkIndex = 0,
     Dropkick = function() {};
   ```
6. **Braces**: Opening brace on same line
7. **Comments**: Use `//` for single-line, avoid multi-line `/* */` except for file headers
8. **Function Naming**: camelCase for functions and methods

### SCSS Style

1. **Nesting**: Moderate nesting for related selectors
2. **Variables**: Use SASS variables with `!default` for customization
3. **Mixins**: Prefix custom mixins with `dk-` to avoid conflicts
4. **Vendor Prefixes**: Use mixins, not hand-written prefixes

### Naming Conventions

- **Classes**: `.dk-select`, `.dk-option`, `.dk-option-selected` (lowercase with hyphens)
- **Data Attributes**: `data-dkcacheid` (lowercase)
- **JavaScript Variables**: camelCase (`dkCache`, `selectedIndex`)

## Making Changes

### Contribution Workflow

1. **Fork the repository**
2. **Run `npm install`** to install dependencies
3. **Make your changes**
   - Follow the existing code style (see above)
   - Add or modify features
4. **Write tests**
   - Add tests to `tests/unit/tests.js`
   - Test both the feature and edge cases
5. **Run `gulp`**
   - Ensures tests pass
   - Lints code
   - Builds minified version
6. **Verify all tests pass**
7. **Create a pull request**
   - Tag related GitHub issues
   - Explain what changed and why

### Pull Request Requirements

- All tests must pass
- Code must follow existing style conventions
- New features must include tests
- Bug fixes must include regression tests
- No JSHint errors

## Key Files Reference

| File | Purpose | When to Modify |
|------|---------|----------------|
| `dropkick.js` | Main source code | Adding features, fixing bugs |
| `css/dropkick.scss` | Styling source | Changing styles, adding themes |
| `tests/unit/tests.js` | Unit tests | Adding test coverage |
| `gulpfile.js` | Build configuration | Modifying build process |
| `package.json` | NPM dependencies | Adding dev dependencies |
| `readme.md` | User documentation | Updating API docs, usage examples |

## API Reference Quick Guide

### Constructor

```javascript
new Dropkick(selector, options)
```

- `selector`: String (ID) or HTMLSelectElement
- `options`: Object with callbacks and settings

### Options

- `initialize`: Function called after initialization
- `change`: Function called when value changes
- `open`: Function called when dropdown opens
- `close`: Function called when dropdown closes
- `search`: "strict" | "partial" | "fuzzy"
- `mobile`: Boolean (default: false)

### Properties

- `dk.value` - Current value
- `dk.disabled` - Disabled state
- `dk.length` - Number of options
- `dk.options` - Array of options
- `dk.selectedOptions` - Array of selected options
- `dk.selectedIndex` - Index of first selected option

### Methods

- `dk.add(elem, before)` - Add option
- `dk.item(index)` - Get option at index
- `dk.remove(index)` - Remove option
- `dk.disable(elem, disabled)` - Disable/enable
- `dk.reset(clear)` - Reset selection
- `dk.refresh()` - Rebuild DropKick
- `dk.dispose()` - Remove DropKick
- `dk.open()` - Open dropdown
- `dk.close()` - Close dropdown
- `dk.select(elem, disabled)` - Select option
- `dk.selectOne(elem, disabled)` - Select and scroll to option
- `dk.search(pattern, mode)` - Search options

## AI Assistant Guidelines

### When Working on This Repository

1. **Always Run Tests**: Execute `gulp` after making any changes to verify nothing broke
2. **Follow Code Style**: Match the existing 2-space indentation, double quotes, and semicolon usage
3. **Write Tests for Changes**:
   - New feature? Add test to `tests/unit/tests.js`
   - Bug fix? Add regression test
   - Use QUnit.test() format with expected assertion count
4. **Don't Modify Polyfills**: Lines 9-10 in `dropkick.js` contain IE polyfills - avoid changing these
5. **Preserve Backward Compatibility**: This is a public library - breaking changes require major version bump
6. **Mobile Behavior**: Remember that DropKick disables itself on mobile by default (unless `mobile: true`)
7. **Update Production Files**: Run `gulp` to regenerate `production/dropkick.min.js`

### Common Tasks

**Adding a new method to DropKick:**
1. Add method to `Dropkick.prototype` in `dropkick.js`
2. Add corresponding test in `tests/unit/tests.js`
3. Document in `readme.md` under Methods section
4. Run `gulp` to test and build

**Fixing a bug:**
1. Reproduce bug in a test (should fail)
2. Fix bug in `dropkick.js`
3. Run `gulp` to verify test passes
4. Commit with descriptive message

**Styling changes:**
1. Modify `css/dropkick.scss` (not the compiled CSS)
2. Run `gulp sass` or `gulp` to compile
3. Test in `examples/` directory

### Files to Never Manually Edit

- `production/dropkick.min.js` - Generated by Gulp
- `css/dropkick.css` - Generated from SCSS
- `production/css/dropkick.css` - Generated from SCSS

### Understanding the Cache System

DropKick uses a caching system to prevent duplicate initialization:
- Each select element gets a `data-dkcacheid` attribute
- DropKick instances are stored in `dkCache` object
- Calling `new Dropkick()` on an already-initialized select returns the cached instance
- This prevents memory leaks and duplicate DOM elements

### Mobile Detection

```javascript
window.isMobile = /Android|webOS|iPhone|iPad|iPod|BlackBerry|IEMobile|Opera Mini/i.test(navigator.userAgent);
```

- On mobile devices, DropKick returns `false` (doesn't initialize) unless `opts.mobile === true`
- This preserves native mobile select behavior which is often better UX

## Version History (Recent)

- **2.0.3**: Current version
- Recent commits:
  - af04be7: Fix examples
  - 4926a13: Combobox now inherits selected option's className
  - 273fb70: Reworking iFrame tests
  - 00db4d7: Closes #263 #251 #262

## Additional Resources

- **Issues**: http://github.com/robdel12/DropKick/issues
- **Bower**: `bower install dropkick --save-dev`
- **Main Exports**: `dropkick.js`, `dropkick.css`

## Summary

DropKick is a well-structured, vanilla JavaScript plugin with:
- Single source file architecture (~945 lines)
- Comprehensive test coverage using QUnit
- Gulp-based build system
- SASS styling with customization variables
- Mobile-aware fallback behavior
- No runtime dependencies

When contributing, prioritize test coverage, code style consistency, and backward compatibility.
