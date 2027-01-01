The steps from a plan to a payment, and where things are now.

## What to say

- Use the same five: Agreed, Planted, Picking, Collected, Paid.
- Give the day under each step that is done.

## Do

- Show what is holding up a step that is stuck.

## Do not

- Use it for one crop with picking over many weeks. Use the Season strip.

## Parts

1. **List**: an ordered list, one equal column per step on desktop.
2. **Line**: 2px between markers; green after a done step, `--color-border` after the rest.
3. **Label**: the step name, `--font-label`; bold when current.
4. **State text**: hidden words read before the label: "Done:", "Current step:", "Not started:".

Below 768px the tracker stacks vertically: markers on the left, the line runs down, text beside each marker.

## Kinds

| Class | Use | Never |
| --- | --- | --- |
| `fm-progress-tracker` | 3 to 7 steps across a page or card | For more than 7 steps; group them |

## States

| Step class | Marker | Meaning |
| --- | --- | --- |
| (none) | Number, bold border | Not started |
| `fm-progress-tracker__step--current` + `aria-current="step"` | Number, green ring and tint, bold label | Where they are now |
| `fm-progress-tracker__step--done` | Green with `check` | A person finished it |
| `fm-progress-tracker__step--blocked` | Danger ring with `circle-alert`, meta in danger text | Stuck until someone acts; meta says what to do |

Done uses green, not green, so success green stays free for results like "Matches" and a page of done steps does not shout.

## Behaviour

- Steps are in order and the tracker only shows state; it does not navigate by default.
- In a multi-page form, done steps may be links back (`a.fm-progress-tracker__link` around the marker and body). Upcoming steps are never links.
- Meta lines update with time: "Due in 2 days", "Due today", "1 day late".
- When a step is blocked, every later step stays upcoming, and the meta line says the one thing to do next.
- Labels wrap to two lines on desktop; keep them short so the columns stay even.

## Accessibility

- The current or blocked step has `aria-current="step"`.
- Each label starts with hidden state words (`fm-progress-tracker__state`), so the state is read, not just seen. Markers are `aria-hidden`.
- Done, current and blocked differ by icon, ring and weight, not colour alone.
