How boxes and choices are put together to ask for something.

## What to say

- Name each part of a long form: "The crop", "When".
- The button at the end says what happens: "Send to Hilma".

## Do

- Ask for as little as possible. Fill in what Farama knows.
- Put the two boxes that belong together on one line on a computer.
- Say at the top what needs fixing, with a link to each.

## Do not

- Use more than one column on a phone.
- Mark every box as needed. Mark the few that are not with "optional".

## Parts

1. **Form**: `fm-form`, a column with 24px between blocks, at most 720px wide (`fm-form--wide` removes the cap).
2. **Note** (optional): `fm-form__note`, one line at the top that says how required fields are marked.
3. **Error summary** (after a failed submit): a danger Section message with `fm-form-error-summary`, listing each problem as a link to its field.
4. **Section**: `fm-form-section`, a `<fieldset>` with its title on the `<legend>` (`fm-form-section__title`, `--font-heading-small`) and an optional `fm-form-section__description`. Sections after the first have a 1px top border.
5. **Row**: `fm-form-row`, one column on phone and two from 768px. `fm-form-row__full` makes a field span both columns.
6. **Footer**: `fm-form__footer`, sticky at the bottom of the scrolling area, with the actions on the right and an optional save status on the left.

## Kinds

| Class | Use | Never |
| --- | --- | --- |
| `fm-form` | Every form | Without a label: give the form `aria-labelledby` its page title |
| `fm-form-row` | Pairs that belong together: first name and surname, start and end date | For three or more columns, or to pair unrelated fields |
| `fm-form__footer` | Forms longer than one screen, and every form in a drawer | Twice in one form |
| `fm-form--raised` | Forms on a card or in a drawer, so the sticky footer matches the raised surface | On the cream page |
| `fm-form-error-summary` | After a submit with errors in a form of more than 3 fields | Before the person has pressed submit |

## States

| State | How |
| --- | --- |
| Default | Sections, rows and footer as above |
| Saving | The submit Button goes to its working state; the other footer buttons stay as they are but do nothing until it lands |
| Draft saved | `fm-form__status` shows `check` and "Draft saved 14:30" |
| Errors after submit | The error summary appears at the top and takes focus; each field in error shows its own message |
| Server error | The error summary shows one line saying what failed and what to do; nothing the person typed is cleared |

## Behaviour

- Validate a field when the person leaves it (see Field). Do not show the summary until they press submit.
- On submit with errors: show every field error, then show the summary at the top, scroll to it and move focus to it (`tabindex="-1"`). Each link moves focus to its field. The summary updates as errors are fixed, and goes away when there are none.
- In a short form (3 fields or fewer), skip the summary and move focus to the first field in error.
- The footer sticks to the bottom of whatever scrolls: the page, or the drawer body. Controls scroll into view clear of it and of the top bar.
- Rows stack below 768px. The order in the HTML is the reading order on phone, so put the left field first.
- Long forms save a draft as the person goes, and the footer says when it last saved. Leaving with unsaved changes asks first.
- Never disable the submit button to show the form is incomplete; let the press show what is missing.

## Accessibility

- Use `<form>` with an accessible name. Group sections with `<fieldset>` and `<legend>`; put a section description in the fieldset's `aria-describedby`.
- The error summary is `role="alert"`, has a heading, and its links point at the field ids (`href="#field-id"`), so they work without script.
- Focus moves to the summary on a failed submit so screen reader users hear what to fix, then they can tab through the links.
- The sticky footer never covers a focused control (scroll margin on every control).
- On phone the footer buttons stack full width and are 44px or more.
