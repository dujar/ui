# Native UI Framework — LLM Orientation Guide

This guide helps Large Language Models (LLMs) understand the repository’s native UI framework so they can reason about, extend, or generate code that fits seamlessly within the project.

---

## 1. Overview & Philosophy

- The library (`@dom-native/ui`) is a minimalist set of **web components** built entirely on native browser APIs.
- **No virtual DOM**, **no polyfills**, and **no external frameworks**—everything derives from custom elements that extend `HTMLElement`.
- Styles leverage **modern CSS** features (CSS variables, grid) and follow Google Material design cues while remaining easy to customize.
- Target consumers load components on-demand by importing from `@dom-native/ui` and embedding custom elements directly in HTML.

---

## 2. Repository Structure

```
ui/
├── src/                # TypeScript sources for components
├── pcss/               # PostCSS files for shared styles & variables
├── demo/               # Sample usage, specs, and demo pages
├── scripts/            # Build scripts (TypeScript helper utilities)
├── rollup.config.js    # Bundling configuration
├── tsconfig.json       # TypeScript config for source
├── README.md
└── CHANGELOG.md
```

> **Tip:** When generating or reading component code, always cross-reference `src/` (logic), `pcss/` (styles), and `demo/` (usage examples) to maintain consistency.

---

## 3. Key Components & Base Classes

### Base Classes

- **`BaseFieldElement`** (`src/d-base-field.ts`)
  - Foundation for form-like components.
  - Provides `value`, `name`, `placeholder`, `readonly`, `disabled`, and change notification support.
  - Integrates with the `dom-native` data exchange (dx) push/pull system.
- **`BaseInputElement`** (`src/d-base-input.ts`)
  - Extends `BaseFieldElement` for single-line or multi-line text inputs.
  - Creates a shadow DOM with slots (`icon-lead`, `icon-trail`, `label`, etc.).
  - Manages focus behavior, placeholder state, and optional icons/labels.
- **`BaseToggleElement`** (`src/d-toggle.ts`)
  - Extends `BaseFieldElement` for toggle controls (checkboxes, radios).
  - Maintains `checked` state and derived `value` logic.
  - Expects subclasses to override `handleClick()` and `renderVisualEl()` for visuals and interaction.

### Concrete Elements

- **`d-input`** (`src/d-input.ts`)
  - Text input field supporting password mode, icons, labels, and placeholders.
- **`d-textarea`** (`src/d-textarea.ts`)
  - Multi-line text entry with the same base behaviors as `d-input` but using `<textarea>`.
- **`d-check`** (`src/d-check.ts`)
  - Checkbox toggle with SVG icons representing checked/unchecked states.
- **`d-radio`** (`src/d-radio.ts`)
  - Radio button enforcing mutual exclusivity via shared `name` attributes.
- **`d-options`** (`src/d-options.ts`)
  - Multi-option container (experimental).
- **`d-select`** (`src/d-select.ts`)
  - Select box with popup dropdown behavior (under active refactor—use cautiously).

---

## 4. Styling & Themes

- PostCSS files in `pcss/` define shared variables, base styles, and component-specific rules.
- `all.pcss` aggregates style modules and should be included by consumers.
- CSS variables (`--d-field-*`) expose theming knobs for colors, typography, spacing, and states.
- Components apply state classes like `.d-field`, `.d-focus`, `.no-value` to drive styling variations.

### Styling Example

```css
/* pcss/d-input.pcss */
.d-field {
  --d-field-border-color: var(--color-border, #d0d5dd);
  border: 1px solid var(--d-field-border-color);
  border-radius: 6px;
  padding: 0.5rem 0.75rem;
}

.d-field.d-focus {
  --d-field-border-color: var(--color-primary, #2f6fed);
}
```

This snippet shows how the `d-field` class establishes base appearance while the `.d-focus` modifier adapts styling when the component gains focus.

---

## 5. Event & Data Model

- Components use `dom-native` utilities (`on`, `trigger`, `pusher`, `puller`) for event handling and data flow.
- Form components fire a `CHANGE` event with detail `{ name, value }` after updates, enabling integration with external state managers.
- `BaseToggleElement` supports `dx` options like `pull_skip_unchecked` to omit unchecked values during synchronization.
- `d-select` emits `D-DATA` to fetch options asynchronously and uses a temporary `d-select-popup` element for dropdowns.

### Event Handling Example

```ts
import { on } from 'dom-native';

const inputEl = document.querySelector('d-input[name="email"]');

on(inputEl!, 'CHANGE', ({ detail }) => {
  console.log('New email:', detail.value);
});
```

The handler listens for the component’s custom `CHANGE` event to react whenever the `value` property changes.

---

## 6. Attributes vs. Properties

- Most component states are **attribute-reflective**—changing an attribute updates the internal state and vice versa.
- The `value` can be set via attribute or property; the component synchronizes internal state and dispatches `CHANGE` when necessary.
- Setting `name` adds a `.dx` class for data binding integration.

### Attribute/Property Example

