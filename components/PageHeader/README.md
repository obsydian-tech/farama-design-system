The name of the page, one line about it, and its main button.

## What to say

- Name the thing, not the system: "Tomatoes, top field".
- The line under it says what the page is for.

## Do

- Put the one main button at the right.
- Show how the crop stands beside its name.

## Do not

- Put more than three buttons here. Use a Menu for the rest.

## Parts

1. **Breadcrumbs** (optional): the Breadcrumbs component, ending at the parent.
2. **Title**: the page or the record's name, `--font-heading-xlarge`; 24px on phone.
3. **Actions** (optional): at most one primary, one or two default buttons, then `ellipsis` for the rest. Aligned to the end of the title row.
4. **Tabs** (optional): the Tabs component, as the last row.

## States

| State | How |
| --- | --- |
| Loading | Title and meta show as skeleton lines in their final size; actions are hidden until the record loads |
| Long title | Wraps; never truncates |

## Behaviour

- One page header per page, at the top of the content area, below the top navigation.
- Actions wrap below the title when there is no room. On phone they take the full width with the primary stretched at 48px, and secondary actions move into the more menu.
- The header scrolls away with the page; tabs do not stick.

## Accessibility

- A `<header>` with the title as the page's only `<h1>`.
- The breadcrumbs `<nav>` comes before the title in the source order.
- Meta icons are decorative; the words carry the meaning.
