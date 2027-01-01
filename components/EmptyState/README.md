What a page or list shows when there is nothing in it.

## What to say

- Say what will be here, then how to start: "Add the first thing you are growing this season."
- All done is good news: "Nothing to do today".

## Do

- Give one button.
- Say why when nothing was found.

## Do not

- Leave a blank space.
- Make a joke of it.

## Parts

1. **Heading**: what is empty, `--font-heading-medium`.
2. **Line**: one sentence on why, or on what will appear here.
3. **Action** (optional): one button. Primary on a page, default inside a card or table.

## Sizes

| Class | Use |
| --- | --- |
| (default) | A whole page or a large panel: 64px circle, 48px padding |
| `fm-empty-state--compact` | Inside a card, a table body or a drawer: 48px circle, smaller heading, small default button |

## States

| State | How |
| --- | --- |
| First use | Explains what will appear and offers the action that starts it |
| No results | Names the search or filter and offers to clear it |

## Behaviour

- Show it only after the data has loaded. While loading, show skeletons in the shape of the content.
- No results after a filter keeps the filter bar visible above it.
- On phone the action button grows to 48px.

## Accessibility

- The heading is a real heading at the right level for its place in the page.
- The icon is decorative (`aria-hidden`); the heading carries the meaning.
- When a list empties because of a person's action, wrap the state in `role="status"` so the change is announced.
