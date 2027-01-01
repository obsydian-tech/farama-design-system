The deep green menu on the left of the website.

## What to say

- One word where possible: Today, This season, Growers, Deliveries, Payments.

## Do

- Show how many need attention beside the name.
- Mark where the person is in yellow.
- Turn it into a menu button in a phone browser.

## Do not

- Put more than seven places in it.
- Use it in the phone app. That has tabs.

## Parts

1. **Sections**: groups of items. The first has no heading; later ones have a short heading in `--font-heading-xxsmall`.
2. **Selected item**: selected fill, green text and icon, a 4px bar on the left edge.
3. **Count**: a small pill with the number of things waiting for this person.
4. **Footer**: Settings, pinned to the bottom.

## Kinds

| Class | Use |
| --- | --- |
| (default) | 256px (`--layout-sidebar-width`), desktop and tablet |
| `fm-side-navigation--inline` | Rendered in place for docs; skips the phone drawer |

## States

| State | How |
| --- | --- |
| Hover | Neutral subtle hovered fill, text to full strength, 100ms |
| Focus | Ring drawn inside the item |
| Selected | `aria-current="page"`: selected fill, green text and icon, the left bar; the count turns green bold |
| Collapsed | Labels are visually hidden but stay readable by screen readers; each item shows a tooltip on hover and focus (`fm-tooltip--end`) |
| Open on phone | `data-open="true"`: slides in from the left over 300ms with a blanket behind |

## Behaviour

- The selected item follows the route, including child pages: a grower's page keeps Growers selected.
- Counts show only what waits for this person, and hide at 0. Above 99 they show "99+".
- The collapse toggle lives in the top navigation (`panel-left`) on desktop.
- On phone the sidebar is a drawer from the left, opened by the menu button in the top navigation. Choosing an item closes it. Escape and a blanket tap close it.

## Accessibility

- A `<nav aria-label="Main">` with lists of links. The selected link has `aria-current="page"`.
- Counts carry their meaning in an `aria-label` ("3 waiting"), not only a number.
- Collapsed labels use a visually hidden class, never `display: none`, so each link keeps its name.
- On phone the open sidebar is a modal: focus moves to the first item, is trapped, and returns to the menu button on close.
