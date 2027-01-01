Says how long is left, or how late something is.

## What to say

- Near: "Due today", "Due in 2 days". Far: "Plant by 15 January". Past: "3 days late".

## Do

- Turn amber at 3 days and red when late.

## Do not

- Count hours. Farm work is planned in days.

## Parts

1. **Lozenge**: a `fm-lozenge` with `fm-deadline` added, so it has the same pill, size and colours as every other status.
2. **Icon**: `clock` while it is due, `clock-alert` once it is overdue, `circle-check` when done, `circle-pause` when paused.
3. **Exact date**: in `datetime` and `title` on the `<time>` element, for people who want it.

## States

| State | Class | Icon | Words |
| --- | --- | --- | --- |
| Later (on track) | `fm-lozenge fm-deadline` | `clock` | "Due in 12 days" |
| Soon (at risk) | `fm-lozenge--warning` | `clock` | "Due in 2 days" |
| Today | `fm-lozenge--warning` | `clock` | "Due today" |
| Overdue (breached) | `fm-lozenge--danger` | `clock-alert` | "1 day late", "3 days late" |
| Done | `fm-lozenge--success` | `circle-check` | "Done 29 December" |
| Inline | add `fm-deadline--inline` | same | same, without the pill, for meta lines |

## Behaviour

- Count in whole days.
- The chip updates when the page refreshes its data; it does not tick live.
- When the work is done, the chip turns into "Done 29 December" and stays, so the record shows it was on time.

## Accessibility

- Use `<time datetime="2027-01-05">` and put the full date in `title`.
- The icon is decorative; the words carry the meaning, so colour is never the only signal.
- Do not announce chip changes in a live region; they change on refresh, not while someone reads.
