# Tantu

**Tantu** is a modern, lightweight CSS framework designed for semantic HTML with minimal class usage. It provides elegant, responsive styling for native elements out of the box while offering precise control through a small set of intentional modifier classes.

Unlike utility-first frameworks that require extensive class declarations or traditional component libraries with heavy JavaScript dependencies, Tantu prioritizes:

- **Semantic-first styling**: Most components look polished using only native HTML elements and attributes—no classes required for basic usage.
- **Minimal class footprint**: When customization is needed, a concise set of modifier classes (typically 1–2 per element) handles variants, states, and sizes without overwhelming markup.
- **Zero-runtime overhead**: Pure CSS with no build-step dependencies beyond optional PostCSS for nesting and modern features.
- **Native platform leverage**: Built on contemporary CSS capabilities including cascade layers, container queries, native nesting, OKLCH colors, logical properties, and automatic light/dark mode support via `prefers-color-scheme`.
- **Accessibility by default**: Focus-visible outlines, reduced-motion respect, proper contrast ratios, and semantic markup compatibility.

Tantu bridges the gap between classless resets (like Pico.css) and full-featured libraries (like Bootstrap or shadcn/ui), delivering production-ready interfaces with significantly less cognitive load and markup noise.

---

# Philosophy

Modern web development has shifted toward utility classes for flexibility, but this often results in verbose HTML that is difficult to read and maintain. At the same time, fully classless approaches can feel restrictive for complex designs.

Tantu takes a hybrid path:

- Default styles target semantic elements (`button`, `input`, `article`, `nav`, etc.) and common patterns (`[role="button"]`, `[type="submit"]`).
- Variants are applied via short, meaningful classes (e.g., `.pulse`, `.rupture`, `.surge`).
- Escape utilities exist for rare cases but are intentionally limited to preserve focus on semantic design.

The result: cleaner HTML, faster prototyping, easier maintenance, and full ownership without framework lock-in.

---

# Features

- Automatic dark mode via `prefers-color-scheme` and `data-theme` support
- Customizable design tokens through CSS variables (colors, radius, spacing, typography)
- Default font: **Nunito** (with system font stack fallback)
- Responsive typography and layout using container queries where appropriate
- Full set of common UI components: buttons, forms, cards, alerts, navigation, modals, and more
- Variants for states and intents:
  - `pulse` (primary)
  - `echo` (secondary)
  - `surge` (success)
  - `flare` (warning)
  - `rupture` (danger)
  - `glow` (info)
  - `void` (ghost)
  - `rim` (outline)
- Size modifiers:
  - `.tiny`
  - `.small`
  - `.large`
  - `.huge`
- Modern browser support (latest Chrome, Firefox, Safari, Edge)

---

# Installation

## CDN (Quick Start)

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/YOUR-USERNAME/TantuCSS@latest/dist/tantu.min.css">
