A white box that holds one thing.

## What to say

- Title: the name of the thing. Line under it: the fact that tells it apart.

## Do

- Keep to one main action in a card.
- Use a border, not a shadow.

## Do not

- Put a card inside a card.
- Put website pages in cards. Use a heading and a line.
- Put everything in cards. A table is often easier to read.

## Parts

1. **Container**: raised surface, 1px border, 16px radius, 24px padding.
2. **Header** (optional): icon tile or avatar, title, subtitle, and `fm-card__aside` at the end, top right: one lozenge, one action (usually an icon button with a menu), or a lozenge then an action.
3. **Body**: content.
4. **Footer** (optional): actions or meta, separated by a border.

## Kinds

| Class | Use | Never |
| --- | --- | --- |
| `fm-card` | A standalone object on the page | Inside another card |
| `fm-card--compact` | Dense lists of cards, sidebar panels | For the main object of a page |
| `fm-card--sunken` | A quiet group inside a raised area, such as a settings block in a drawer | On the page (it disappears) |
| `fm-card--overlay` | Something that floats: a proposal shown over a list | Static page content |
| `fm-card--interactive` | The whole card opens something | When the card also holds other buttons; then only the title is a link |
| `fm-card-grid` | Responsive grid, 280px minimum columns | Fewer than 2 cards |

## States

| State | How |
| --- | --- |
| Hover (interactive) | Raised-hovered background and bold border |
| Pressed (interactive) | Raised-pressed background |
| Selected | 2px green border and selected wash |
| Loading | Use Skeleton shapes inside the same card |

## Behaviour

- An interactive card is one link (`<a class="fm-card fm-card--interactive">`); nested buttons are not allowed in it.
- Card heights follow content; in a grid, cards in a row stretch to the tallest.
- On phone, cards go full width with 16px padding (use `--compact`).

## Accessibility

- Give the card a heading element for its title so screen-reader users can jump between cards.
- An interactive card's accessible name is its title; keep extra text short.
- Selected cards in a choice group are radio inputs styled as cards, with `aria-checked`.
