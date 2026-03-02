# OxideTerm UI - Usage Examples

Complete examples demonstrating how to use OxideTerm UI components in your Tauri application.

## 🚀 Getting Started

### Installation

```bash
npm install oxideterm-ui react@^19 react-dom@^19
```

### Basic Setup

```tsx
// main.tsx
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App';
import 'oxideterm-ui/styles.css';

ReactDOM.createRoot(document.getElementById('root')!).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

## 📝 Component Examples

### Button Examples

```tsx
import { Button } from 'oxideterm-ui';

function ButtonExamples() {
  return (
    <div className="space-y-4">
      {/* Variants */}
      <div className="flex gap-2">
        <Button variant="default">Default</Button>
        <Button variant="destructive">Delete</Button>
        <Button variant="outline">Outline</Button>
        <Button variant="ghost">Ghost</Button>
        <Button variant="link">Link</Button>
      </div>

      {/* Sizes */}
      <div className="flex gap-2 items-center">
        <Button size="sm">Small</Button>
        <Button size="default">Default</Button>
        <Button size="lg">Large</Button>
        <Button size="icon">🔥</Button>
      </div>

      {/* With onClick */}
      <Button onClick={() => alert('Clicked!')}>
        Click Me
      </Button>

      {/* Disabled */}
      <Button disabled>Disabled</Button>

      {/* Loading state (custom) */}
      <Button disabled>
        <span className="animate-spin mr-2">⏳</span>
        Loading...
      </Button>
    </div>
  );
}
```

### Form Example

```tsx
import { Input, Label, Button, Checkbox } from 'oxideterm-ui';
import { useState } from 'react';

function LoginForm() {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [remember, setRemember] = useState(false);

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    console.log({ email, password, remember });
  };

  return (
    <form onSubmit={handleSubmit} className="space-y-4 w-80">
      <div>
        <Label htmlFor="email">Email</Label>
        <Input
          id="email"
          type="email"
          placeholder="you@example.com"
          value={email}
          onChange={(e) => setEmail(e.target.value)}
          required
        />
      </div>

      <div>
        <Label htmlFor="password">Password</Label>
        <Input
          id="password"
          type="password"
          placeholder="••••••••"
          value={password}
          onChange={(e) => setPassword(e.target.value)}
          required
        />
      </div>

      <div className="flex items-center space-x-2">
        <Checkbox
          id="remember"
          checked={remember}
          onCheckedChange={(checked) => setRemember(checked as boolean)}
        />
        <Label htmlFor="remember">Remember me</Label>
      </div>

      <Button type="submit" className="w-full">
        Sign In
      </Button>
    </form>
  );
}
```

### Dialog Example

```tsx
import { Dialog, DialogTrigger, DialogContent, DialogHeader, DialogTitle, DialogDescription, DialogFooter, Button } from 'oxideterm-ui';
import { useState } from 'react';

function DeleteConfirmDialog() {
  const [open, setOpen] = useState(false);

  const handleDelete = () => {
    console.log('Deleting...');
    setOpen(false);
  };

  return (
    <Dialog open={open} onOpenChange={setOpen}>
      <DialogTrigger asChild>
        <Button variant="destructive">Delete Account</Button>
      </DialogTrigger>
      <DialogContent>
        <DialogHeader>
          <DialogTitle>Are you absolutely sure?</DialogTitle>
          <DialogDescription>
            This action cannot be undone. This will permanently delete your
            account and remove your data from our servers.
          </DialogDescription>
        </DialogHeader>
        <DialogFooter>
          <Button variant="outline" onClick={() => setOpen(false)}>
            Cancel
          </Button>
          <Button variant="destructive" onClick={handleDelete}>
            Delete Account
          </Button>
        </DialogFooter>
      </DialogContent>
    </Dialog>
  );
}
```

### Dropdown Menu Example

```tsx
import { DropdownMenu, DropdownMenuTrigger, DropdownMenuContent, DropdownMenuItem, DropdownMenuSeparator, DropdownMenuLabel, Button } from 'oxideterm-ui';

