---
title: Fix Svelte accessibility warnings instead of adding a `svelte-ignore` comment
severity: warning
applies_to: ["packages/renderer/src/**/*.svelte", "packages/ui/src/**/*.svelte"]
sources:
  - https://svelte.dev/docs/svelte/compiler-warnings
---
## Check
Does the change add a `<!-- svelte-ignore … -->` comment that names an accessibility warning (`a11y_…`, or the Svelte 4 form `a11y-…`)?

## Violation
An added line such as `<!-- svelte-ignore a11y_click_events_have_key_events -->` or `<!-- svelte-ignore a11y_no_static_element_interactions a11y_missing_attribute -->` that wasn't there before, or an existing `svelte-ignore` comment that gains an `a11y_…` name.

## Not a violation
- An existing comment that the change only moves, reindents or keeps next to code it edits (the same warning already appeared in a removed line).
- Removing a `svelte-ignore` comment, or a warning name from one.
- `svelte-ignore` for warnings that aren't accessibility ones (`state_referenced_locally`, `svelte_component_deprecated`).
- Lines that were not added or modified by the change.

## Examples
```svelte
<!-- ❌ -->
<!-- svelte-ignore a11y_click_events_have_key_events a11y_no_static_element_interactions -->
<div onclick={toggle}>Details</div>

<!-- ✅ -->
<button type="button" onclick={toggle}>Details</button>
```
