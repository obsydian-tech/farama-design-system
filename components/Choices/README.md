Tick boxes for several answers, dots or tiles for one answer, and switches for settings.

## What to say

- Write each choice so it makes sense alone: "Collect at my farm".
- A switch names the thing, not the action: "Weather warnings".

## Do

- Use tiles when a choice needs a sentence of its own.
- Choose the most likely answer first when it is safe.

## Do not

- Use a switch when there is a Save button. A switch works at once.
- Word a tick box as a "not".

## Parts

1. **Box**: 20px, `--radius-small`, 2px `--color-border-input`.
2. **Check**: drawn in `--color-icon-inverse` on `--color-background-brand-bold` when checked; a dash when mixed.
3. **Label**: `--font-body`, to the right, clickable.
4. **Description** (optional): a second line in `--font-body-small`, `--color-text-subtle`.

A group sits in a `fieldset.fm-field` with a `legend.fm-field__label` and a `fm-field__options` list.

## States

| State | How |
| --- | --- |
| Unchecked | Input background, bold input border |
| Hover | `--color-background-input-hovered` |
| Checked | Green fill, white check that springs in over 100ms |
| Focus | 2px green ring, 2px offset, keyboard only |
| Error | `aria-invalid="true"`: danger border, and the Field message below the row |

## Behaviour

- The label and description are part of the hit area. On touch screens each row is at least 44px tall.
- "Select all" is checked when all are chosen, unchecked when none are, and mixed in between. Pressing it when mixed checks all.
- A checkbox never submits or saves on its own. If it should, it is a Toggle.

## Accessibility

- A native `<input type="checkbox">` with `<label for>`; the description sits inside the label and is also in `aria-describedby`.
- Groups use `<fieldset>` and `<legend>`.
- Mixed state uses the native `indeterminate` property, which screen readers announce. Do not add `aria-checked` to a native checkbox.
- The checked state shows as a filled box and a check, not colour alone.
