A small message in the corner that says what just happened.

## What to say

- Say what was done: "Plan sent to Hilma".
- When it failed, say what is safe: "Your changes are still here."

## Do

- Offer Undo when something was removed.
- Keep a failure on screen until it is closed.

## Do not

- Put something in it that the person must read.

## Parts

1. **Group**: fixed, bottom left on desktop (24px from the edges), full width at the bottom on phone. Newest flag at the bottom, at most 3 shown.
2. **Container**: overlay surface, `--radius-large`, overlay shadow, 400px wide at most.
3. **Icon**: Lucide, 20px, in the appearance's icon colour.
4. **Title**: what happened, `--font-heading-xsmall`.
5. **Body** (optional): one sentence on what happens next.
6. **Actions** (optional): one or two link buttons, usually "Undo" or "Try again".
7. **Dismiss**: small subtle icon button.
8. **Timer** (success only): a hairline that empties while the flag counts down.

## Kinds

| Class | Icon | Role | Use |
| --- | --- | --- | --- |
| `fm-flag--warning` | `triangle-alert` | `status` | It worked, with a catch the person should check |
| `fm-flag--error` | `circle-alert` | `alert` | It failed. Says why and offers "Try again" |

## States

| State | How |
| --- | --- |
| Entering | Slides up 8px and fades in over 200ms. Under reduced motion it only fades |
| Counting down | Success only: 8s, shown by the timer line. Hover or keyboard focus pauses it |
| Waiting | Every other flag stays until dismissed or until its action runs |
| Leaving | Fades out over 100ms; the flags above move down |

## Behaviour

- Undo runs at once and replaces the flag with a short "Undone" information flag. The original action waits on the server until the flag goes, so undo never needs a second request.
- Show at most 3. A fourth pushes the oldest out (if it is success) or collapses into "2 more" (if not).
- Flags sit above dialogs and drawers (`--layer-flag`), so a save inside a drawer can confirm.
- On phone the group spans the width with 16px gutters and sits above the safe area.

## Accessibility

- The group is a plain `<div>` and each flag a `<div>` with `role="status"` (polite), or `role="alert"` for errors. Not a list: a list item cannot also be a status, and screen readers would lose the announcement.
- Never move focus to a flag. The live region announces it; the person can reach it with Tab from the end of the page or with F6.
- The countdown pauses on hover and focus (WCAG 2.2.1), and an error never times out.
- The dismiss button has `aria-label="Dismiss"`. After dismiss, focus returns to where it was before the person entered the flag.
