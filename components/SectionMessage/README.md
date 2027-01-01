A message inside a page about something that needs attention.

## What to say

- Title: what happened. Line under it: what it means. Button: what to do.
- "Johannes K. has not planted their 4,000 kg of cabbage", then "Call Johannes".

## Do

- Put it above the numbers when a person has to act.
- Show one at a time, the most urgent first.

## Do not

- Blame anyone.
- Use red for something that can wait.

## Parts

1. **Container**: 16px radius (`--radius-large`), a subtle tint, 16px padding, no shadow.
2. **Icon**: Lucide, 20px, top left, in the appearance's icon colour.
3. **Title**: one line that says the situation, `--font-heading-xsmall`.
4. **Body** (optional): one or two sentences with the detail and the reason.
5. **Actions** (optional): at most two, small default button and a link button.
6. **Dismiss** (optional): small subtle icon button, top right, only for messages that are safe to hide.

## Kinds

| Class | Icon | Use | Never |
| --- | --- | --- | --- |
| (default) information | `info` | Context or a next step that is not urgent | For something that blocks work |
| `fm-section-message--danger` | `circle-alert` | Something is blocked or failed and needs a fix | For a single field (use Inline message) |

## States

| State | How |
| --- | --- |
| Shown | In the flow of the page; never floats |
| Dismissed | Only if it has a dismiss button. The message goes and does not come back for that person until the cause changes |
| Working action | The action button goes to its working state; the message updates or goes when the action lands |

## Behaviour

- Place it at the top of the section it is about, below the section heading.
- At most one per section. If several things need attention, list them in one message.
- Danger and warning messages are not dismissible while the problem stands.
- On phone the action buttons stretch to share the row.

## Accessibility

- Use `role="region"` with `aria-labelledby` pointing at the title for messages present on load.
- A danger message that appears after an action uses `role="alert"`; a success one uses `role="status"`.
- The title is a real heading at the right level for the page (often `h3`).
- Status is icon, title and colour together, never colour alone.
- The dismiss button has `aria-label="Dismiss"`; after dismiss, focus moves to the section heading.
