---
title: Use a <button> or <a> for clickable elements, not a <div> or <span> with onclick
severity: warning
applies_to: ["packages/renderer/src/**/*.svelte", "packages/ui/src/**/*.svelte"]
sources:
  - https://www.w3.org/WAI/WCAG22/Understanding/keyboard
  - https://www.w3.org/WAI/WCAG22/Understanding/name-role-value
  - https://svelte.dev/docs/svelte/compiler-warnings#a11y_click_events_have_key_events
---
## Check
Does the change add a click handler (`onclick`, `on:click`) to a non-interactive HTML element such as `<div>`, `<span>`, `<li>`, `<td>`, `<tr>`, `<p>` or `<img>`?

## Violation
An added `onclick={…}` or `on:click={…}` on one of these elements: keyboard users can't reach it and screen readers don't announce it as a control. Use a `<button type="button">` (an action) or an `<a>` (navigation). Svelte only warns about it, and Podman Desktop's lint doesn't report it.

## Not a violation
- Handlers on `<button>`, `<a>`, `<input>`, `<select>`, `<textarea>`, `<label>`, `<summary>`, `<svelte:window>`, `<svelte:document>`, `<svelte:body>`, and on components (capitalized tags: `<Button on:click>`, `<Link onclick>`, `<Checkbox onclick>`).
- An element made into a control: a `role`, a `tabindex` that can be 0 (`"0"`, `{0}`, `{cond ? 0 : -1}`) and a key handler (`onkeydown`, `onkeyup`) on the same element.
- An element hidden from assistive technologies (`aria-hidden="true"`, `role="presentation"`, `role="none"`), or a handler that only stops the event (`onclick={e => e.stopPropagation()}`).
- A mouse shortcut that repeats a `<button>` or `<a>` inside the same element (a row click that does what the row's own link does).
- A handler the element already had (the same `onclick` appears in a removed line), for example when the change only edits its class.
- An element whose opening tag isn't all in the shown lines: the `role`, `tabindex` or key handler may be on an unchanged line.
- Lines that were not added or modified by the change.

## Examples
```svelte
<!-- ❌ --> <div class="cursor-pointer" onclick={toggle}>Details</div>
<!-- ✅ --> <button type="button" onclick={toggle}>Details</button>
```
