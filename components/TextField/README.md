A box for one line of typing, with its label always showing above.

## What to say

- Label: what it is, such as "Price a kilogram". No colon.
- Help: one line that says what a good answer is.
- Error: how to fix it, such as "That is more than this field can grow. Check the zeros."

## Do

- Put N$ before a price and kg after a weight.
- Open the number keypad for numbers.
- Fill in what Farama already knows.

## Do not

- Use grey text inside the box as the label.
- Clear what was typed when there is a mistake.

## Parts

1. **Box**: 40px tall on desktop, 48px on phone, `--radius-medium`, 1px `--color-border-input`, `--color-background-input`.
2. **Value**: `--font-body` (16px on phone so iOS does not zoom), placeholder in `--color-text-subtlest`.
3. **Prefix** (optional): a currency symbol or an icon before the value, in `--color-text-subtlest`.
4. **Suffix** (optional): a unit after the value: "kg", "crates".
5. **Action** (optional): one icon button inside the right edge: reveal, clear or open a calendar. 32px, with a 44px hit area on touch.

Put `fm-text-field` straight on the `<input>` when there is nothing else in the box. With a prefix, suffix or action, put it on a wrapper and the input gets `fm-text-field__input`.

## Kinds

| Class | Use | Never |
| --- | --- | --- |
| `fm-text-field` | Any single-line text | For more than one line (use Textarea) |

## Sizes

| Class | Height | Use |
| --- | --- | --- |
| `fm-text-field--small` | 32px | Filters inside dense desktop tables only |
| (default) | 40px | Desktop forms and drawers |
| (phone, automatic) | 48px | Every field below 768px, small included |
| `fm-text-field--fit` | content | Short values beside text, such as a notice period in days |

## States

| State | How |
| --- | --- |
| Hover | Background moves to `--color-background-input-hovered` |
| Focus | 2px `--color-border-focused` ring drawn inside the border, so the layout never moves |
| Error | `aria-invalid="true"`: 2px `--color-border-danger`, and the Field shows the message with `circle-alert` |
| Read only | `--elevation-surface-sunken` and a light border; the value can be selected and copied |

## Behaviour

- Never block typing; validate on blur and on submit.

## Accessibility

- Label with `<label for>`; help and error ids in `aria-describedby`.
- `inputmode="numeric"` or `"decimal"` on number-like fields so phones show the right keypad; `autocomplete` on names, email and phone.
- Error border is 2px and comes with an icon and text, never colour alone.
