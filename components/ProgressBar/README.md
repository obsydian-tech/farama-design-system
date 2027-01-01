Shows how much of a planned amount is done.

## What to say

- Give both figures: "480 of 3,000 kg". A percentage alone means little.

## Do

- Say what was expected by now when it is behind.

## Do not

- Use it for waiting. Use Loading for that.

## Parts

1. **Label**: what is measured, `--font-label`.
2. **Value**: the count in words, `--font-body-small`: "3 of 5 received". Never a bare percentage.
3. **Track**: 8px pill in `--color-background-neutral`.
4. **Fill**: the done part, green by default.
5. **Help line** (optional): an icon and words for the state: "1 day late", "Done 29 December".

## Kinds

| Class | Use | Never |
| --- | --- | --- |
| `fm-progress-bar` | Progress that is going fine | For a status that needs action |
| `fm-progress-bar--success` | Complete. Pair with `circle-check` and "Done 29 December". | Before it is 100% |

## Sizes

| Class | Height | Use |
| --- | --- | --- |
| `fm-progress-bar__track--small` | 4px | Inside table rows and file upload rows |

## States

| State | How |
| --- | --- |
| In progress | Fill grows over 300ms when the value changes; no animation under reduced motion |
| Complete | Success fill, `circle-check` and the date in the help line |
| Behind | Danger or warning fill, plus the icon and the words |
| Unknown total | Not a progress bar. Use Spinner, or Skeleton for loading content. |

## Accessibility

- Use the native `<progress value max>`; it has the progressbar role. Name it with `aria-labelledby` (the label) and describe it with `aria-describedby` (the value in words).
- Colour is never the only signal: warning, danger and success all carry an icon and words.
