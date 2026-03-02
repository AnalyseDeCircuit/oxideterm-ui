# OxideTerm UI - Project Structure

Complete documentation of the OxideTerm UI component library structure, architecture, and implementation details.

## 📁 Directory Structure

```
oxideterm-ui/
├── src/
│   ├── components/
│   │   └── ui/
│   │       ├── button.tsx           # Button with 5 variants, 4 sizes
│   │       ├── checkbox.tsx         # Accessible checkbox with Radix
│   │       ├── command.tsx          # Command palette (cmdk integration)
│   │       ├── context-menu.tsx     # Right-click context menu
│   │       ├── dialog.tsx           # Modal dialog with backdrop
│   │       ├── dropdown-menu.tsx    # Dropdown with nested submenus
│   │       ├── input.tsx            # Text input with focus states
│   │       ├── label.tsx            # Form label with peer styling
│   │       ├── progress.tsx         # Progress bar with indeterminate
│   │       ├── radio-group.tsx      # Radio group with keyboard nav
│   │       ├── select.tsx           # Select with search and scroll
│   │       ├── separator.tsx        # Horizontal/vertical divider
│   │       ├── tabs.tsx             # Tab navigation with roving focus
│   │       ├── toast.tsx            # Toast notification primitives
│   │       ├── toaster.tsx          # Toast container with positioning
│   │       ├── tooltip.tsx          # Hover tooltip with delay
│   │       └── FontSizeHUD.tsx      # Font size overlay (OxideTerm)
│   ├── lib/
│   │   └── utils.ts                 # cn() - clsx + tailwind-merge
│   ├── styles.css                   # 1,076 lines: theme system + fonts
│   └── index.ts                     # Main entry point with exports
├── dist/                            # Build output (generated)
│   ├── index.js                     # ESM bundle
│   ├── index.d.ts                   # TypeScript declarations
│   └── styles.css                   # Compiled CSS
├── package.json                     # Package configuration
├── tsconfig.json                    # TypeScript config (dev)
├── tsconfig.build.json              # TypeScript config (build)
├── vite.config.ts                   # Vite library build config
├── tailwind.config.js               # Tailwind CSS 4 config
├── README.md                        # User documentation
├── STRUCTURE.md                     # This file
├── LICENSE.md                       # PolyForm Noncommercial 1.0.0
└── .gitignore                       # Git ignore rules
```

## 📊 Component Statistics

### Component Count
- **17 UI Components** (1,350 lines of TypeScript/React)
- **1 Utility Function** (cn - className merger)
- **1 CSS File** (1,076 lines with complete theme system)

### Component Breakdown by Category

#### Form Components (6)
| Component | Lines | Radix Primitive | Description |
|-----------|-------|-----------------|-------------|
| Button | 45 | - | 5 variants, 4 sizes, CVA-based |
| Input | 25 | - | Text input with focus ring |
| Checkbox | 30 | @radix-ui/react-checkbox | Accessible checkbox |
| RadioGroup | 35 | @radix-ui/react-radio-group | Radio button group |
| Select | 180 | @radix-ui/react-select | Dropdown with search |
| Label | 20 | @radix-ui/react-label | Form label |

#### Layout Components (5)
| Component | Lines | Radix Primitive | Description |
|-----------|-------|-----------------|-------------|
| Tabs | 85 | @radix-ui/react-tabs | Tab navigation |
| Separator | 25 | @radix-ui/react-separator | Visual divider |
| Dialog | 120 | @radix-ui/react-dialog | Modal dialog |
| DropdownMenu | 200 | @radix-ui/react-dropdown-menu | Dropdown menu |
| ContextMenu | 200 | @radix-ui/react-context-menu | Right-click menu |

#### Feedback Components (4)
| Component | Lines | Radix Primitive | Description |
|-----------|-------|-----------------|-------------|
| Toast | 150 | @radix-ui/react-toast | Toast notification |
| Toaster | 40 | - | Toast container |
| Progress | 30 | @radix-ui/react-progress | Progress bar |
| Tooltip | 60 | @radix-ui/react-tooltip | Hover tooltip |

#### Special Components (2)
| Component | Lines | Dependencies | Description |
|-----------|-------|--------------|-------------|
| Command | 180 | cmdk | Command palette (⌘K) |
| FontSizeHUD | 80 | - | Font size overlay |

## 🎨 Theme System Architecture

### CSS Variable Structure

The theme system uses 50+ CSS variables organized into categories:

#### Color Variables (30+)
```css
--theme-bg                    /* Primary background */
--theme-bg-secondary          /* Secondary background */
--theme-bg-tertiary           /* Tertiary background */
--theme-fg                    /* Primary foreground */
--theme-fg-secondary          /* Secondary foreground */
--theme-fg-tertiary           /* Tertiary foreground */
--theme-border                /* Border color */
--theme-border-secondary      /* Secondary border */
--theme-accent                /* Accent color */
--theme-accent-hover          /* Accent hover state */
--theme-accent-fg             /* Accent foreground */
--theme-destructive           /* Destructive action */
--theme-destructive-hover     /* Destructive hover */
--theme-destructive-fg        /* Destructive foreground */
--theme-muted                 /* Muted background */
--theme-muted-fg              /* Muted foreground */
```

