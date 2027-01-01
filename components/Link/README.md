Goes to another page or opens a file.

## What to say

- Link the words that name the place: "Selma N.", "See earlier seasons".
- Never "click here".

## Do

- Use it for names in tables and sentences.
- Keep the underline inside a sentence.

## Do not

- Use a link to save, send or remove something.

## Parts

1. **Text**: the words that say where it goes, in `--color-link`, underlined.
2. **External icon** (external links only): `external-link` after the last word, sized to the text, and hidden text "(opens in a new tab)".

## Kinds

| Class | Use | Never |
| --- | --- | --- |
| `fm-link--subtle` | Names and dates in a "Last changed by" line, footers | As the only way to reach something important |

A link that looks like a button is `<a class="fm-button">` (see Button). Use it only for a main call to action that navigates, such as "Get started" on an empty state.

## States

| State | How |
| --- | --- |
| Default | `--color-link`, 1px underline 2px below the text |
| Hover | Underline thickens to 2px (standalone: the underline appears) |
| Pressed | `--color-link-pressed` |
| Focus | 2px green ring, 2px offset, keyboard focus only (from base.css) |
| Visited | `--color-link-visited`, only with `fm-link--visited` |
| Current page | `aria-current="page"`: text colour, semibold, no underline |

There is no disabled link. If the place is not available, show plain text and say why, or remove the link.

## Behaviour

- Never put a link on a whole sentence. Link the words that name the destination.

## Accessibility

- Inline links stay underlined, so they never rely on colour alone (WCAG 1.4.1).
- External links carry `<span class="fm-visually-hidden"> (opens in a new tab)</span>` and `rel="noopener"`. The icon is `aria-hidden`.
- `--color-link` and `--color-link-pressed` reach 4.5:1 on every surface in both themes. `--color-link-visited` is not in the contrast test yet; add it before using `fm-link--visited` widely.
- Standalone links get a 44px hit area on touch screens.
