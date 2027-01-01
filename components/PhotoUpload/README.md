Adds a photo or a file.

## What to say

- Say why it is made smaller: "to save your data".
- Say what went wrong in plain words: "This file is too big. Take the photo again."

## Do

- Open the camera first on a phone.
- Make photos smaller before they are sent. Data costs growers money.
- Keep the photo on the phone until it has been sent.

## Do not

- Make a photo a must. A broken camera should never stop a record.

## Parts

1. **Drop zone**: 2px dashed `--color-border-bold`, `--radius-large`, `--elevation-surface-raised`.
2. **Hint**: accepted types and size in words: "PDF, JPG or PNG, up to 5 MB".
3. **Choose button**: a `<label class="fm-button">` for the hidden file input.
4. **File row**: file icon, name, size, status, actions (cancel, remove, try again), and a small Progress bar while uploading.

## States

| State | How |
| --- | --- |
| Empty | Dashed border, icon, title, hint, button |
| Hover | `--elevation-surface-raised-hovered` |
| Dragging over | `fm-file-upload--dragover`: solid `--color-border-selected`, `--color-background-selected`, title "Drop to upload" |
| Focus | 2px green ring around the whole zone when the input has keyboard focus |
| Invalid | `fm-file-upload--invalid`: danger border, and a Field error that names the file and the fix |
| Disabled | `fm-file-upload--disabled`; the hint says why |
| File uploading | Small Progress bar, "Uploading, 64%", a cancel button |
| File uploaded | `circle-check` and "Uploaded" in success colours |
| File failed | `fm-file--error`: danger tint, `circle-alert` and the reason, "Try again" and remove |

## Behaviour

- Check type and size in the browser before uploading, and again on the server. Reject at once with a reason; never upload 12 MB to say no.
- Upload as soon as a file is chosen. The form's own save button does not wait for a second "Upload" press.

## Accessibility

- The real `<input type="file">` stays in the page, visually hidden, with `aria-labelledby` (the field label) and `aria-describedby` (hint and error).
- The visible button is its `<label>`, so keyboard and screen reader users never need to drag.
- Progress uses a native `<progress>` with a label; announce "Uploaded" or the error in a polite live region once per file.
- Status is an icon and words, never a coloured border alone.