#### Spacing Variables (UI Density)
```css
/* Compact mode */
--spacing-xs: 0.25rem;
--spacing-sm: 0.375rem;
--spacing-md: 0.5rem;
--spacing-lg: 0.75rem;
--spacing-xl: 1rem;
--spacing-2xl: 1.5rem;

/* Comfortable mode (default) */
--spacing-xs: 0.375rem;
--spacing-sm: 0.5rem;
--spacing-md: 0.75rem;
--spacing-lg: 1rem;
--spacing-xl: 1.5rem;
--spacing-2xl: 2rem;

/* Spacious mode */
--spacing-xs: 0.5rem;
--spacing-sm: 0.75rem;
--spacing-md: 1rem;
--spacing-lg: 1.5rem;
--spacing-xl: 2rem;
--spacing-2xl: 3rem;
```

#### Font Size Variables (UI Density)
```css
/* Compact */
--font-size-xs: 0.6875rem;
--font-size-sm: 0.8125rem;
--font-size-base: 0.875rem;
--font-size-lg: 1rem;
--font-size-xl: 1.125rem;
--font-size-2xl: 1.25rem;

/* Comfortable (default) */
--font-size-xs: 0.75rem;
--font-size-sm: 0.875rem;
--font-size-base: 1rem;
--font-size-lg: 1.125rem;
--font-size-xl: 1.25rem;
--font-size-2xl: 1.5rem;

/* Spacious */
--font-size-xs: 0.875rem;
--font-size-sm: 1rem;
--font-size-base: 1.125rem;
--font-size-lg: 1.25rem;
--font-size-xl: 1.5rem;
--font-size-2xl: 1.875rem;
```

#### Other Variables
```css
--radius: 0.5rem;              /* Border radius */
--shadow-sm: ...;              /* Small shadow */
--shadow-md: ...;              /* Medium shadow */
--shadow-lg: ...;              /* Large shadow */
```

### Data Attributes

The theme system uses data attributes for runtime control:

#### `data-density`
Controls spacing and font sizes across all components.

```tsx
<div data-density="compact">     {/* Minimal spacing */}
<div data-density="comfortable"> {/* Default spacing */}
<div data-density="spacious">    {/* Generous spacing */}
```

#### `data-frosted`
Enables frosted glass effects.

```tsx
<div data-frosted="css">         {/* CSS backdrop-filter */}
<div data-frosted="native">      {/* Tauri native vibrancy */}
```

#### `data-animation`
Controls animation speed.

```tsx
<div data-animation="off">       {/* No animations */}
<div data-animation="reduced">   {/* Reduced motion */}
<div data-animation="normal">    {/* Default speed */}
<div data-animation="fast">      {/* Fast animations */}
```

#### `data-theme`
Theme mode selector.

```tsx
<html data-theme="light">        {/* Light mode */}
<html data-theme="dark">         {/* Dark mode */}
```

## 🔧 Build Configuration

### TypeScript Configuration

