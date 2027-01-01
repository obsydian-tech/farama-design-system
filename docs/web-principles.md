# Web principles

The website is one website. On a computer it has wide lines and tables. In a phone browser the same pages change shape to fit. Nobody builds a second website for phones.

To try it, open WebTryIt and switch between "Computer" and "Phone browser".

## Who uses it, and where

| Person | On a computer | In a phone browser | In the phone app |
| --- | --- | --- | --- |
| Buyer | Plans the season, sets prices, checks payments | Answers a grower, looks something up while away | Collects at the farm, weighs and signs |
| Grower | Possible, but not expected | Opens a link from a message, answers, sees what is owed | Records picking, with or without signal |
| Person who visits the farms | Not needed | Not needed | Records visits |

If someone does a thing every day, outside, or without signal, it belongs in the phone app. If they compare many growers or type a lot, it belongs on a computer. The phone browser is for a quick look and a quick answer.

## The rules

### 1. Start with what needs you

Today reads like a diary: what waits for you, then tomorrow, then the days after, then what already happened. There are no totals on it. When nothing needs the person, Today says so.

See DesktopToday and DayList.

### 2. One main button on each page

It sits at the top right on a computer. In a phone browser it sits under the title, as wide as the screen when it is alone. Every other button is quieter. Yellow is used only for picking.

### 3. Open things beside the page, not instead of it

On a computer, a form opens in a panel from the right, so the table stays in view. In a phone browser, the same form comes up from the bottom. Closing it always returns the person to the same place on the page.

A small box in the middle is only for "are you sure", such as marking money as paid.

See DesktopPlanCrop and DesktopPayments.

### 4. Tables become lines on a phone

A table is never squeezed or dragged sideways. Each row becomes one line: the name and the amount on top, the details and the state below, then the button.

Choose what each column becomes when you design the table. A column that does not help on a phone is left out there, and the person finds it by opening the row.

See DesktopPayments beside PhoneBrowserBuyer.

### 5. The places are words across the top

Five places for a buyer, three for a grower. They are plain words with no icons. The place you are in is bold with a thick green line under it. Settings and signing out are in the account menu.

In a phone browser the same words sit in a row under the logo. Nothing is hidden behind a menu button. If a small phone cannot fit them, the row moves sideways and the place you are in is always in view.

Only Today carries a number, and only for things that wait for an answer.

See TopNavigation.

### 6. A link opens the answer, not a sign-in page

A grower who gets a link sees who is asking, how much, the price and the dates, and can answer there. They are not asked to install anything. "See my farm" comes after the answer.

See PhoneBrowser.

### 7. Ask only for what is needed

Labels sit above the box and stay there while typing. Say what is wrong under the box it belongs to, in words that say how to fix it. Move the person to the first one. Keep everything they typed.

Write "optional" beside what can be skipped. Do not use stars.

### 8. Say when it did not save

The website can show what it last loaded when the connection drops, but it cannot save. Say that at the top of the page. If someone presses a button, say "Not saved" and keep what they typed. Only the phone app keeps work and sends it later.

See DesktopStates.

### 9. An empty page says how to start

Never show an empty table. Say what will appear here and give the one button that starts it.

### 10. Show the shape while it loads

Show grey blocks where the content will be, in the same sizes, so nothing jumps. If it takes longer than about ten seconds, say so and offer to try again.

### 11. Signing in is one small card

The logo, a card, one box and one main button, near the top of a plain page. Nothing else: no picture, no slogan, no split screen. The person came to work, not to be sold to. It looks the same on a phone.

See DesktopSignIn.

### 12. Draw the season, do not list it

The season page is a planting calendar: one row for each crop, months across the top, and one line for today through all of them. The figures are one sentence under the title.

See PlantingCalendar.

### 13. Lines and space, not boxes

A page is a title, a line, and what is on it. White boxes are only for things that open over the page, a paper such as a slip, and the sign-in card. No rows of number boxes, no circles with initials, no coloured bar down the side. Those are what make new websites look alike.

## Sizes

| | Computer | Small computer or tablet | Phone browser |
| --- | --- | --- | --- |
| Width of the page | Over 1100 | 761 to 1100 | 760 and under |
| Places | In the top line, 68 tall | In the top line, closer together | In a row under the logo |
| Space at the sides | 32 | 20 | 16 |
| Names beside the planting calendar | 200 wide | 150 wide | Above each bar |
| Side column | 320 wide | Moves below | Moves below |
| Tables | Columns | Columns | Lines |
| Forms open | From the right, 480 wide | From the right, 480 wide | From the bottom |
| Buttons | 40 high, 32 in a table | 40 high, 32 in a table | 44 or higher |
| Text in boxes | 14 | 14 | 16, so the phone does not zoom in |
| Page title | 32 | 32 | 28 |

The content stops growing at 1240 wide. Lines of reading text stop at about 70 letters.

## Movement

| What | How | How long |
| --- | --- | --- |
| A page opens | Each part fades in and rises by 10 | 260 ms, 40 ms apart |
| A form opens on a computer | Slides in from the right | 320 ms |
| A form opens in a phone browser | Comes up from the bottom | 320 ms |
| A small list or message opens | Fades in and rises by 10 | 200 ms |
| Anything closes | The way it came, a little faster | 220 ms |

Saving and changing tabs do not replay the page. With "reduce movement" switched on, nothing slides.

## Keyboard

- Tab moves in the order you read. The ring is always visible.
- An open form keeps the keyboard inside it. Escape closes it and returns to the button that opened it.
- Enter sends a form.
- When a page changes, a screen reader hears the new title.

## Cheap and quick to load

Many people pay for data. Each page should open with as little as possible.

- Two free fonts, kept on Farama's own address. The phone app needs none.
- Icons are drawn in the page, not downloaded as pictures.
- No video, no moving backgrounds, and no picture that only decorates.
- Photos are made small before they are sent.

## Before a page is finished

- It works at 1440, 1024, 390 and 360 wide, and nothing runs off the side.
- It has been seen in light and dark.
- It has been seen on the first day, while loading, and with no connection.
- It has one main button.
- Every step can be done with only a keyboard.
- Every table says what each column becomes on a phone.
- Every message says what happened and what to do next.
- Someone has clicked through the whole task, not only looked at the pictures.

## What is decided and what is not

These are recommendations for Farama's owner to agree. Still open: how people sign in, whether growers need the website at all beyond links, and the first season's crops. All people, prices and amounts are made up. The pages have been checked in a computer's browser at phone size, but not yet on a real phone or with real growers.
