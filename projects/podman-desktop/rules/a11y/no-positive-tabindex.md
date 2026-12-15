---
title: Don't give elements a positive tabindex
severity: warning
applies_to: ["packages/renderer/src/**/*.svelte", "packages/ui/src/**/*.svelte"]
sources:
  - https://www.w3.org/WAI/WCAG22/Understanding/focus-order
  - https://github.com/podman-desktop/podman-desktop/blob/main/DESIGN-GUIDELINES.md#domtab-order
  - https://svelte.dev/docs/svelte/compiler-warnings#a11y_positive_tabindex
---
## Check
Does an added or modified line give an element or component a `tabindex` greater than 0?

## Violation
`tabindex="1"`, `tabindex={2}`, `tabindex={index + 1}`: the element jumps ahead of everything else in the tab order, so focus no longer follows the visual order. Put the elements in the DOM in the order they should be reached.

## Not a violation
- `tabindex="0"` (focusable in DOM order) and `tabindex="-1"` (focusable from code only).
- A value computed at runtime that can only be 0 or -1 (`tabindex={active ? 0 : -1}`), or a variable or call whose value isn't shown (`tabindex={getTabIndex()}`).
- A `tabindex` the element already had (the same value appears in a removed line), for example when the change only edits its class.
- Lines that were not added or modified by the change.

## Examples
```svelte
<!-- ❌ --> <button tabindex="1" onclick={save}>Save</button>
<!-- ❌ --> <button tabindex={index + 1} onclick={() => select(index)}>{item.name}</button>
<!-- ✅ --> <button onclick={save}>Save</button>
<!-- ✅ --> <button tabindex={index === selected ? 0 : -1} onclick={() => select(index)}>{item.name}</button>
```
