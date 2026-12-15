---
title: Give icon-only buttons and links an accessible name
severity: warning
applies_to: ["packages/renderer/src/**/*.svelte", "packages/ui/src/**/*.svelte"]
sources:
  - https://www.w3.org/WAI/WCAG22/Understanding/name-role-value
  - https://www.w3.org/WAI/WCAG22/Understanding/non-text-content
  - https://github.com/podman-desktop/podman-desktop/blob/main/DESIGN-GUIDELINES.md#button-styling
---
## Check
Does an added button or link that shows only an icon lack an accessible name?

## Violation
- An added `<button>` or `<a>` whose only content is an icon (`<Icon>` without a `title`, `<svg>`, `<i class="fas …">`, an `<img>` with empty `alt`), with no `aria-label`, `aria-labelledby` or `title`.
- An added `<Button icon={…} />` (or another button component given an `icon`) with no text inside and none of these attributes.

Screen readers announce it as just "button". A tooltip (`{@attach tooltip(…)}`, `<Tooltip>`) only describes the element: it is not a name.

## Not a violation
- Text next to the icon, visible or `sr-only`, also from a variable: `<Button icon={faPlus}>Create</Button>`, `<button><Icon icon={faPlay} /> {label}</button>`, `<button><Icon icon={faPlay} /><span class="sr-only">Start</span></button>`.
- `aria-label`, `aria-labelledby` or `title` on the element, whatever its value (a variable is fine; the wording isn't judged here).
- An icon that carries the name: `<button><Icon icon={faPlay} title="Start" /></button>` (svelte-fa renders it with `role="img"` and a `<title>`), or an `<img>` with a non-empty `alt`.
- Components that always name themselves or require a name: `CloseButton` ("Close"), `ListItemButtonIcon` (`title`), `DropdownMenu.Item` (`title`), `LoadingIconButton` (`action`), `RefreshButton` (`label`).
- An element that spreads props (`{...restProps}`): the caller passes the name.
- An element whose opening tag or children aren't all in the shown lines: the name may be on an unchanged line.
- Lines that were not added or modified by the change.

## Examples
```svelte
<!-- ❌ --> <Button icon={faPlay} onclick={start} />
<!-- ❌ --> <button onclick={refresh}><Icon icon={faRotateRight} /></button>
<!-- ✅ --> <Button icon={faPlay} aria-label="Start {name}" onclick={start} />
<!-- ✅ --> <button aria-label="Refresh" onclick={refresh}><Icon icon={faRotateRight} /></button>
```
