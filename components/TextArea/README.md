A box for a few sentences, such as a note to a grower.

## What to say

- Say who will read it: "They see this with the plan".
- Give an example in grey: "Bunches of 500 g, please."

## Do

- Let it grow as people type.
- Offer ready answers to tap first. Many growers would rather tap than type.

## Do not

- Ask for a note when a choice would do.

## Parts

1. **Box**: at least 96px tall, `--radius-medium`, 1px `--color-border-input`, `--color-background-input`, resizes vertically.
2. **Value**: `--font-body`, 16px on phone.
3. **Footer** (optional, from Field): help text on the left, a character count on the right.

## Sizes

| Class | Min height | Use |
| --- | --- | --- |
| (default) | 96px | Notes, reasons, short answers |
| `fm-textarea--auto` | grows with content, up to 384px | Comment boxes and chat inputs, where the browser supports `field-sizing` |

## States

| State | How |
| --- | --- |
| Hover | `--color-background-input-hovered` |
| Focus | 2px `--color-border-focused` ring inside the border |
| Error | `aria-invalid="true"`: 2px `--color-border-danger`, and the Field shows the message |
| Over the limit | The count turns `--color-text-danger` (`fm-field__count--over`) and an error says by how much |
| Read only | Sunken background; used to show an earlier value beside its correction |

## Behaviour

- Show a count only when there is a real limit, and only from 80% of it. Count characters, not words.
- Let people type past the limit and say how far over they are. Never cut off what they typed.
- The box grows on drag (desktop) or with content (`--auto`); it never shrinks below its minimum.
- Enter makes a new line. Never submit a form from a textarea on Enter.

## Accessibility

- `<label for>` and `aria-describedby` with the error, help and count ids.
- Do not make the count a live region on every key press; it is read when focus returns or with the description.
- Keep `maxlength` off when you want to show "over the limit"; with `maxlength` the browser blocks typing silently.
