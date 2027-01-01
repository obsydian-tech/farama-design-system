Switches between parts of one page.

## What to say

- One or two words each: "Growing", "Picking", "Finished".
- Add how many are in each one.

## Do

- Open on the one with the most to do.
- Let them slide sideways when they do not fit.

## Do not

- Use them for steps. Use the Progress tracker.

## Parts

1. **Tab list**: a row of tabs on a 1px border. On phone, up to four tabs share the row with the count under the word; five or more scroll sideways.
2. **Tab**: label in `--font-label`, an optional 16px Lucide icon before it, an optional count after it. 40px tall; 44px on touch; 48px on phone.
3. **Indicator**: a 2px green line under the selected tab.
4. **Panel**: the content, 24px below the list.

## States

| State | How |
| --- | --- |
| Default | Subtle text |
| Hover | Neutral subtle hovered fill, full-strength text, 100ms |
| Focus | Ring drawn inside the tab, keyboard only |
| Selected | `aria-selected="true"`: green text, semibold, the indicator, the count turns selected |

## Behaviour

- Arrow keys move between tabs and select them at once (automatic activation); Home and End jump to the ends.
- When tabs overflow on phone (five or more tabs), the list scrolls sideways and the selected tab scrolls into view.
- Use 2 to 7 tabs. If one view is used far more than others, it goes first.

## Accessibility

- `role="tablist"` with a label (the record's name), `role="tab"` on each tab with `aria-selected` and `aria-controls`, `role="tabpanel"` with `aria-labelledby`.
- Roving `tabindex`: only the selected tab is in the tab order (`tabindex="-1"` on the rest). The panel has `tabindex="0"` when it has no focusable content.
- The indicator is not the only cue: the selected tab also changes weight and colour.
