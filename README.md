# Farama design system

How Farama looks and behaves on a computer, in a phone browser and in the phone app.

## See it

```bash
npx serve .
```

Then open the address it prints. The first page shows every piece, in light and dark. `/website/` is the website you can click through, as a computer or a phone browser shows it. `/phone-app/` is the phone app you can tap through.

## What is here

| Folder | What it holds |
| --- | --- |
| `styles/tokens.css` | Colours, sizes and letters, for light and dark |
| `styles/farama.css` | The look of every piece. All class names start with `fm-` |
| `tokens.json` | The same colours and sizes as data |
| `components/` | One folder for each piece: an example and its rules |
| `website/` | The website to click through. Buyers, growers, and a grower with a link |
| `phone-app/` | The phone app to tap through. Growers, buyers and the people who visit farms |
| `docs/design-rules.md` | Colour, letters, words, icons and movement |
| `docs/web-principles.md` | The rules for the website, on a computer and in a phone browser |
| `docs/mobile-app-principles.md` | The rules for the phone app |
| `fonts/`, `assets/` | Fonts and logos |

## Use it

```html
<link rel="stylesheet" href="styles/tokens.css">
<link rel="stylesheet" href="styles/farama.css">

<button class="fm-button fm-button--primary" type="button">Plan a crop</button>
```

For dark, put `data-theme="dark"` on `<html>`.

## Not built yet

These are styles and examples. The moving parts, such as the calendar, the menus and the panels, still have to be built in React.

Every person, price and amount shown is made up. The screens follow a proposed start, one produce buyer and about ten vegetable growers, which is not agreed yet.

The fonts, Inter and Plus Jakarta Sans, are free under the SIL Open Font License. The icons come from Lucide, which is free under the ISC License.
