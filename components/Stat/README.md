One figure with its name and what it means.

## What to say

- Name first, then the figure with its unit, then a comparison: "8 of 10 growers have planted".

## Do

- On the website, say it in the sentence under the page title first. Use this only when a figure needs its own place.
- Show four at most.
- Open the list behind the figure when it is tapped.

## Do not

- Show a figure nobody acts on.

## Parts

1. **Label**: what is counted, with an optional 16px icon.
2. **Value**: Large figures in Plus Jakarta Sans, tabular figures.
3. **Meta line**: the change or the reason to act, in words, with an icon.

## Kinds

| Class | Use | Never |
| --- | --- | --- |
| `fm-stat` | A count or amount on a dashboard | For a number nobody acts on |
| `a.fm-stat` | Opens the filtered list behind the number | Without a destination when one exists |
| `fm-stat__meta--attention / --danger` | "2 overdue", "1 failed check" | For a normal change |
| `fm-stat-row` | 2 to 4 stats in a row; wraps on phone | More than 4 |

## States

| State | How |
| --- | --- |
| Loading | Skeleton bar the height of the value |
| No data | The value shows "None yet" in subtle text, never 0 when nothing is set up |
| Hover (link) | Raised-hovered background, bold border |

## Behaviour

- Lead with what needs attention: a dashboard opens on the stat with overdue work first.
- The number links to the list it counts, already filtered.
- Change is said in words with direction: "3 more than last month", not "+3".

## Accessibility

- Never rely on the meta colour; the meta line always has words.
