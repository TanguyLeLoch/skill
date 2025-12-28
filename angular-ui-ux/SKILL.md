---
name: angular-ui-ux
description: Angular UI/UX guidelines with PrimeNG and Tailwind CSS
---

## Stack (Mandatory)

- **PrimeNG**: Always use PrimeNG components first
- **Tailwind CSS**: Use Tailwind exclusively for styling
- **Split files**: Always use separate `.html` and `.ts` files (no inline templates)

## Component Patterns

### Signals for State
```typescript
// Prefer signals over traditional properties
readonly items = signal<Item[]>([]);
readonly loading = signal(false);
readonly selectedItem = computed(() => this.items().find(i => i.selected));
```

### Standalone Components Only
```typescript
@Component({
  selector: 'app-example',
  standalone: true,
  imports: [CommonModule, ButtonModule, TableModule],
  templateUrl: './example.component.html'
})
```

### New Control Flow
```html
<!-- Use new syntax -->
@if (loading()) {
  <p-progressSpinner />
} @else {
  @for (item of items(); track item.id) {
    <app-item [data]="item" />
  } @empty {
    <p>No items found</p>
  }
}

@switch (status()) {
  @case ('pending') { <p-tag severity="warning">Pending</p-tag> }
  @case ('active') { <p-tag severity="success">Active</p-tag> }
  @default { <p-tag>Unknown</p-tag> }
}
```

## File Organization

- Split HTML and TypeScript into separate files (no inline templates)
- One component per file
- Co-locate related files: `component.ts`, `component.html`, `component.spec.ts`

## Styling Guidelines

| Do | Don't |
|----|-------|
| `class="flex gap-4 p-2"` | Custom CSS files |
| `class="text-primary-500"` | Inline styles |
| `class="md:flex-row flex-col"` | Media query CSS |
| PrimeNG theme variables | Hardcoded colors |

## PrimeNG Best Practices

1. **Use PrimeNG components** before building custom ones
2. **Check PrimeNG docs** for component features before adding custom logic
3. **Use p-table** for all data grids with built-in sorting/filtering
4. **Use p-dialog** for modals, not custom implementations
5. **Use p-toast** for notifications via MessageService

## Accessibility Checklist

- [ ] All interactive elements are keyboard accessible
- [ ] Images have alt text
- [ ] Form fields have labels
- [ ] Color is not the only indicator
- [ ] Focus states are visible

## Mobile-First Responsive

```html
<!-- Start mobile, add breakpoints for larger -->
<div class="flex flex-col md:flex-row lg:gap-8 gap-4">
  <div class="w-full md:w-1/2 lg:w-1/3">...</div>
</div>
```
