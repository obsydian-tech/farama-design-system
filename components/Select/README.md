Chooses one thing from a list.

## What to say

- The empty choice says what to choose: "Choose a crop".
- Use the name growers use for a crop.

## Do

- Use the phone's own list for short lists.
- Add a second line when two growers could be mixed up, such as where they farm.

## Do not

- Use it for two or three choices. Tiles are quicker.

## Parts

1. **Box**: the same box as Text field: 40px (48px on phone), `--radius-medium`, `--color-border-input`.
2. **Value**: the chosen option, or a placeholder in `--color-text-subtlest`.
3. **Chevron**: Lucide `chevron-down`, 20px, `--color-icon-subtle`; turns over when the list is open.
4. **Filter** (optional): a small Text field pinned to the top of the panel.
5. **Group heading** (optional): `--font-heading-xxsmall` in `--color-text-subtlest`.
6. **Option**: 40px row (48px on phone), optional leading icon, a second line for context, and a check on the chosen one.

## Kinds

| Class | Use | Never |
| --- | --- | --- |
| `fm-select` + native `<select>` | Up to about 10 fixed options; the phone shows its own picker | When options need a second line or an icon |

## Sizes

| Class | Height | Use |
| --- | --- | --- |
| `fm-select--small` | 32px | Table toolbars and filters on desktop |
| (default) | 40px | Forms and drawers |
| (phone, automatic) | 48px | Every select below 768px |
| `fm-select--fit` | content | Inline, such as "Show 25 per page" |

## States

| State | How |
| --- | --- |
| Hover | `--color-background-input-hovered` |
| Focus or open | 2px `--color-border-focused` ring; `fm-select--open` while the panel shows |
| Error | `aria-invalid="true"` on the control: 2px danger border and the Field message |
| Option focused | `fm-select-option--focused` (keyboard) or hover: `--color-background-neutral-subtle-hovered` |
| Option selected | `aria-selected="true"`: `--color-background-selected`, `--color-text-selected`, check icon |
| Option disabled | `aria-disabled="true"` and a second line that says when it becomes available |

## Behaviour

- Open on click, Enter, Space or Down arrow. Type-ahead jumps to the first match. Escape closes and keeps the old value.
- The panel opens below the box, or above when there is no room, and is at least as wide as the box.
- Add a filter when the list is longer than 10. The filter matches anywhere in the label and the second line.
- The placeholder option of a native select is `disabled`, so it cannot be chosen again once a value is picked.
- Opening a filtered list puts the cursor in the filter, and the first match is active: arrows move through the list, Enter picks, Escape closes.

## Accessibility

- Native select: `<label for>` and nothing else needed.
- Group headings are `role="presentation"` inside the list, or use `role="group"` with `aria-labelledby`.
- The chosen option is marked by weight, colour and a check, never colour alone.
