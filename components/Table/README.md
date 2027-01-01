Rows and columns for comparing many things on a computer.

## What to say

- Column names in one or two words. Put the unit beside every figure.
- Empty: say when it will fill, "They show here after the first collection."

## Do

- Line figures up on the right.
- Start with what needs action first.
- Keep one button on a row.

## Do not

- Use it on a phone. Show a few rows with the same facts instead.
- Show a dash or 0 for something nobody has measured yet. Say "Not weighed yet". 0 kg means nothing was delivered.

## Parts

1. **Wrapper**: raised surface with border and radius; scrolls sideways inside itself, never the page.
2. **Header row**: small caps-free headings in subtlest text; sortable columns are buttons.
3. **Rows**: 48px tall by default; the first column names the thing (usually a grower).
4. **Cells**: status as a Lozenge, deadlines as a Deadline chip, numbers right-aligned in tabular figures, restricted values with a lock.
5. **Actions column** (optional): one subtle icon button opening a menu.
6. **Footer** (optional): Pagination.

## Kinds

| Class | Use | Never |
| --- | --- | --- |
| `fm-table--stack` | Rows become stacked cards under 768px; each `td` gets `data-label` | Tables with more than 6 columns (make a card list instead) |

## States

| State | How |
| --- | --- |
| Hover row | Raised-hovered background |
| Selected row | `aria-selected="true"` with selected wash and a checked checkbox |
| Sorted | `aria-sort` on the `th`; arrow icon shows direction |
| Loading | 5 skeleton rows keep the layout |
| Empty | One row with an Empty state message and the action that fills it |
| Filtered to nothing | "No growers match these filters" and a "Clear filters" button |

## Behaviour

- Default sort puts what needs action first: overdue, then due soon, then the rest.
- Clicking the first-column name opens the record; the whole row is not a link (it would trap the action buttons).
- Bulk actions appear in a bar above the table when rows are selected: "3 selected · Send reminder".
- Page size 20; Pagination says "Showing 21 to 40 of 132 deliveries".

## Accessibility

- Real `<table>` with `<th scope="col">` and a `<caption>` (visually hidden if a page heading already names it).
- Sort buttons inside `th`, with `aria-sort` on the `th`.
- The stacked phone layout repeats the column name per cell via `data-label`.
- When the table is wider than its box and scrolls sideways, the wrap becomes a named region a keyboard can reach: `tabindex="0"`, `role="region"` and `aria-label` set to the caption. The app does this only while it overflows.