```html
<d-input id="username" name="username" placeholder="john.doe"></d-input>
<script type="module">
  const username = document.getElementById('username');
  username.value = 'ada.lovelace'; // property updates attribute & UI
  username.setAttribute('disabled', ''); // attribute toggles property state
</script>
```

---

## 7. Icons & Assets

- SVG icons live as symbols and are injected through `svgSymbolEl` helpers.
- `loadDefaultIcons()` (from `src/svg-icons-loader.ts`) registers built-in icons; demos call this during initialization.

### Icon Usage Example

```ts
import { loadDefaultIcons } from '@dom-native/ui';

loadDefaultIcons();
```

```html
<d-input icon-lead="user" placeholder="Username"></d-input>
```

With `loadDefaultIcons()` executed, the `icon-lead` attribute references a registered icon by name.

---

## 8. Demo & Testing Assets

- `demo/` contains examples and spec files (`spec-d-*.ts`) illustrating component usage.
- Each spec defines `CodeDoc` scenarios showing permutations and expected behaviors.
- Use demo specs to guide documentation and to understand intended usage patterns before generating new components.

### Demo Reference Example

```ts
// demo/spec-d-input.ts
const specs: CodeDoc[] = [
  {
    title: 'Basic input',
    code: `<d-input label="User" placeholder="Jane Doe"></d-input>`
  },
  {
    title: 'Password input',
    code: `<d-input type="password" label="Password"></d-input>`
  }
];
```

---

## 9. Build & Tooling Workflow

- **TypeScript** builds follow `tsconfig.json` settings.
- **Rollup** bundles the library via `rollup.config.js`.
- PostCSS transforms CSS. The `pcss.config.js` file lists the plug-ins and entry points.
- Scripts in `scripts/` support command-line utilities (e.g., icon generation, build helpers).

### Development Commands

```bash
npm install           # install dependencies
npm run build         # compile TypeScript & bundle with Rollup
npm run build:styles  # (if defined) process PostCSS files
npm run dev           # start local demo/dev environment
```

> Always run the relevant build or lint command after generating code to catch type or style regressions early.

---

## 10. Extending the Framework

1. **Choose a Base Class**
   - Extend `BaseInputElement` for input-like components.
   - Extend `BaseToggleElement` for boolean toggles.
   - Otherwise, derive from `BaseFieldElement`.
2. **Define Shadow DOM & Slots**
   - Follow patterns using `SHADOW_CONTENT` template literals.
   - Provide slots (`label`, `icon-lead`, etc.) as needed.
3. **Reflect Attributes**
   - Implement `observedAttributes` and `attributeChangedCallback` to sync attributes and properties.
4. **Handle Value & Events**
   - Ensure setters update UI state and call `triggerChange()`.
5. **Styling**
   - Add component-specific PostCSS and import into `pcss/all.pcss`.
6. **Registration**
   - Decorate classes with `@customElement('tag-name')` and re-export in `src/index.ts`.

### New Component Example (Skeleton)

```ts
// src/d-counter.ts
import { customElement } from 'dom-native';
import { BaseFieldElement } from './d-base-field.js';

@customElement('d-counter')
export class DCounterElement extends BaseFieldElement<number> {
  #value = 0;

  get value() { return this.#value; }
  set value(v: number) {
    if (this.#value !== v) {
      this.#value = v;
      this.triggerChange();
      this.updateDisplay();
    }
  }

  connectedCallback() {
    this.render();
    this.updateDisplay();
  }

  private render() {
    this.innerHTML = `
      <button part="dec">-</button>
      <span part="value"></span>
      <button part="inc">+</button>
    `;
    this.attachEvents();
  }

  private attachEvents() {
    this.querySelector('[part="inc"]').addEventListener('click', () => this.value++);
    this.querySelector('[part="dec"]').addEventListener('click', () => this.value--);
  }

  private updateDisplay() {
    this.querySelector('[part="value"]').textContent = String(this.#value);
  }
}
```

This skeleton demonstrates how to extend `BaseFieldElement`, manage a value, and trigger change events.

---

## 11. Usage Snapshot

Typical consumer workflow:

```ts
import '@dom-native/ui/d-input.js';
import '@dom-native/ui/d-check.js';
import { loadDefaultIcons } from '@dom-native/ui';

loadDefaultIcons();
```

```html
<d-input name="username" label="User name" placeholder="john.doe"></d-input>
<d-check name="tos" label="Accept Terms"></d-check>
```

---

## 12. Additional Notes

- Current version: **`v0.3.0-alpha`** (APIs may evolve).
- Some components (`d-select`, `d-options`) are experimental—validate readiness before production use.
- Refer to demo specs and existing component implementations when designing new features.

---

## 13. Quick Reference Checklist for LLMs

1. Inspect existing base classes before adding new component logic.
2. Keep attribute/property reflection consistent.
3. Emit `CHANGE` events whenever `value` mutations occur.
4. Update PostCSS and aggregate imports when adding styles.
5. Register new elements and ensure they are exported in `src/index.ts`.
6. Provide demo/spec coverage in `demo/` for new features.

Following this checklist helps generated code align with the project’s standards and ensures maintainable contributions.
