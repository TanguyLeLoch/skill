# PrimeNG + Tailwind CSS Setup Skill

Setup PrimeNG 20 with PrimeIcons and Tailwind CSS 4 for Angular 20 projects.

## Versions

| Package | Version |
|---------|---------|
| PrimeNG | 20.2.0 |
| @primeuix/themes | ^1.2.1 |
| Tailwind CSS | ^4.1.12 |
| @tailwindcss/postcss | ^4.1.12 |
| tailwindcss-primeui | ^0.6.1 |
| primeicons | ^7.0.0 |
| postcss | ^8.5.6 |

## Setup Steps

### 1. Install Dependencies

```bash
pnpm add primeng@20.2.0 @primeuix/themes@^1.2.1 primeicons@^7.0.0 tailwindcss@^4.1.12 @tailwindcss/postcss@^4.1.12 tailwindcss-primeui@^0.6.1 postcss@^8.5.6
```

### 2. Create PostCSS Configuration

Create `.postcssrc.json` in the project root:

```json
{
  "plugins": {
    "@tailwindcss/postcss": {}
  }
}
```

### 3. Update Global Styles

Update `src/styles.scss`:

```scss
@use "tailwindcss";
@plugin "tailwindcss-primeui";

// PrimeNG color utilities
.p-primary {
  color: var(--p-primary-color) !important;
}

.p-surface-500 {
  color: var(--p-surface-500) !important;
}

.p-surface-400 {
  color: var(--p-surface-400) !important;
}

// Base styles
* {
  box-sizing: border-box;
}

html, body {
  height: 100%;
  margin: 0;
  font-family: Roboto, "Helvetica Neue", sans-serif;
}
```

### 4. Update angular.json

Add to `projects.<project-name>.architect.build.options`:

```json
{
  "inlineStyleLanguage": "scss",
  "styles": [
    "node_modules/primeicons/primeicons.css",
    "src/styles.scss"
  ]
}
```

### 5. Configure PrimeNG in main.ts

Update `src/main.ts`:

```typescript
import { bootstrapApplication } from '@angular/platform-browser';
import { provideAnimations } from '@angular/platform-browser/animations';
import { providePrimeNG } from 'primeng/config';
import Aura from '@primeuix/themes/aura';
import { definePreset } from '@primeuix/themes';
import { ConfirmationService, MessageService } from 'primeng/api';
import { AppComponent } from './app/app.component';

// Custom theme preset (optional - customize primary color)
const MyPreset = definePreset(Aura, {
  semantic: {
    primary: {
      50: '{pink.50}',
      100: '{pink.100}',
      200: '{pink.200}',
      300: '{pink.300}',
      400: '{pink.400}',
      500: '{pink.500}',
      600: '{pink.600}',
      700: '{pink.700}',
      800: '{pink.800}',
      900: '{pink.900}',
      950: '{pink.950}'
    },
  }
});

bootstrapApplication(AppComponent, {
  providers: [
    provideAnimations(),
    providePrimeNG({
      theme: {
        preset: MyPreset,  // Or just use: Aura
        options: {
          darkModeSelector: false,
          cssLayer: false
        }
      }
    }),
    MessageService,
    ConfirmationService,
  ]
});
```

## Available Theme Presets

Import from `@primeuix/themes`:

- `Aura` - Modern, clean design (recommended)
- `Lara` - Bootstrap-inspired
- `Nora` - Compact, minimal
- `Material` - Material Design

```typescript
import Aura from '@primeuix/themes/aura';
import Lara from '@primeuix/themes/lara';
import Nora from '@primeuix/themes/nora';
import Material from '@primeuix/themes/material';
```

## Custom Primary Colors

Replace `pink` with any PrimeNG color palette:

- `blue`, `green`, `yellow`, `cyan`, `pink`, `indigo`, `teal`, `orange`
- `violet`, `purple`, `red`, `amber`, `lime`, `emerald`, `sky`, `rose`

## Dark Mode Configuration

### Disable Dark Mode
```typescript
options: {
  darkModeSelector: false
}
```

### Enable with System Preference
```typescript
options: {
  darkModeSelector: 'system'
}
```

### Enable with CSS Class
```typescript
options: {
  darkModeSelector: '.dark-mode'
}
```

## Using PrimeIcons

Icons are available after adding `primeicons.css` to angular.json:

```html
<i class="pi pi-check"></i>
<i class="pi pi-times"></i>
<i class="pi pi-user"></i>
```

With sizing:
```html
<i class="pi pi-check" style="font-size: 2rem"></i>
```

## Component Usage Example

```typescript
import { Component } from '@angular/core';
import { ButtonModule } from 'primeng/button';
import { InputTextModule } from 'primeng/inputtext';

@Component({
  selector: 'app-example',
  standalone: true,
  imports: [ButtonModule, InputTextModule],
  template: `
    <div class="flex gap-4 p-4">
      <input pInputText placeholder="Enter text" />
      <p-button label="Submit" icon="pi pi-check" />
    </div>
  `
})
export class ExampleComponent {}
```

## Tailwind + PrimeNG Integration

The `tailwindcss-primeui` plugin provides:

- PrimeNG color variables as Tailwind utilities
- Consistent spacing and sizing
- Compatible breakpoints

```html
<!-- Use Tailwind utilities alongside PrimeNG -->
<p-button class="mt-4 shadow-lg" label="Styled Button" />
<div class="bg-primary-100 p-4 rounded-lg">
  <p-card>Content</p-card>
</div>
```