#### tsconfig.json (Development)
```json
{
  "compilerOptions": {
    "target": "ES2020",
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "moduleResolution": "bundler",
    "jsx": "react-jsx",
    "strict": true,
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

#### tsconfig.build.json (Production)
```json
{
  "extends": "./tsconfig.json",
  "compilerOptions": {
    "declaration": true,
    "declarationDir": "./dist",
    "emitDeclarationOnly": true,
    "noEmit": false
  }
}
```

### Vite Configuration

Library mode with CSS extraction:

```typescript
export default defineConfig({
  build: {
    lib: {
      entry: resolve(__dirname, 'src/index.ts'),
      name: 'OxideTermUI',
      fileName: 'index',
      formats: ['es'],
    },
    rollupOptions: {
      external: [
        'react',
        'react-dom',
        'react/jsx-runtime',
        '@radix-ui/*',
        'class-variance-authority',
        'clsx',
        'cmdk',
        'lucide-react',
        'tailwind-merge',
      ],
      output: {
        assetFileNames: (assetInfo) => {
          if (assetInfo.name === 'style.css') return 'styles.css';
          return assetInfo.name || '';
        },
      },
    },
    cssCodeSplit: false,
  },
});
```

### Build Process

```bash
pnpm build
```

1. **Vite Build** - Bundles JavaScript and CSS
   - Input: `src/index.ts`
   - Output: `dist/index.js`, `dist/styles.css`
   - Externals: React, Radix UI, utilities

2. **TypeScript Compilation** - Generates type declarations
   - Input: `src/**/*.ts(x)`
   - Output: `dist/index.d.ts` + component types
   - Config: `tsconfig.build.json`

## 📦 Package Configuration

### Exports

```json
{
  "main": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "exports": {
    ".": {
      "import": "./dist/index.js",
      "types": "./dist/index.d.ts"
    },
    "./styles.css": "./dist/styles.css"
  }
}
```

### Dependencies

#### Peer Dependencies (Required)
```json
{
  "react": "^19.0.0",
  "react-dom": "^19.0.0"
}
```

#### Core Dependencies (11 Radix packages)
```json
{
  "@radix-ui/react-checkbox": "^1.1.2",
  "@radix-ui/react-context-menu": "^2.2.2",
  "@radix-ui/react-dialog": "^1.1.2",
  "@radix-ui/react-dropdown-menu": "^2.1.2",
  "@radix-ui/react-label": "^2.1.0",
  "@radix-ui/react-progress": "^1.1.0",
  "@radix-ui/react-radio-group": "^1.2.1",
  "@radix-ui/react-select": "^2.1.2",
  "@radix-ui/react-separator": "^1.1.0",
  "@radix-ui/react-tabs": "^1.1.1",
  "@radix-ui/react-toast": "^1.2.2",
  "@radix-ui/react-tooltip": "^1.1.4"
}
```

#### Utility Dependencies
```json
{
  "class-variance-authority": "^0.7.1",
  "clsx": "^2.1.1",
  "cmdk": "^1.0.4",
  "lucide-react": "^0.468.0",
  "tailwind-merge": "^2.6.0"
}
```

#### Dev Dependencies
```json
{
  "@types/react": "^19.0.6",
  "@types/react-dom": "^19.0.2",
  "typescript": "^5.7.3",
  "vite": "^6.0.11",
  "tailwindcss": "^4.0.0"
}
```

## 🏗️ Architecture Patterns

### Component Composition

All components follow Radix UI's composition pattern:

```tsx
// Compound component pattern
<Dialog>
  <DialogTrigger />
  <DialogContent>
    <DialogHeader>
      <DialogTitle />
      <DialogDescription />
    </DialogHeader>
    <DialogFooter />
  </DialogContent>
</Dialog>
```

### Variant Management

Using `class-variance-authority` for type-safe variants:

```tsx
const buttonVariants = cva(
  "base-classes",
  {
    variants: {
      variant: {
        default: "...",
        destructive: "...",
        outline: "...",
        ghost: "...",
        link: "...",
      },
      size: {
        default: "...",
        sm: "...",
        lg: "...",
        icon: "...",
      },
    },
    defaultVariants: {
      variant: "default",
      size: "default",
    },
  }
);
```

### ClassName Merging

Using `cn()` utility for intelligent class merging:

```tsx
import { cn } from '@/lib/utils';

<div className={cn(
  "base-classes",
  variant === "primary" && "primary-classes",
  className
)} />
```

### Forward Refs

All components support ref forwarding:

```tsx
const Button = React.forwardRef<HTMLButtonElement, ButtonProps>(
  ({ className, variant, size, ...props }, ref) => {
    return (
      <button
        ref={ref}
        className={cn(buttonVariants({ variant, size, className }))}
        {...props}
      />
    );
  }
);
Button.displayName = "Button";
```

## ♿ Accessibility Features

All components implement:

- **ARIA attributes** - Proper roles, labels, and states
- **Keyboard navigation** - Tab, Arrow keys, Enter, Escape
- **Focus management** - Focus traps, roving focus, focus visible
- **Screen reader support** - Announcements, live regions
- **Semantic HTML** - Proper element usage

### Example: Dialog Accessibility

```tsx
<Dialog>
  {/* Focus trap when open */}
  {/* Escape key to close */}
  {/* Backdrop click to close */}
  <DialogContent
    role="dialog"
    aria-modal="true"
    aria-labelledby="dialog-title"
    aria-describedby="dialog-description"
  >
    <DialogTitle id="dialog-title">
      {/* Announced by screen readers */}
    </DialogTitle>
    <DialogDescription id="dialog-description">
      {/* Provides context */}
    </DialogDescription>
  </DialogContent>
</Dialog>
```

## 🚀 Performance Optimizations

### React.memo
Components are memoized to prevent unnecessary re-renders.

### CSS Variables
All theming uses CSS variables (no runtime CSS-in-JS overhead).

### Tree Shaking
ESM exports enable tree shaking of unused components.

### Code Splitting
Components can be lazy loaded:

```tsx
const Dialog = lazy(() => import('oxideterm-ui').then(m => ({ default: m.Dialog })));
```

## 📄 License

**PolyForm Noncommercial 1.0.0**

- ✅ Personal use
- ✅ Educational use
- ✅ Non-commercial projects
- ✅ Open source projects (non-commercial)
- ❌ Commercial use (requires separate license)

## 🔗 Related Projects

- **OxideTerm** - Parent project (SSH terminal)
- **Radix UI** - Component primitives
- **Tailwind CSS** - Styling framework
- **cmdk** - Command palette
- **Lucide** - Icon library

## 📝 Version History

### 0.1.0 (2026-03-03)
- Initial release extracted from OxideTerm
- 17 production-ready components
- Complete theme system
- Full TypeScript support
- Tailwind CSS 4 integration
