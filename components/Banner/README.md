One line across the top of every page, about Farama itself.

## What to say

- Say what still works: "You can read, but not save."

## Do

- Take it away as soon as the problem is over.

## Do not

- Use it to advertise.
- Show two at once.

## Parts

1. **Container**: full width, at least 48px tall, a bold fill.
2. **Icon**: Lucide, 20px, before the text. `triangle-alert` for warning, `circle-alert` for error, `info` for announcement.
3. **Text**: one sentence, `--font-body-strong`, centred on desktop, left aligned on phone.
4. **Link** (optional): inline, underlined, takes the text colour. It goes to the place where the problem is fixed.
5. **Dismiss** (announcement only): a 32px round icon button with a 44px hit area on touch.

## States

| State | How |
| --- | --- |
| Shown | Pushes the page down; it never covers content |
| Dismissed | Announcement only. The dismiss button removes it and the choice is remembered per person |
| Resolved | Warning and error banners disappear on their own once the cause is fixed, and a success Flag says so |

## Behaviour

- One banner at a time. If two apply, show the error and queue the warning.
- Warning and error banners cannot be dismissed: they go when the problem goes.
- The banner sits above the top navigation and scrolls away with the page; it does not stick.
- On phone the text wraps and aligns left; the dismiss button stays top right.

## Accessibility

- Warning and error: `role="alert"` only when the banner appears after the page loads; on first render use `role="region"` with an `aria-label`, so screen readers don't interrupt.
- Announcement: `role="region"` and `aria-label="Announcement"`.
- The dismiss button has `aria-label="Dismiss announcement"`; after dismiss, focus moves to the top navigation's first control.
