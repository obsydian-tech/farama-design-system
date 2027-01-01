A round picture or two letters, with the name.

## What to say

- First name and the first letter of the surname in lists: "Selma N."
- Add where they farm when two people could be mixed up.

## Do

- Always show the name beside it.

## Do not

- Use the colour of the circle to mean something.

## Parts

1. **Circle**: the person's photo, or two letters.
2. **Colour**: an accent chosen from the person's ID, so the same person always gets the same colour.
3. **Presence dot** (optional): online or away, only where people chat.
4. **Person** (`fm-person`): avatar + name + one line of meta (where they farm). When the name links to the record it is not underlined, so a list of people stays quiet; the underline shows on hover and focus.

## Sizes

| Class | Size | Use |
| --- | --- | --- |
| `fm-avatar--xsmall` | 20px | Inside lozenges and dense table cells |
| `fm-avatar--small` | 24px | Comments, activity rows |
| (default) | 32px | Tables, lists, the top bar |
| `fm-avatar--large` | 40px | Cards |
| `fm-avatar--xlarge` | 64px | The top of a grower's page |

## States

| State | How |
| --- | --- |
| Photo | `<img>` fills the circle |
| No photo | Initials from first and last name; one initial if only one name |
| Image fails | Falls back to initials, never a broken image |
| Presence | `fm-avatar__presence` (online) or `--away` |

## Behaviour

- Colour is picked by hashing the person's ID into the six accents plus gray, so it is stable everywhere.
- A clickable avatar opens the person's page; give the link the person's name.
- In a group, the last item is a "+N" circle that opens the full list.

## Accessibility

- An avatar next to a visible name is decorative: `aria-hidden="true"` or empty `alt`.
- An avatar alone needs the name as `alt` (photo) or `aria-label` with `role="img"` (initials).
- Initials and accent pairs pass 4.5:1 in both themes.
