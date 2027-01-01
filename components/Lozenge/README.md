Says how one thing stands, with a word and an icon.

## What to say

- Use the same words everywhere: "Waiting for answer", "Not planted", "Growing", "Picking", "Finished", "Said no", "Crop lost".
- For a delivery: "To collect", "Collected", "Received", "20 kg short".
- For a payment: "Due 5 January", "3 days late", "Paid".

## Do

- Use the yellow one only for picking.
- Give a number when you have one: "3 days late".

## Do not

- Use colour without a word.
- Put more than one on a row.
- Make it a button.

## Parts

1. **Container**: pill (`--radius-full`), 24px tall.
2. **Word**: one to four words, `--font-heading-xxsmall` (12px, 600), sentence case.

## Kinds

| Class | Use | Never |
| --- | --- | --- |
| `fm-lozenge` (neutral) | Not started, draft, locked, archived | For anything that needs action |
| `fm-lozenge--information` | In progress, in review, sent, waiting on someone else | For success |
| `fm-lozenge--warning` | Due soon, needs a look, partly done | For errors |
| `fm-lozenge--danger` | Overdue, failed, blocked, does not match | For celebration or emphasis |
| `fm-lozenge--bold` | Add to any of the above for the one status per screen that matters most | On every row of a table |

## Sizes

| Class | Height | Use |
| --- | --- | --- |
| (default) | 24px | Tables, lists, cards |
| `fm-lozenge--large` | 32px | Page headers and the top of a record |

## States

| State | How |
| --- | --- |
| Static | A lozenge is not interactive. It has no hover, focus or pressed state. |
| Truncated | Wrap the word in `fm-lozenge__text` to cut long words with an ellipsis; put the full text in a tooltip |

## Behaviour

- A lozenge only shows status. To change status, use a button or a Select beside it.
- Deadlines inside a lozenge are in words and change as time passes: "Due in 2 days", then "Due today", then "1 day late".

## Accessibility

- The word is real text; the icon is `aria-hidden` (inlined Lucide icons are by default).
- Contrast of the word on each fill is checked in both themes.
- In a table, the column header names what the status is ("Payment"), so the lozenge does not need to repeat it.
- If a lozenge is cut short, the full text must be reachable: a tooltip on a focusable parent, or the word in the row's accessible name.
