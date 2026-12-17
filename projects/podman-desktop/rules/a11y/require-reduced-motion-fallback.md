---
title: Turn off added motion when the user prefers reduced motion
severity: warning
applies_to: ["packages/renderer/src/**/*.svelte", "packages/ui/src/**/*.svelte"]
sources:
  - https://www.w3.org/WAI/WCAG22/Understanding/animation-from-interactions
---
## Check
Does an added animation or transition that moves, resizes or rotates something lack a reduced-motion fallback?

## Violation
- A Tailwind animation that moves: `animate-spin`, `animate-bounce`, `animate-ping`, a custom `animate-[…]` of a transform, with no `motion-reduce:animate-none` on the same element.
- `transition-transform`, or `transition` / `transition-all` on an element whose transform classes change with a state (`hover:scale-110`, `peer-checked:after:translate-x-full`, `{open ? 'rotate-180' : ''}`), or `transition-all` or an explicit `transition-[width]` on one whose size classes change (`class:w-64={expanded}`), with no `motion-reduce:transition-none` on the same element.
- `motion-reduce:transform-none` alone, as the only fallback for a changing `rotate-*`, `scale-*` or `translate-*`: in Tailwind 4 those classes set their own `rotate`, `scale` and `translate` properties, which `transform-none` doesn't reset, so the element still moves.
- A Svelte `transition:`, `in:` or `out:` with `slide`, `fly`, `scale` or `crossfade` (`send` / `receive`), or `animate:flip`, whose movement doesn't stop under reduced motion. `motion-reduce:` classes don't stop these: Svelte runs them from JavaScript.
- In a `<style>` block, a `@keyframes` animation or a `transition` of `transform`, `translate`, `scale`, `rotate`, `width`, `height` or position, with no `@media (prefers-reduced-motion: reduce)` override.

Motion can make people with vestibular disorders dizzy or sick; the system setting asks apps to stop it.

## Not a violation
- Color, opacity, shadow and filter changes: `transition-colors`, `transition-opacity`, `animate-pulse`, Svelte `fade` and `blur`, and `transition` / `transition-all` on an element whose state classes only change color or opacity (`hover:bg-(--pd-link-hover-bg)`).
- Plain `transition` on an element whose state classes only change its size (`transition {expanded ? 'w-64' : 'w-12'}`): Tailwind 4's `transition` doesn't animate `width` or `height`.
- A fallback on the same element: `motion-reduce:transition-none`, `motion-reduce:animate-none`, the motion under `motion-safe:` (`motion-safe:animate-spin`), a `@media (prefers-reduced-motion: reduce)` override in the component's `<style>`, a duration of 0, or no distance (`fly`'s `x`/`y` of 0), when `prefersReducedMotion.current` (from `svelte/motion`) or a `matchMedia('(prefers-reduced-motion: reduce)')` check is true.
- Using a component, even one that animates: `Spinner`, `LinearProgress`, `Button` (also with `inProgress`), `Link` and `ChevronExpander` already turn their motion off; other components are judged when their own file changes.
- Transform classes that don't change with a state (`-translate-1/2` to center, a fixed `rotate-90`), and classes Podman Desktop's Tailwind doesn't define (`animate-in`, `zoom-in-95`: no animation plugin is installed).
- A transition or animation the element already had (the same class or directive appears in a removed line), for example when the change only edits another class.
- An element whose classes aren't all in the shown lines.
- Lines that were not added or modified by the change.

## Examples
```svelte
<!-- ❌ --> <Icon icon={faChevronDown} class="transition-transform {open ? 'rotate-180' : ''}" />
<!-- ❌ --> <Icon icon={faChevronDown} class="transition-transform motion-reduce:transform-none {open ? 'rotate-180' : ''}" />
<!-- ✅ --> <Icon icon={faChevronDown} class="transition-transform motion-reduce:transition-none {open ? 'rotate-180' : ''}" />
<!-- ✅ --> <ChevronExpander expanded={open} />
```

```svelte
<script lang="ts">
import { prefersReducedMotion } from 'svelte/motion';
import { fly, slide } from 'svelte/transition';
</script>

<!-- ❌ --> <div transition:slide={{ duration: 250 }}>
<!-- ✅ --> <div transition:slide={{ duration: prefersReducedMotion.current ? 0 : 250 }}>
<!-- ✅ --> <div transition:fly={{ y: prefersReducedMotion.current ? 0 : 200 }}>
```
