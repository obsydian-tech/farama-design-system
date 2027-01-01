A panel from the right, for adding or changing something without leaving the page.

## What to say

- Title: what is being done, "Plan a crop". Say at the bottom if it has been sent.

## Do

- Keep the buttons in view at the bottom.
- Ask before closing if something was typed.

## Do not

- Open one drawer from another.
- Use it on a phone. Use the panel from the bottom.

## Parts

1. **Blanket**: the shared `fm-blanket` from Modal dialog, behind the drawer.
2. **Container**: overlay surface, full height, right edge, 24px radius on the left corners, overlay shadow.
3. **Header**: title (`--font-heading-medium`), an optional one-line description, and a close button. A border below.
4. **Body**: scrolls on its own. Forms use `fm-drawer__form` for 20px between fields.

## Sizes

On phone (under 768px) every drawer is full screen with no radius, and the footer buttons stack with the primary on top at 48px.

## States

| State | How |
| --- | --- |
| Opening | Slides in from the right over 300ms; the blanket fades. Under reduced motion it only fades |
| Saving | Save goes to its working state; fields stay readable but are not editable |
| Error | A danger Section message at the top of the body, and Inline messages at the fields |

## Behaviour

- The footer is always visible, however long the form. Save never scrolls out of reach.
- Escape, the close button and a blanket click close it, with the discard check if anything changed.
- One drawer at a time. A drawer may open a Modal dialog (for a confirm), never another drawer.
- Every save records who, when and what changed; the footer note shows the last change.

## Accessibility

- `role="dialog"`, `aria-modal="true"`, `aria-labelledby` on the title.
- Focus moves to the first field on open (or the close button for read-only drawers), is trapped inside while open, and returns to the control that opened it on close.
- Escape closes it (with the discard check). The page behind is `inert`.
- The close button has `aria-label="Close"`.
