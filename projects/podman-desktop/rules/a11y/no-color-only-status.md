---
title: Don't show a status by color alone
severity: warning
applies_to: ["packages/renderer/src/**/*.svelte", "packages/ui/src/**/*.svelte"]
sources:
  - https://www.w3.org/WAI/WCAG22/Understanding/use-of-color
---
## Check
Does an added status indicator (a dot, badge, icon or text whose color depends on a state such as running, stopped, error or connected) show the state by color alone, with no text, icon shape or accessible name that also changes with the state?

## Violation
- An empty dot or badge whose color switches with a state: `<div class="w-2 h-2 rounded-full {connected ? 'bg-(--pd-status-connected)' : 'bg-(--pd-status-disconnected)'}">`, `class:bg-(--pd-status-running)={running}`, `style:background-color={statusColor}`, a color picked from a status map.
- The same icon in a different color for each state: `<Icon icon={faCircle} class={statusColor} />`.
- Text that stays the same while its color shows the state: `{usage}%` that turns `text-(--pd-state-error)` over a limit.
- Such a dot or icon next to text that names the thing, not its state: `<span>{contextName}</span>`, `{provider.name}`.

In each case nothing else (text, icon shape, accessible name) changes with the state, so people who can't tell the colors apart, and screen readers, don't get it.

## Not a violation
- Text that names the state (not just the thing), visible or `sr-only`, in the same element or right next to it: `<div class="… {color}"></div><span>{statusLabel}</span>`, a `Label name={info.text}` wrapping the dot, a status map that also gives a `label` or `text` that is rendered.
- An icon whose shape changes with the state (`faCircleCheck` / `faCircleXmark`, `icon={getIcon(status)}`, `status.icon`), or a `Spinner` for a transitional state.
- An `aria-label`, `title` or tooltip that names the state and changes with it: `title={status}`, `aria-label={capitalize(status)}`.
- Components that already pair the color with text, shape or a name: `StatusIcon` (`title={status}`), `StatusDot`, `StatusDotIcon` without `decorative` (`aria-label` is the status), `ConnectionStatus`, `ProviderStatus`, `ProviderWidgetStatusStyle`, `ExtensionStatus`, `ErrorMessage`, `WarningMessage`.
- Color that doesn't carry a state: a fixed color, the hover, focus, selected, checked or disabled styling of a control, an error message whose text says what is wrong.
- The invalid styling of a form field that also shows an error message or tooltip (`class:border-b-(--pd-input-field-stroke-error)={error}`): the message is often a sibling outside the shown lines.
- A state color the element already had: the same color variable appears in a removed line, also when only its form changed (`bg-[var(--pd-state-error)]` → `bg-(--pd-state-error)`), or the change only moves the element or edits another class.
- An element whose classes or children aren't all in the shown lines: the text may be on an unchanged line.
- Lines that were not added or modified by the change.

## Examples
```svelte
<!-- ❌ --> <div class="w-2 h-2 rounded-full {connected ? 'bg-(--pd-status-connected)' : 'bg-(--pd-status-disconnected)'}"></div>
<!-- ✅ --> <div class="w-2 h-2 rounded-full {connected ? 'bg-(--pd-status-connected)' : 'bg-(--pd-status-disconnected)'}"></div>
           <span>{connected ? 'Connected' : 'Disconnected'}</span>
<!-- ✅ --> <StatusIcon icon={ContainerIcon} status={container.state} />
```
