A small number: how many, or how many are new.

## What to say

- Say what is counted in hidden words: "4 growers waiting".

## Do

- Use the green one for new and the red one for late.

## Do not

- Show 0.
- Use it for an amount of money or a weight.

## Parts

1. **Bubble**: pill, 20px tall, at least 20px wide, `--font-heading-xxsmall` with tabular figures.
2. **Number**: up to two digits; 100 and more shows "99+".
3. **Hidden label** (optional): `fm-badge__label`, read by screen readers only, says what is counted.
4. **Anchor** (optional): `fm-badge-anchor` places the badge on the corner of an icon button, with a ring in the page colour.

## Kinds

| Class | Use | Never |
| --- | --- | --- |
| `fm-badge--primary` | New or unread things the person should open | On every nav item at once |
| `fm-badge--subtle` | Counts inside filters and tab labels where weight would compete | For anything new |
| `fm-badge--dot` | "Something new" on an icon only, with the meaning in the button's label | As a status or a count |

## States

| State | How |
| --- | --- |
| Static | A badge is not interactive; the link or button it sits in is |
| Inside a selected tab or nav item | A primary badge turns neutral-bold so it does not vanish into the selected fill |
| Zero | Hidden. A zero never shows, except in a filter where "0" is the answer. |
| Over 99 | "99+"; the hidden label gives the real number |

## Behaviour

- The count updates live when the list changes; it does not animate or bounce.
- Opening the list it counts clears "new" counts (primary, dot); totals (neutral) stay.
- Do not add up counts from different places into one badge on a parent item.
