# Task 4: Web Forms & Native Validation

## Registration Form

The registration form uses HTML5 native validation without JavaScript. It collects personal information, developer information, participation details, and agreement information.

The form uses:

- `action="/submit"`
- `method="post"`
- Multiple `fieldset` groups with `legend`
- Required fields
- Email validation
- Date and number ranges
- Username pattern validation
- Password minimum length
- Radio buttons
- Checkboxes
- Select options
- Textarea limits
- Submit and reset buttons

## Validation Test Table

| Field      | Input used           | Expected result                                                      | Actual result                   |
| ---------- | -------------------- | -------------------------------------------------------------------- | ------------------------------- |
| Full name  | Empty                | Browser should reject the submission                                 | Browser rejected the submission |
| Email      | `studentexample.com` | Browser should reject because `@` is missing                         | Browser rejected the submission |
| Full name  | `Ab`                 | Browser should reject because the name is shorter than 3 characters  | Browser rejected the submission |
| Username   | `ab_12`              | Browser should reject because `_` is not allowed                     | Browser rejected the submission |
| Experience | `25`                 | Browser should reject because the value is greater than 20           | Browser rejected the submission |
| Birth date | `1980-01-01`         | Browser should reject because it is before the minimum date          | Browser rejected the submission |
| Password   | `abc123`             | Browser should reject because it has fewer than 8 characters         | Browser rejected the submission |
| Agreement  | Unchecked            | Browser should reject because the required agreement is not selected | Browser rejected the submission |

## GET and POST

The registration form uses `POST`:

```html
<form action="/submit" method="post"></form>
```

POST sends the form data in the request body rather than putting the submitted values directly in the URL.

The search form uses `GET`:

```html
<form action="" method="get"></form>
```

GET places the submitted data in the URL as a query string.

For example, searching for:

```text
hackathon
```

produced a URL similar to:

```text
register.html?q=hackathon
```

The `q` comes from the input's `name` attribute:

```html
<input type="text" id="search" name="q" />
```

## Submit, Reset and Button Types

A button with `type="submit"` sends the form data to the address specified by the form's `action`.

A button with `type="reset"` clears the controls and returns them to their initial values.

A button with `type="button"` does not submit or reset the form. It is normally used for custom behaviour, often with JavaScript.

For this task, the form uses submit and reset buttons because JavaScript is not required.

## Why Browser Validation Is Not Enough

HTML5 browser validation improves the user experience, but it should not be considered a security mechanism.

A user can disable browser validation, modify the HTML, or send a request directly to the server without using the form. Therefore, a real server must validate submitted data again.

Server-side validation should check the data type, length, allowed values, required fields, authentication and authorization rules, and other security requirements before storing or processing the data.

## Testing

I tested the registration form using invalid made-up values. The browser prevented submission and displayed validation messages for invalid fields.

I also tested the search form using GET and observed the search value in the address bar as a query string.
