Finds growers and crops by name.

## What to say

- The grey text says what it looks through: "Search growers and crops".
- Nothing found: say so and give a next step, "No growers have mangoes. Check the spelling."

## Do

- Search while people type.
- Show recent searches when it opens on a phone.

## Do not

- Show it on a list of fewer than ten.

## Parts

1. **Box**: a Text field (`fm-text-field fm-search`), same heights and states.
2. **Search icon**: Lucide `search`, 16px, in the prefix.
3. **Input**: `type="search"`, with a placeholder that says what can be searched.
4. **Clear button**: `x`, inside the right edge; only shows when there is text.
5. **Spinner** (optional): replaces the clear button while results load.

## Sizes

| Class | Height | Use |
| --- | --- | --- |
| `fm-text-field--small` | 32px | Table toolbars on desktop |
| (default) | 40px | Page-level search, list pages |
| (phone, automatic) | 48px | Every search below 768px |

## States

| State | How |
| --- | --- |
| Empty | Icon and placeholder; no clear button |
| Typing | Clear button appears (CSS shows it when `:placeholder-shown` is false, so the input needs a `placeholder`) |
| Focus | 2px `--color-border-focused` ring inside the border |
| Searching | `aria-busy="true"` on the box: the spinner replaces the clear button; result line says "Searching" |
| Results | The list updates and the result line says how many match |
| No results | Result line says what was searched and what to try |

## Behaviour

- Filter as people type, 250ms after the last key. On a server search, show the spinner only if it takes longer than 300ms.
- Clear empties the box, restores the full list and keeps focus in the box. Escape does the same.
- Keep the query in the page address so back and refresh keep the filtered list.
- For suggestions in a dropdown (pick a person to add), use Select with a filter , not this.

## Accessibility

- Wrap it in `role="search"` (or a `<search>` element). The input keeps a label; use `fm-visually-hidden` on the label when the page heading already names the list.
- `aria-describedby` points to the result line; the result line is `role="status"` so counts are announced without moving focus.
- The clear button is a real button with `aria-label`; the browser's own clear cross is hidden so there is one, consistent control.
- The spinner is `aria-hidden`; "Searching" in the result line is what is announced.
