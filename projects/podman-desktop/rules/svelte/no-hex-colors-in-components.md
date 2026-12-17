---
title: Color components with --pd-* variables, not color literals or Tailwind palette colors
severity: warning
applies_to: ["packages/renderer/src/**/*.svelte", "packages/ui/src/**/*.svelte"]
sources:
  - https://github.com/podman-desktop/podman-desktop/pull/17152
  - https://github.com/podman-desktop/podman-desktop/blob/e405190651e2eb938cb7954f380e643bcb75ec6c/tailwind.config.cjs#L48-L49
---
## Check
Does an added or modified line use a color literal (hex, `rgb()`, `hsl()`, `oklch()`, a named color such as `red`) or a Tailwind palette color (`text-red-500`, `bg-[#333]`) instead of a `--pd-*` variable?

## Violation
- A class with a palette or literal color: `text-red-500`, `bg-purple-600`, `border-charcoal-700`, `bg-zinc-700`, `bg-white`, `text-black`, `bg-[#333]`, `text-[rgb(255,0,0)]`, `border-[red]`.
- A literal in a `style` attribute, a `style:` directive or a `<style>` block: `color: #fff`, `style:background-color="red"`.
- A literal in the script that ends up as a color: `const color = '#e5484d'`, `{ bgColor: 'rgb(220 38 38)' }`.

These don't follow the theme (light, dark, high contrast). Use a `--pd-*` variable (`text-(--pd-state-error)`), and register a new one in `color-registry.ts` when none fits.

## Not a violation
- `--pd-*` variables in any form: `text-(--pd-content-text)`, `bg-[var(--pd-content-card-bg)]`, `var(--pd-status-running)`, `bg-(--pd-label-bg)/50`, `getColor('--pd-terminal-background')`.
- `currentColor`, `transparent`, `inherit`, `none` and their classes (`text-current`, `fill-current`, `bg-transparent`, `border-transparent`), and a fully transparent literal (`#00000000`, as Monaco's `focusBorder`).
- Inline SVG artwork: logos, illustrations and multi-color icons (`fill`, `stroke`, `stop-color` or `style` inside `<svg>`, like `Logo.svelte` or `StarIcon.svelte`), and `white` or `black` fills inside `<mask>` or `<clipPath>`.
- Things that only look like colors: `{#if}` and `{#each}` blocks, `href="#…"`, `url(#gradient)`, HTML entities (`&#039;`), ids, words in text ("Red Hat"), a component's variant prop (`color="primary"`).
- A color the line already had (the same literal or class appears in a removed line): a moved or re-indented line, or an edit to another class.
- Lines that were not added or modified by the change.

## Examples
```svelte
<!-- ❌ --> <span class="text-red-500">{error}</span>
<!-- ❌ --> <div class="bg-[#2a2a2e]">
<!-- ✅ --> <span class="text-(--pd-state-error)">{error}</span>
<!-- ✅ --> <div class="bg-(--pd-content-card-bg)">
```
