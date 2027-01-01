A question that stops everything until it is answered. On a phone it comes up from the bottom.

## What to say

- Title: the question, such as "Remove this crop?" Line: what is lost and what is kept.
- Buttons answer the question: "Keep it", "Remove crop".

## Do

- Use it before something that cannot be undone, or when money is marked as paid.

## Do not

- Use "Yes" and "No", or "Are you sure?"
- Use it for good news. That is a Flag.

## Parts

1. **Blanket**: covers the page in `--color-blanket` and catches clicks outside.
2. **Container**: overlay surface, `--radius-xlarge` (24px), overlay shadow.
3. **Header**: the title as a question or task, `--font-heading-medium`; an optional 24px icon before it for danger and warning; an optional close button.
4. **Body**: one or two short paragraphs. Scrolls on its own when long; header and footer stay put.
5. **Footer**: buttons at the end, primary (or danger) last.

## Kinds

| Class | Use | Never |
| --- | --- | --- |
| `fm-modal-dialog--danger` | Confirming something that destroys or cannot be undone. `triangle-alert` icon in danger, danger button | Without naming the person and the consequence |
| `fm-modal-dialog--warning` | Confirming something risky but reversible | For information only (use a Section message) |

## Sizes

| Class | Width | Use |
| --- | --- | --- |
| `fm-modal-dialog--small` | 400px | Confirms |
| (default) medium | 600px | Short tasks |
| `fm-modal-dialog--sheet` | full width | Phone. Applied by the phone breakpoint on its own; the class forces it |

On phone (under 768px) every dialog becomes a bottom sheet: full width, rounded top corners, a grab handle, buttons stacked with the primary on top at 48px.

## States

| State | How |
| --- | --- |
| Opening | Blanket fades in; the dialog rises 8px and fades in over 300ms. On phone the sheet slides up. Under reduced motion both only fade |
| Working | The confirm button goes to its working state; the other button is disabled; Escape and outside clicks are ignored until it lands |
| Error | A Section message (danger) appears at the top of the body; the dialog stays open |
| Closing | Fades out over 100ms; focus returns to the control that opened it |

## Behaviour

- One dialog at a time. Never open a dialog from a dialog.
- Escape and the close button cancel, except on a danger dialog that is not closable. A click on the blanket cancels only when nothing has been typed.
- Danger confirms never close on a blanket click.
- A closable danger dialog shows the Close (x) button in its header and closes on Escape, the same as Close and the safe button: nothing is sent and focus returns to the control that opened it. A danger dialog that is not closable has no Close button and ignores Escape.
- Long bodies scroll inside the dialog; the page under it never scrolls.

## Accessibility

- `role="dialog"` (or `role="alertdialog"` for danger confirms), `aria-modal="true"`, `aria-labelledby` on the title, `aria-describedby` on the body for confirms.
- Focus is trapped inside while open; Tab cycles through the dialog only.
- Escape closes it unless it is working, or unless it is a danger dialog that is not closable. A closable danger dialog's Close button is `aria-label="Close"`. On close, focus returns to the control that opened it.
- The page behind gets `inert`, so screen readers can't reach it.
