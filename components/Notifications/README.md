The list behind the bell.

## What to say

- Name who and what: "Selma N. picked 12 crates of tomatoes".
- Give the day in words: "Today, 11:42".

## Do

- Put what needs an answer first.
- Let people act from the line itself.

## Do not

- Send news nobody can act on.

## Parts

1. **Text** (`__text`): one sentence; the person's name in bold.
2. **Meta** (`__meta`): time in words ("20 min ago", "Yesterday") with the exact time in `title`, then the action link (`__action`).
3. **Unread dot** (`__dot`): green dot at the end of unread rows.

The **panel** (`fm-notifications-panel`) holds the header ("Notifications", "Mark all as read"), the list and a footer link to the full list.

## States

| State | How |
| --- | --- |
| Unread | `--unread`: brand-subtlest wash, full-strength text, green dot, and hidden "Unread." before the text |
| Read | No wash, subtle text, no dot |
| Urgent | `__icon--danger` with `clock-alert` and the deadline in words in the text |
| Empty | "You are all caught up." |

## Behaviour

- Opening the action marks the notification read. "Mark all as read" marks every one in the list.
- Newest first; group older ones under "Earlier" when the list is long.
- The panel opens from the bell in the top navigation and closes on Escape or a click outside, returning focus to the bell.
- Time updates when the panel opens: "20 min ago", "2 hours ago", "Yesterday", then "29 December".

## Accessibility

- The list is a `<ul>` in a region labelled "Notifications".
- Unread is not shown by colour alone: bold text, the dot and hidden "Unread." words.
- The action is a real link inside the row; the row itself is not a button.
- Avatars, icons and the dot are `aria-hidden`.
