---
title: Give every form control a programmatic label
severity: warning
applies_to: ["packages/renderer/src/**/*.svelte", "packages/ui/src/**/*.svelte"]
sources:
  - https://www.w3.org/WAI/WCAG22/Understanding/info-and-relationships
  - https://www.w3.org/WAI/WCAG22/Understanding/labels-or-instructions
  - https://www.w3.org/WAI/WCAG22/Understanding/name-role-value
---
## Check
Does an added `<input>`, `<select>`, `<textarea>` or form control component (`Input`, `NumberInput`, `Checkbox`, `Dropdown`, `FileInput`, `SlideToggle`) lack a programmatic label?

## Violation
An added control with none of: a `<label for="…">` matching its `id`, a `<label>` wrapping it, `aria-label`, `aria-labelledby`, `title`, or the component's label prop listed below. A `placeholder`, or text next to the control that isn't a `<label>` (`<span>Name</span>`), doesn't count: screen readers announce an unnamed field.

## Not a violation
- `type="hidden"`, `type="submit"`, `type="button"` and `type="reset"` inputs, and controls hidden with `class="hidden"` or `hidden`.
- `Input`: `aria-label`, `title`, or `id` with a `<label for>`. `NumberInput`: `aria-label` (it has no `id`). `Checkbox`: text children or `title`. `Dropdown`: `ariaLabel` (camelCase), `id` with a `<label for>`, or `sr-only` text in its `left` snippet (rendered inside its button). `FileInput`: `aria-label`, or `id` with a `<label for>`. `SlideToggle`: text children or `aria-label`.
- `SearchInput` and `PasswordInput`: they always set their own `aria-label`.
- A control the change doesn't add (its opening `<Input`/`<input` line is unchanged, for example when only `on:input=` becomes `oninput=`), or whose opening tag or surrounding form isn't all in the shown lines: its label, or a `<label>` wrapping it, may be on an unchanged line.
- Lines that were not added or modified by the change.

## Examples
```svelte
<!-- ❌ --> <span>Name</span> <Input bind:value={name} placeholder="Name" />
<!-- ❌ --> <NumberInput bind:value={cpus} type="integer" />
<!-- ✅ --> <label for="name">Name</label> <Input id="name" bind:value={name} />
<!-- ✅ --> <NumberInput aria-label="CPUs" bind:value={cpus} type="integer" />
```
