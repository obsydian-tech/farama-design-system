What happened to a crop or a grower, the latest first.

## What to say

- Who did what: "Selma picked 12 crates of tomatoes".
- Give the time: "Today, 11:42".

## Do

- Show corrections as new lines, with the old figure still there.

## Do not

- Change or remove a line after it is written.

## Parts

1. **List**: an ordered list, newest event at the top.
2. **Day heading** (optional): "Today", "Yesterday", "5 Jan 2027", for long lists.
3. **Line**: a 1px line joins the markers, so the events read as one history.
4. **Time**: when, in words, in subtle small text. The full date and time is in the `<time>` element and its tooltip.
5. **More** (optional): "Show older events" at the end.

## States

| State | How |
| --- | --- |
| Loading | Three skeleton events: a round skeleton marker and two text lines (see Skeleton) |
| More | A last item, `li.fm-timeline__more`, holding a subtle "Show older events" button |
| New event | Slides in at the top; the newest event's marker gets a ring for 2 seconds. Under reduced motion it only appears |
| Error | A Section message (danger) above the list; events already loaded stay |

## Behaviour

- Newest first. Load 20 events at a time; "Show older events" loads the next 20 and keeps focus on the first new one.
- Group by day when the list covers more than one day.
- A correction is a new event beside the original, never an edit of it.
- Each event can link to the record it changed. The summary is not a button; use a link inside it.

## Accessibility

- Day headings are list items with a heading role, so screen readers can jump between days.
- Times use `<time datetime="2027-01-05T09:12">` with a `title` holding the full date and time.
- Changes shown as struck and new values use `<del>` and `<ins>` with visually hidden "from" and "to", because most screen readers don't announce them.
- New events added while the page is open are announced politely, at most once a minute.
