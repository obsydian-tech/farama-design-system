Starts an action. Use a Link to go somewhere.

## What to say

- Say what will happen: "Save 12 crates", "Send to Hilma". Never "OK" or "Submit".
- Two or three words. Start with a verb.
- When it works, say the result in a Flag: "Plan sent to Hilma".

## Do

- One green main button on a screen.
- Keep harvest yellow for recording a picking.
- Put the way out beside a red button: "Keep it".

## Do not

- Two green buttons side by side.
- A grey button with no reason why.
- Yellow for anything except picking.

## Parts

1. **Container**: pill (`--radius-full`), 40px tall by default, at least 44px wide.
2. **Label**: a verb in sentence case, `--font-label`.
3. **Icon** (optional): Lucide, 16px, before the label. An icon after the label is only for `chevron-down` (opens a menu) or `arrow-right` (moves to the next step).
4. **Spinner**: shown in place of the label while the action runs.

## Kinds

| Class | Use | Never |
| --- | --- | --- |
| `fm-button--default` | Secondary actions beside a primary: "Edit", "Cancel" | As the only action in a dialog that commits something |
| `fm-button--subtle` | Low-emphasis actions in toolbars, table rows, cards | For anything destructive |
| `fm-button--link` | An action that sits inside text or needs the least weight | For navigation (use a real link) |

No class gives the neutral filled button, for rare tertiary actions in dense UI.

## Sizes

| Class | Height | Use |
| --- | --- | --- |
| `fm-button--small` | 32px | Dense desktop tables and toolbars only. Keeps a 44px hit area on touch screens. |
| (default) | 40px | Desktop default |
| `fm-button--block` | full width | Phone forms and the primary action of a bottom sheet |
| `fm-button--icon` | square | Icon-only. Must have `aria-label`, and should have a tooltip. |

## States

| State | How |
| --- | --- |
| Hover | Background moves one step (`*-hovered`), 100ms |
| Pressed | `*-pressed` background and scale to 0.97 (no scale under reduced motion) |
| Focus | 2px green ring, 2px offset, keyboard focus only (`:focus-visible`, from base.css) |
| Selected (toggle) | `aria-pressed="true"`: selected background and border |
| Disabled | `disabled` or `aria-disabled="true"`: disabled fill and text. Prefer keeping the button enabled and explaining what is missing. |
| Working | `aria-busy="true"`: label fades and shrinks to 0.8 over 500ms, the spinner shows, the width never changes, clicks are ignored until the action lands |

## Behaviour

- Every button that calls the server goes to the working state at once and stays there until the response lands, then shows the result (a flag, a changed page or an inline error).
- Never disable a submit button to signal invalid fields; let the press run validation and show field messages.
- In a button group the primary sits last on desktop (right) and first on phone (top) with `fm-button-group--stack-phone`.
- A danger action that cannot be undone opens a Modal dialog that names the person and the consequence.

## Accessibility

- Use `<button type="button">` (or `type="submit"` in a form). Use `<a class="fm-button">` only when it navigates.
- Working state: `aria-busy="true"` on the button, and announce the outcome in a live region (the Flag does this).
- Label contrast is checked for every appearance in both themes.