function UserMenu() {
  return (
    <DropdownMenu>
      <DropdownMenuTrigger asChild>
        <Button variant="outline">My Account</Button>
      </DropdownMenuTrigger>
      <DropdownMenuContent align="end">
        <DropdownMenuLabel>My Account</DropdownMenuLabel>
        <DropdownMenuSeparator />
        <DropdownMenuItem onClick={() => console.log('Profile')}>
          Profile
        </DropdownMenuItem>
        <DropdownMenuItem onClick={() => console.log('Settings')}>
          Settings
        </DropdownMenuItem>
        <DropdownMenuItem onClick={() => console.log('Billing')}>
          Billing
        </DropdownMenuItem>
        <DropdownMenuSeparator />
        <DropdownMenuItem onClick={() => console.log('Logout')}>
          Log out
        </DropdownMenuItem>
      </DropdownMenuContent>
    </DropdownMenu>
  );
}
```

### Toast Example

```tsx
import { Toaster, Button } from 'oxideterm-ui';
import { useToast } from 'oxideterm-ui';

function ToastExample() {
  const { toast } = useToast();

  return (
    <>
      <div className="space-x-2">
        <Button
          onClick={() => {
            toast({
              title: "Success!",
              description: "Your changes have been saved.",
            });
          }}
        >
          Show Success
        </Button>

        <Button
          variant="destructive"
          onClick={() => {
            toast({
              title: "Error!",
              description: "Something went wrong.",
              variant: "destructive",
            });
          }}
        >
          Show Error
        </Button>

        <Button
          variant="outline"
          onClick={() => {
            toast({
              title: "Scheduled: Catch up",
              description: "Friday, February 10, 2023 at 5:57 PM",
            });
          }}
        >
          Show Notification
        </Button>
      </div>

      <Toaster />
    </>
  );
}
```

### Tabs Example

```tsx
import { Tabs, TabsList, TabsTrigger, TabsContent } from 'oxideterm-ui';

function SettingsTabs() {
  return (
    <Tabs defaultValue="general" className="w-full">
      <TabsList>
        <TabsTrigger value="general">General</TabsTrigger>
        <TabsTrigger value="security">Security</TabsTrigger>
        <TabsTrigger value="notifications">Notifications</TabsTrigger>
      </TabsList>

      <TabsContent value="general" className="space-y-4">
        <h3 className="text-lg font-medium">General Settings</h3>
        <p>Manage your general account settings.</p>
      </TabsContent>

      <TabsContent value="security" className="space-y-4">
        <h3 className="text-lg font-medium">Security Settings</h3>
        <p>Manage your security preferences.</p>
      </TabsContent>

      <TabsContent value="notifications" className="space-y-4">
        <h3 className="text-lg font-medium">Notification Settings</h3>
        <p>Configure how you receive notifications.</p>
      </TabsContent>
    </Tabs>
  );
}
```

### Select Example

```tsx
import { Select, SelectTrigger, SelectValue, SelectContent, SelectItem, Label } from 'oxideterm-ui';
import { useState } from 'react';

function ThemeSelector() {
  const [theme, setTheme] = useState('system');

  return (
    <div className="space-y-2">
      <Label>Theme</Label>
      <Select value={theme} onValueChange={setTheme}>
        <SelectTrigger className="w-[180px]">
          <SelectValue placeholder="Select theme" />
        </SelectTrigger>
        <SelectContent>
          <SelectItem value="light">Light</SelectItem>
          <SelectItem value="dark">Dark</SelectItem>
          <SelectItem value="system">System</SelectItem>
        </SelectContent>
      </Select>
    </div>
  );
}
```

### Command Palette Example

```tsx
import { Command, CommandInput, CommandList, CommandEmpty, CommandGroup, CommandItem, CommandDialog } from 'oxideterm-ui';
import { useState, useEffect } from 'react';

