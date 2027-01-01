# Mobile app principles

A grower opens Farama standing in a field, with one hand free, bright sun and poor signal. A buyer opens it next to a truck with people waiting. Every rule here comes from those two moments.

## Who it is for

| Person | What they come to do | Tabs |
| --- | --- | --- |
| Grower | Record picking, see when the buyer collects, see when the money comes | Today, Crops, Payments |
| Buyer | Collect, weigh and sign at the farm, answer a grower, mark a payment | Today, Growers, Deliveries, Payments |
| Person who visits the farms | See if a crop is planted, help a grower record, add a new grower | Today, Growers, Crops |

Each person gets their own Today and their own tabs. Nobody sees a tab they cannot use. Setting up a season, prices and reports stay on the website.

## The rules

### 1. Today shows one job

The green card on Today holds the one thing to do now, with one button. When it is done the card slides away and the next one takes its place. When nothing is left it says "You're done for today" and has no button.

### 2. Answer first, no long lists

A screen opens on the figure the person came for. Under it come two or three lines, then one row that opens the rest. Tables belong on the website.

### 3. Everything important fits without scrolling

Today and every step of a job fit a 390 by 844 screen. The main button is always at the bottom, where a thumb reaches.

### 4. Four taps to record

From Today to a sent picking: Record picking, Next, the photo, Send. Farama fills in the crop, field, day and buyer, because it knows them.

### 5. The camera belongs to the job

It opens by itself at the step that needs a photo. There is no camera tab. A photo can always be skipped, so a broken camera never stops someone working.

### 6. Say "sent" only when it is sent

With no signal, a record is saved on the phone and the screen says "Saved on this phone". Today shows how many are waiting, and they go by themselves when the signal returns. Amounts of money are left out until they can be loaded. They are never shown as 0.

### 7. Questions wait behind the bell

What needs an answer comes first, then news. The number on the bell counts only what is new. The answer is given right there, and saying no asks for a reason on the same screen.

### 8. Say how things stand with a picture and a word

"Paid", "Not planted", "To collect", each with its icon. Never colour alone. Every amount carries N$ and every weight carries kg.

### 9. A record opens from the bottom

Tapping a row opens a panel over the screen, so the person keeps their place. Swipe it down, tap outside it or tap the cross to close.

### 10. People with a plan can reach each other

Once a grower and a buyer have agreed a plan, each has Call and WhatsApp on the other's record. Before that, neither sees the other's number.

### 11. The same words as the website

Today, Growers, Deliveries, Payments. A person who uses both should never have to learn a second name. Screens carry no explanations; if a screen needs one, the screen is wrong.

### 12. It feels like the phone it is on

On an iPhone the tabs float; on Android they run edge to edge and a press leaves a ripple. Letters use the phone's own font, so there is nothing to download.

## Sizes

| What | Size |
| --- | --- |
| Main button | 56 tall, full width |
| Smallest thing to tap | 44 by 44 |
| List row | 64 tall or more |
| Space at the sides | 18 |
| Space between blocks | 14 |
| Today card | Corners 28, space inside 22, title 28 |
| Panel from the bottom | Corners 34 on iPhone and 28 on Android, at most 88% of the screen |
| Screen title | 30, bold, scrolls away with the page |
| Ordinary text | 17, never under 12 |
| Crate count | 92 |

## Movement

Movement shows what just happened. It never makes someone wait.

| When | What moves | How long |
| --- | --- | --- |
| A finger presses a button | It shrinks to 95% | 80 ms, then 250 ms back |
| Android press | A ripple from the finger | 550 ms |
| Changing tab | The highlight slides, the icon hops | 450 and 500 ms |
| A tab opens | Blocks rise into place, 60 ms apart | 500 ms |
| A panel or a job opens | It comes up from the bottom | 450 ms |
| The next step of a job | It comes in from the right | 350 ms |
| A record is saved | The circle pops, then the tick is drawn | 600 and 500 ms |
| A job on Today is done | The card slides off to the right | 450 ms |
| The camera is open | The corners breathe | 1.8 s, over and over |
| Counting crates | A small buzz on phones that have one | 8 ms |

Two curves are used: a springy one, `cubic-bezier(.32,1.35,.5,1)`, for things a finger touches, and a smooth one, `cubic-bezier(.32,.72,0,1)`, for things that travel. When the phone is set to reduce movement, nothing moves.

## Colour on the phone

- Deep green is the Today card only. One on a screen.
- Yellow means picking. It is on the basket, the picking part of the season strip and the Record picking button, and nowhere else.
- Main green is every other main button.
- Amber means it needs a look: not planted, not sent, a weight that is far off.

## Before a screen is finished

- Can someone say what it is for in two seconds?
- Does it fit without scrolling, with the main button in reach?
- Does it work with no signal, and say so truthfully?
- Is everything that can be tapped at least 44 by 44?
- Has it been read in sunlight, on a cheap phone, and in dark?
- Would a grower understand every word?

## What is decided and what is not

The three people, their tabs and the jobs follow the recommended start for Farama: one produce buyer and about ten vegetable growers, from planting to paid. That start is not agreed yet. How people sign in is not agreed either; the first screen shows one way that needs no password. Keep it to the logo, one box and one main button, like the website.
