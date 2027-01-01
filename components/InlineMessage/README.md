One line with an icon, right beside the thing it is about.

## What to say

- One short sentence: "This is later than the plan".

## Do

- Use it under a box or a figure.

## Do not

- Use it for news about the whole page.

## Parts

1. **Icon**: Lucide, 16px, in the appearance's icon colour, aligned to the first line.
2. **Text**: one line where possible, `--font-body-small`, in the appearance's text colour.

## Kinds

| Class | Typical icon | Use | Never |
| --- | --- | --- | --- |
| (default) information | `info` | A hint or who can see something | For anything that blocks saving |
| `fm-inline-message--warning` | `triangle-alert`, `clock` | Something needs attention soon: "Due in 2 days" | As a field validation error |
| `fm-inline-message--error` | `circle-alert`, `clock-alert` | A field error or something overdue | Without saying how to fix it |

## Sizes

| Class | Use |
| --- | --- |
| (default) | A block on its own line, under a value or a section. Under a field, the field's own error line (`fm-field__error`, see Field) is this message with the same look; use that, so a field has one error pattern |
| `fm-inline-message--inline` | Inside a row or a line of text, sitting on the text's middle |

## States

| State | How |
| --- | --- |
| Shown | Appears where the cause is; for fields, after the person leaves the field or presses save |
| Cleared | Goes as soon as the value is fixed; no "fixed" message |

## Behaviour

- A field shows one message at a time: the error if there is one, otherwise the hint.
- Validation runs when the person leaves the field or presses save, never on every keystroke.
- An overdue or due-soon line is always words plus icon.

## Accessibility

- Link a field message with `aria-describedby` on the field, and set `aria-invalid="true"` on the field when it is an error.
- For an error that appears after save, the form's error summary or a Flag announces it; the inline message itself needs no live region.
- Text colours pass 4.5:1 on surface and raised surface in both themes; the icon passes 3:1.