function CommandPaletteExample() {
  const [open, setOpen] = useState(false);

  useEffect(() => {
    const down = (e: KeyboardEvent) => {
      if (e.key === 'k' && (e.metaKey || e.ctrlKey)) {
        e.preventDefault();
        setOpen((open) => !open);
      }
    };

    document.addEventListener('keydown', down);
    return () => document.removeEventListener('keydown', down);
  }, []);

  return (
    <>
      <p className="text-sm text-muted-foreground">
        Press{' '}
        <kbd className="pointer-events-none inline-flex h-5 select-none items-center gap-1 rounded border bg-muted px-1.5 font-mono text-[10px] font-medium text-muted-foreground opacity-100">
          <span className="text-xs">⌘</span>K
        </kbd>
      </p>

      <CommandDialog open={open} onOpenChange={setOpen}>
        <CommandInput placeholder="Type a command or search..." />
        <CommandList>
          <CommandEmpty>No results found.</CommandEmpty>
          <CommandGroup heading="Suggestions">
            <CommandItem onSelect={() => console.log('Calendar')}>
              📅 Calendar
            </CommandItem>
            <CommandItem onSelect={() => console.log('Search Emoji')}>
              😀 Search Emoji
            </CommandItem>
            <CommandItem onSelect={() => console.log('Calculator')}>
              🔢 Calculator
            </CommandItem>
          </CommandGroup>
          <CommandGroup heading="Settings">
            <CommandItem onSelect={() => console.log('Profile')}>
              👤 Profile
            </CommandItem>
            <CommandItem onSelect={() => console.log('Billing')}>
              💳 Billing
            </CommandItem>
            <CommandItem onSelect={() => console.log('Settings')}>
              ⚙️ Settings
            </CommandItem>
          </CommandGroup>
        </CommandList>
      </CommandDialog>
    </>
  );
}
```

### Tooltip Example

```tsx
import { Tooltip, TooltipTrigger, TooltipContent, TooltipProvider, Button } from 'oxideterm-ui';

function TooltipExample() {
  return (
    <TooltipProvider>
      <Tooltip>
        <TooltipTrigger asChild>
          <Button variant="outline">Hover me</Button>
        </TooltipTrigger>
        <TooltipContent>
          <p>This is a helpful tooltip</p>
        </TooltipContent>
      </Tooltip>
    </TooltipProvider>
  );
}
```

### Progress Example

```tsx
import { Progress } from 'oxideterm-ui';
import { useState, useEffect } from 'react';

function ProgressExample() {
  const [progress, setProgress] = useState(0);

  useEffect(() => {
    const timer = setInterval(() => {
      setProgress((prev) => {
        if (prev >= 100) return 0;
        return prev + 10;
      });
    }, 500);

    return () => clearInterval(timer);
  }, []);

  return (
    <div className="space-y-2">
      <Progress value={progress} />
      <p className="text-sm text-muted-foreground">{progress}% complete</p>
    </div>
  );
}
```

## 🎨 Theme Customization

### Custom Theme

```tsx
// App.tsx
import { useEffect, useState } from 'react';

function App() {
  const [theme, setTheme] = useState<'light' | 'dark'>('light');

  useEffect(() => {
    document.documentElement.setAttribute('data-theme', theme);
  }, [theme]);

  return (
    <div>
      <Button onClick={() => setTheme(theme === 'light' ? 'dark' : 'light')}>
        Toggle Theme
      </Button>
    </div>
  );
}
```

### Custom CSS Variables

```css
/* styles.css */
@import 'oxideterm-ui/styles.css';

:root {
  /* Override default colors */
  --theme-accent: #8b5cf6; /* Purple accent */
  --theme-accent-hover: #7c3aed;
  --radius: 0.75rem; /* Larger border radius */
}

[data-theme="dark"] {
  --theme-bg: #0a0a0a; /* Darker background */
  --theme-accent: #a78bfa; /* Lighter purple for dark mode */
}
```

### UI Density Control

```tsx
import { useState } from 'react';
import { Button, Select, SelectTrigger, SelectValue, SelectContent, SelectItem } from 'oxideterm-ui';

