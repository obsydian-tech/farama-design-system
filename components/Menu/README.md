A short list of things to do, opened from a button.

## What to say

- Each line starts with a verb: "Change the plan", "Call Selma".
- The button that opens it is named for its row: "More for Selma N."

## Do

- Put removing something last, in red, under a line.
- Keep it to seven lines.

## Do not

- Hide the main action of the page in a menu.
- Put a menu inside a menu.

## Parts

1. **Trigger**: a button with `aria-haspopup="menu"`, usually `ellipsis` (icon-only) or a label with `chevron-down`.
2. **Container**: overlay surface, `--radius-large`, overlay shadow, 6px padding, 220px to 320px wide.
3. **Section**: a group of related items, divided by a 1px border. Optional heading in `--font-heading-xxsmall`.
4. **Item**: 16px Lucide icon, label, and an optional end slot (a shortcut, a value, or a check). 40px tall, 44px on touch, 48px on phone.

## Kinds

| Class | Use |
| --- | --- |
| `fm-dropdown-menu__item` | An action or a link |
| `role="menuitemradio"` + `aria-checked` | One choice from a set (sort by); a `check` in the end slot marks the chosen one |
| `fm-dropdown-menu__item--danger` | Removes or ends something; opens a confirm. Always last |
| `fm-dropdown-menu--end` | Aligned to the trigger's end (row actions at the right edge) |
| `fm-dropdown-menu--inline` | Rendered in place, for docs only |
| `fm-dropdown-menu--floating` | Placed by the app in a top-layer overlay (no absolute position of its own) |

## States

| State | How |
| --- | --- |
| Hover | Neutral subtle hovered fill, 100ms (danger items: danger subtle) |
| Focus | Keyboard focus moves the ring between items, drawn inside the item |
| Pressed | Neutral subtle pressed fill |
| Checked | Selected text colour and a check at the end |

## Behaviour

- Opens on click, Enter, Space or Down arrow; focus goes to the first item (Up arrow opens it on the last).
- Up and Down move between items and wrap; Home and End jump; typing a letter jumps to the next item starting with it.
- Enter or Space runs the item and closes the menu; focus returns to the trigger. Escape closes without running anything; Tab closes and moves on.
- Running a danger item opens a Modal dialog that names the person and the consequence.
- On phone the menu opens as a bottom sheet with 48px items.

## Accessibility

- Container `role="menu"` with a label; sections `role="group"`; items `role="menuitem"` (or `menuitemradio`/`menuitemcheckbox`); list items `role="none"`.
- Roving focus: only one item is in the tab order at a time.
- Trigger has `aria-haspopup="menu"`, `aria-expanded` and `aria-controls`.
