A filter that has been chosen, with a cross to remove it.

## What to say

- Use the same word as the filter: "Tomatoes", "Near Rundu".

## Do

- Show all chosen filters in one line above the list, with "Clear all".

## Do not

- Use it to show how something stands. That is a Lozenge.

## Parts

1. **Container**: 32px tall, `--radius-small` (squarer than a Lozenge, so the two are never confused), `--color-background-accent-<name>-subtler`.
2. **Text**: `--font-label` in `--color-text-accent-<name>`.
3. **Remove button** (optional): `x`, 24px inside the tag, 44px hit area on touch.

## Kinds

| Class | Use | Never |
| --- | --- | --- |
| `a.fm-tag` | A tag that filters the list by its value | For navigation to a new page |

## Sizes

One size, 32px. On touch the remove button keeps a 44px hit area.

## States

| State | How |
| --- | --- |
| Static | No hover |
| Link hover | Underline |
| Remove hover | The remove button gets `--color-background-neutral-subtle-hovered` |
| Focus | 2px green ring on the remove button or the link |

## Behaviour

- Removing a tag happens at once, with an undo in a Flag for 5 seconds.
- Long lists wrap; past two rows, show the first ones and "+ 6 more".

## Accessibility

- A group of tags is a list (`role="list"` or `<ul>`) with a name when the heading is not right above it.
- Text on every accent fill is checked for 4.5:1 in both themes.
