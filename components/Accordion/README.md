Headings that open to show more.

## What to say

- Say what is inside, and how much: "Earlier seasons, 2".

## Do

- Use it for things most people do not need.

## Do not

- Hide a problem or an amount of money in it.

## Parts

1. **Header**: title, optional meta ("3 rules"), chevron at the end. At least 44px tall.
2. **Panel**: the section's content.
3. **Divider**: 1px border between items.

## Kinds

| Class | Use | Never |
| --- | --- | --- |
| `fm-accordion` | Grouped settings, FAQ, long forms split by topic | Hiding the one thing people came for |

## States

| State | How |
| --- | --- |
| Closed | Chevron down |
| Open | Chevron up (rotates 180°, 200ms; instant under reduced motion) |
| Hover | Raised-hovered background on the header |
| Contains an error | Header meta shows "1 problem" in danger text with icon, and the item opens |

## Behaviour

- Several items may be open at once unless the content is a strict sequence.
- If a form inside has an error on submit, its item opens and focus moves to the first error.

## Accessibility

- Built on `<details>` and `<summary>`, so keyboard and screen readers work without script.
- Do not put interactive controls inside the summary.
