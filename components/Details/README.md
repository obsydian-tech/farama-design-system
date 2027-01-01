Facts in pairs: a name and its value.

## What to say

- Names as people say them: "How much", "We pay", "Plant by".
- Nothing there: "Not filled in".

## Do

- Put the figure people look for first.

## Do not

- Use it for more than about eight pairs without headings.

## Parts

1. **Term** (`dt`): the label, subtle text.
2. **Detail** (`dd`): the value.

## Kinds

| Class | Use | Never |
| --- | --- | --- |
| `fm-dl` | Two columns on desktop; stacks under 480px | More than about 12 pairs in one list; split into sections |
| `fm-dl--stacked` | Narrow panels and drawers | Wide pages |

## States

| State | How |
| --- | --- |
| Not set | `fm-dl__notset`: "Not set", never blank, never 0 |

## Behaviour

- Editing happens in a Drawer or inline edit, never in the list itself.

## Accessibility

- Real `<dl>`, `<dt>`, `<dd>`.
