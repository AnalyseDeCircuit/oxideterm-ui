# Changelog

All notable changes to OxideTerm UI will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.0] - 2026-03-03

### Added

#### Components (17 total)
- **Button** - Versatile button with 5 variants (default, destructive, outline, ghost, link) and 4 sizes
- **Input** - Text input field with focus states
- **Checkbox** - Accessible checkbox built on Radix UI
- **RadioGroup** - Radio button group with keyboard navigation
- **Select** - Dropdown select with search and scroll support
- **Label** - Form label with peer styling
- **Tabs** - Tab navigation with roving focus
- **Separator** - Horizontal/vertical visual divider
- **Dialog** - Modal dialog with backdrop and focus trap
- **DropdownMenu** - Dropdown menu with nested submenus
- **ContextMenu** - Right-click context menu
- **Toast** - Toast notification system with auto-dismiss
- **Toaster** - Toast container with positioning
- **Progress** - Progress bar with indeterminate state
- **Tooltip** - Hover tooltip with configurable delay
- **Command** - Command palette (⌘K) with fuzzy search
- **FontSizeHUD** - Font size adjustment overlay

#### Theme System
- CSS variable-driven theming with 50+ variables
- Dark mode support via `data-theme` attribute
- Custom color scheme support
- Complete color palette (background, foreground, border, accent, destructive, muted)

#### UI Density Modes
- **Compact** - Minimal spacing for dense UIs
- **Comfortable** - Default balanced spacing
- **Spacious** - Generous spacing for accessibility
- Dynamic spacing variables (--spacing-xs through --spacing-2xl)
- Dynamic font size variables (--font-size-xs through --font-size-2xl)

#### Frosted Glass Effects
- **CSS Mode** - backdrop-filter blur for all platforms
- **Native Mode** - Tauri native vibrancy for macOS/Windows
- Configurable via `data-frosted` attribute

#### Animation Control
- **Off** - Disable all animations
- **Reduced** - Reduced motion (respects prefers-reduced-motion)
- **Normal** - Default animation speed
- **Fast** - Quick animations
- Configurable via `data-animation` attribute

#### Utilities
- `cn()` - Intelligent className merger (clsx + tailwind-merge)
- Full TypeScript type definitions
- ESM module format for tree shaking

#### Build System
- Vite library mode configuration
- TypeScript declaration generation
- CSS extraction and bundling
- Tailwind CSS 4 integration

#### Documentation
- Comprehensive README with usage examples
- STRUCTURE.md with architecture details
- CONTRIBUTING.md with contribution guidelines
- Complete component API documentation

### Technical Details

#### Dependencies
- React 19 peer dependency
- 11 Radix UI primitives for accessibility
- cmdk for command palette
- Lucide React for icons
- class-variance-authority for variant management
- Tailwind CSS 4 for styling

#### Performance
- React.memo optimization for all components
- Zero runtime CSS-in-JS overhead
- Tree-shakeable ESM exports
- Minimal bundle size

#### Accessibility
- WCAG compliant components
- Full keyboard navigation support
- Screen reader friendly
- Proper ARIA attributes
- Focus management

#### Browser Support
- Modern browsers (ES2020+)
- Chrome/Edge 90+
- Firefox 88+
- Safari 14+

### Package Info
- **Name**: oxideterm-ui
- **Version**: 0.1.0
- **License**: PolyForm Noncommercial 1.0.0
- **Repository**: Extracted from OxideTerm
- **Bundle Size**: ~50KB (minified, excluding peer deps)

---

## Release Notes

### 0.1.0 - Initial Release

This is the first public release of OxideTerm UI, extracted from the main OxideTerm project. The library includes 17 production-ready components that have been battle-tested in OxideTerm, a modern SSH terminal application.

**Highlights:**
- Complete component library ready for Tauri applications
- Advanced theme system with CSS variables
- Multiple UI density modes for different use cases
- Frosted glass effects for modern UIs
- Full TypeScript support with type definitions
- Accessibility-first design with Radix UI primitives

**What's Next:**
- Additional components based on user feedback
- Enhanced documentation with interactive examples
- Performance optimizations
- Additional theme presets

---

[Unreleased]: https://github.com/yourusername/oxideterm-ui/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/yourusername/oxideterm-ui/releases/tag/v0.1.0