function DensityControl() {
  const [density, setDensity] = useState<'compact' | 'comfortable' | 'spacious'>('comfortable');

  return (
    <div data-density={density} className="space-y-4">
      <Select value={density} onValueChange={(v) => setDensity(v as any)}>
        <SelectTrigger className="w-[180px]">
          <SelectValue />
        </SelectTrigger>
        <SelectContent>
          <SelectItem value="compact">Compact</SelectItem>
          <SelectItem value="comfortable">Comfortable</SelectItem>
          <SelectItem value="spacious">Spacious</SelectItem>
        </SelectContent>
      </Select>

      <div className="space-y-2">
        <Button>Button 1</Button>
        <Button>Button 2</Button>
        <Button>Button 3</Button>
      </div>
    </div>
  );
}
```

## 🪟 Tauri Integration

### Native Vibrancy (macOS/Windows)

```rust
// src-tauri/src/main.rs
use tauri::window::Effect;

fn main() {
    tauri::Builder::default()
        .setup(|app| {
            let window = app.get_window("main").unwrap();

            #[cfg(target_os = "macos")]
            window.set_effects(
                tauri::window::EffectsBuilder::new()
                    .effect(Effect::HudWindow)
                    .build()
            )?;

            #[cfg(target_os = "windows")]
            window.set_effects(
                tauri::window::EffectsBuilder::new()
                    .effect(Effect::Acrylic)
                    .build()
            )?;

            Ok(())
        })
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

```tsx
// App.tsx - Enable native frosted glass
function App() {
  return (
    <div data-frosted="native" className="min-h-screen bg-transparent">
      <h1>Beautiful Native Blur</h1>
    </div>
  );
}
```

## 📱 Complete App Example

```tsx
// App.tsx
import { useState } from 'react';
import {
  Button,
  Dialog,
  DialogContent,
  DialogHeader,
  DialogTitle,
  DialogTrigger,
  Input,
  Label,
  Tabs,
  TabsList,
  TabsTrigger,
  TabsContent,
  Toaster,
} from 'oxideterm-ui';
import 'oxideterm-ui/styles.css';

function App() {
  const [theme, setTheme] = useState<'light' | 'dark'>('light');

  return (
    <div data-theme={theme} className="min-h-screen bg-theme-bg text-theme-fg p-8">
      <div className="max-w-4xl mx-auto space-y-8">
        <header className="flex justify-between items-center">
          <h1 className="text-3xl font-bold">My Tauri App</h1>
          <Button
            variant="outline"
            onClick={() => setTheme(theme === 'light' ? 'dark' : 'light')}
          >
            {theme === 'light' ? '🌙' : '☀️'}
          </Button>
        </header>

        <Tabs defaultValue="home">
          <TabsList>
            <TabsTrigger value="home">Home</TabsTrigger>
            <TabsTrigger value="settings">Settings</TabsTrigger>
            <TabsTrigger value="about">About</TabsTrigger>
          </TabsList>

          <TabsContent value="home" className="space-y-4">
            <h2 className="text-2xl font-semibold">Welcome!</h2>
            <p>This is a demo app using OxideTerm UI components.</p>

            <Dialog>
              <DialogTrigger asChild>
                <Button>Open Dialog</Button>
              </DialogTrigger>
              <DialogContent>
                <DialogHeader>
                  <DialogTitle>Example Dialog</DialogTitle>
                </DialogHeader>
                <div className="space-y-4">
                  <div>
                    <Label htmlFor="name">Name</Label>
                    <Input id="name" placeholder="Enter your name" />
                  </div>
                  <Button>Submit</Button>
                </div>
              </DialogContent>
            </Dialog>
          </TabsContent>

          <TabsContent value="settings">
            <h2 className="text-2xl font-semibold">Settings</h2>
            <p>Configure your preferences here.</p>
          </TabsContent>

          <TabsContent value="about">
            <h2 className="text-2xl font-semibold">About</h2>
            <p>Built with OxideTerm UI and Tauri.</p>
          </TabsContent>
        </Tabs>
      </div>

      <Toaster />
    </div>
  );
}

export default App;
```

## 🔗 More Resources

- [README.md](./README.md) - Full documentation
- [STRUCTURE.md](./STRUCTURE.md) - Architecture details
- [OxideTerm](https://github.com/AnalyseDeCircuit/oxideterm) - Parent project
- [Radix UI](https://www.radix-ui.com/) - Component primitives
- [Tailwind CSS](https://tailwindcss.com/) - Styling framework
