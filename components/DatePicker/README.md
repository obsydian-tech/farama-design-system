Takes a day by typing it or choosing it on a calendar. Weeks start on Monday.

## What to say

- Show days as "15 Jan 2027" in a box and "Friday 15 January" in a sentence.
- Never show a date as numbers only. 5/1 means two different days to two different people.

## Do

- Say how far away the day is: "In 2 weeks".
- Explain why a day cannot be chosen.

## Do not

- Use it for a day everybody knows. Offer "Today" and "Yesterday" as buttons.

## Parts

1. **Field**: a Text field with the date as text and a `calendar-days` action button at the right edge.
2. **Panel**: an overlay, `--radius-large`, `--elevation-surface-overlay`, `--elevation-shadow-overlay`.
3. **Header**: previous and next month buttons (`chevron-left`, `chevron-right`) around the month and year.
4. **Weekdays**: Monday first, two letters, `--font-body-small` in `--color-text-subtlest`.
5. **Day**: a 40px circle (44px on touch). Today has a ring; the chosen day is green with white text; days from the next and previous month are dimmed.
6. **Footer** (optional): the rule that limits the dates ("Earliest start is today") and a "Today" link.

## States

| State | How |
| --- | --- |
| Field | All the Text field states: hover, focus, error, disabled, read only |
| Day hover | `--color-background-neutral-subtle-hovered` |
| Today | 1px `--color-border-bold` ring and bold figures, `aria-current="date"` |
| Chosen | `--color-background-brand-bold`, `--color-text-inverse` |
| Outside month | `--color-text-subtlest`; still choosable |
| Unavailable | `disabled`: `--color-text-disabled`. The footer says why. |

## Behaviour

- The calendar opens from the button, or with Alt + Down arrow in the field. It does not open on focus, so keyboard and screen reader users can just type.
- In the calendar, arrows move by day and week, Page Up and Page Down by month, Home and End to the start and end of the week, Enter chooses, Escape closes and returns focus to the field.
- Help text under the field turns the date into words: "Monday, in 12 days". This catches a wrong year or a weekend.
- On phone the panel opens as a bottom sheet.

## Accessibility

- The field is a normal text input with a `<label for>`; the calendar is optional.
- The button has `aria-label` naming the field ("Choose start date"), `aria-haspopup="dialog"` and `aria-expanded`.
- The panel is `role="dialog"` labelled by the month title, which is a polite live region so month changes are announced.
- Days are buttons in a `role="grid"` with full labels: "Monday 25 January 2027". Today adds ", today" and `aria-current="date"`; the chosen day has `aria-pressed="true"` (or `aria-selected` on a grid cell).
- Weekday headings use `<abbr title>` with the full name.
