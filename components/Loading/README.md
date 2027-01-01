Grey shapes where things will be, while they load.

## What to say

- If it takes more than 10 seconds, say "Still loading. Your signal may be weak."

## Do

- Match the shape of what is coming, so nothing jumps.
- Show what was saved on the phone first, then update it.

## Do not

- Cover the whole screen with a spinner.

## Parts

1. **Block**: `--color-skeleton`, with a lighter band (`--color-skeleton-subtle`) sweeping across every 1.6s.
2. **Shape**: matches what will load: a text line, a heading, an avatar circle, a lozenge pill, a field, a button, a card.
3. **Group**: one `fm-skeleton-group` per region, with `role="status"`, `aria-busy="true"` and a hidden label that says what is loading.

## Kinds

| Class | Shape | Use |
| --- | --- | --- |
| `fm-skeleton--text` | 12px line, 4px radius | Body text; end a paragraph with `--text-short` |
| `fm-skeleton--heading` | 20px line, 40% wide | Card and section titles |
| `fm-skeleton--avatar`, `--avatar-small` | 40px or 32px circle | People rows |
| `fm-skeleton--lozenge` | 24px pill | Status column |
| `fm-skeleton--field` | Field height, 12px radius | Forms and config drawers |
| `fm-skeleton--button` | 40px pill | Action rows |
| `fm-skeleton--card` | 160px, 16px radius | Dashboards and summary cards |

Layout helpers: `fm-skeleton-row` (avatar, text, lozenge in a line) and `fm-skeleton-stack` (lines under each other).

## States

| State | How |
| --- | --- |
| Loading | Blocks with the sweep |
| Reduced motion | No sweep; the blocks hold still in `--color-skeleton` |
| Loaded | The group is replaced by the content in one go, with no fade |

## Behaviour

- Show a skeleton only after 300ms, so fast loads never flash.
- Match the real layout: the same number of rows that usually fit, and similar line lengths. Vary widths so it does not look like a barcode.
- Replace the whole group at once. Do not fill in row by row.
- If loading fails, replace the skeleton with a Section message that says what failed and offers "Try again".

## Accessibility

- The group has `role="status"`, `aria-busy="true"` and a hidden `fm-skeleton-group__label`. Blocks are empty spans with no role.
- When content arrives, set `aria-busy="false"` (or replace the element) so screen readers read the result.
- The sweep stops under `prefers-reduced-motion`.
