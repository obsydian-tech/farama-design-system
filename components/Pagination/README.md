Moves through a long list on a computer.

## What to say

- Say where you are: "Showing 21 to 40 of 132 deliveries".

## Do

- Keep filters when the page changes.

## Do not

- Use it in the phone app. Show the latest two or three and a row for the rest.

## Parts

1. **Summary**: "Showing 21 to 40 of 132 deliveries", with the numbers in tabular figures and the noun of the list.
2. **Previous**: `chevron-left` and the word "Previous".
3. **Pages**: the first, the last, the current and one each side, with an `ellipsis` gap between.
4. **Current page**: selected fill, green text and a 1px green ring.
5. **Next**: "Next" and `chevron-right`.
6. **Position** (phone only): "Page 2 of 7" between Previous and Next.

## States

| State | How |
| --- | --- |
| Hover | Neutral subtle hovered fill, 100ms |
| Focus | 2px green ring, keyboard only |
| Current | `aria-current="page"`: selected fill, green text, semibold |
| Disabled | Previous on the first page and Next on the last: disabled text, not clickable |
| Loading | The summary and pages stay; the table shows its loading state; the summary updates when the page lands |

## Behaviour

- The page is in the URL (`?page=2`), so Back and shared links work.
- Moving to a page keeps filters and sort, scrolls to the top of the table and moves focus to the table's caption.
- On phone only Previous, "Page 2 of 7" and Next show, at 48px, centred under a full-width summary.

## Accessibility

- `<nav>` with a label naming the list ("Delivery pages").
- Page links have `aria-label="Page 3"`; the current one has `aria-current="page"`.
- The summary is `aria-live="polite"`, so the new range is announced after a page change.
- The gap is `aria-hidden`. Every page control has a 44px hit area on touch.
