The bar at the top of the website: search, notifications and the person's account.

## What to say

- Say what search covers: "Search growers and crops".

## Do

- Keep it on screen while the page moves.
- Show the name of the farm or business being worked in.

## Do not

- Put page buttons in it.

## Parts

1. **Bar**: 56px (`--layout-topbar-height`), raised surface, a 1px border below, sticky at the top.
2. **Menu button** (phone): `menu`, opens the side navigation as a drawer.
3. **Search**: a pill field, up to 480px, `search` icon, placeholder that names what it finds, a `/` shortcut hint. On phone it shrinks to an icon button that opens full-screen search.
4. **Notifications**: `bell` icon button with a count badge; opens the notification list in a Popup.
5. **Account**: the person's initials in a 32px circle; opens the avatar Dropdown menu.

## Kinds

| Class | Use |
| --- | --- |
| (default) | Desktop and tablet |
| `fm-top-navigation--compact` | The phone layout, applied by the phone breakpoint on its own; the class forces it in narrow containers |
| `fm-top-navigation--inline` | Rendered in place for docs; not sticky |

## States

| State | How |
| --- | --- |
| Search focused | Green 2px border on the pill |
| Unread notifications | Green badge with the count, ringed in the bar colour. Hidden at 0; "9+" above 9 |
| Notifications open | Bell button pressed (`aria-pressed`), Popup below aligned to its end |
| Scrolled | The bar stays; its border separates it from content |

## Behaviour

- `/` focuses search from anywhere outside a field. Escape clears and leaves search.
- On phone, every icon button is 44px; search opens a full-screen search view.
- The bar never holds page actions; those belong in the Page header.

## Accessibility

- A `<header>` landmark; search is a labelled `input type="search"`.
- Icon buttons have `aria-label`; the count badge is `aria-hidden` because the label carries it.
- The notification and account buttons have `aria-haspopup` and `aria-expanded`. Popups close on Escape and return focus to their button.
- The menu button has `aria-expanded` and `aria-controls` pointing at the side navigation.
- New notifications are announced politely, at most once a minute, through a hidden `role="status"` region.
