# Task 5: Accessibility, Validation & Debugging

## Accessibility Work

I improved accessibility across all four pages of the CodeEthiopia Hackathon website.

### Skip Link

Each page has a skip link as the first focusable element:

```html
<a href="#main-content">Skip to main content</a>
```

The link allows keyboard users to move directly to the main content without tabbing through the navigation every time.

### Meaningful Links

Navigation links describe their destinations, such as:

- Return to the event home page
- About the hackathon
- View the event schedule
- Register for the hackathon

This is more useful than vague text such as "Click here".

### Decorative Image

A repeated image on the home page is marked as decorative using:

```html
<img src="images/hackathon-team.jpg" alt="" />
```

The empty `alt` tells screen readers that the image does not add new information.

### Decorative Symbol

The back-to-top arrow is hidden from screen readers:

```html
<span aria-hidden="true">↑</span>
```

The symbol is decorative because the link already has an accessible name.

### Icon-Only Link

The back-to-top control is a real link:

```html
<a href="#top" aria-label="Back to top">
  <span aria-hidden="true">↑</span>
</a>
```

The `aria-label` gives the icon-only link a meaningful accessible name.

### Native HTML Instead of Unnecessary ARIA

I used native HTML elements such as `header`, `nav`, `main`, `section`, `article`, `aside`, `button`, `label`, `fieldset` and `legend`.

I did not add ARIA roles where native HTML already provides the required meaning.

## Keyboard Testing

I tested the website using only the keyboard.

I used:

- Tab to move forward through interactive elements.
- Shift+Tab to move backward.
- Enter to activate links and submit actions.
- Space to operate checkboxes and buttons where appropriate.
- Arrow keys to move through select controls and radio options.

### Keyboard Test Notes

The skip link can be reached first using Tab.

The navigation links can be reached and activated using the keyboard.

The schedule page links, media controls and other interactive elements can be reached using the keyboard.

The registration page allows keyboard users to reach the form controls, select options, radio buttons, checkboxes and buttons.

The labels are connected to their form controls, so clicking or focusing the labels correctly identifies the related controls.

No clickable `div` or `span` is used.

## Validation

I checked all four website pages using the W3C Nu HTML Checker through Validate by File Upload.

The pages were corrected until they had zero validator errors.

The pages tested were:

- `index.html`
- `about.html`
- `schedule.html`
- `register.html`

I also checked `fixed.html` and corrected the HTML problems from `broken.html`.

## Lighthouse

I served the website locally using Python:

```bash
cd ~/radius-frontend_foundations/0x03-html/website
python3 -m http.server 8000
```

On Windows, I used:

```bash
python -m http.server 8000
```

I opened:

```text
http://localhost:8000
```

and ran the Lighthouse Accessibility audit on all four pages.

Each page was checked for an accessibility score of at least 95.

## Debugging Challenge

### Problems Found in broken.html

1. **Missing HTML5 doctype**

   The document did not declare HTML5. This can cause the browser to use an unexpected rendering mode.

   **Fix:** Added `<!DOCTYPE html>`.

2. **Missing language attribute**

   The document did not specify its language.

   **Fix:** Added `lang="en"` to the `<html>` element.

3. **Missing character encoding**

   The page did not specify a character encoding.

   **Fix:** Added `<meta charset="UTF-8">`.

4. **Missing viewport metadata**

   The page did not define a viewport for responsive browser rendering.

   **Fix:** Added the viewport meta element.

5. **Div used as a header**

   The page used `<div class="header">` for header content.

   **Fix:** Replaced it with the semantic `<header>` element.

6. **Two H1 elements**

   The page had two `<h1>` elements, which made the heading structure unclear.

   **Fix:** Changed "Upcoming Workshop" to `<h2>`.

7. **Skipped heading level**

   The page used `<h4>` after `<h1>`.

   **Fix:** Changed "Details" to `<h3>`.

8. **Image had no alternative text**

   The image did not have an `alt` attribute.

   **Fix:** Added meaningful alternative text.

9. **Incorrect emphasis markup**

   The `<b>` and `<i>` elements were incorrectly nested.

   **Fix:** Used properly nested semantic `<strong>` and `<em>` elements.

10. **List items were not closed**

    The `<li>` elements did not have closing tags.

    **Fix:** Added closing `</li>` tags.

11. **Table had no table headers**

    The first row used `<td>` instead of `<th>`.

    **Fix:** Added proper header cells.

12. **Table had no semantic table sections**

    The table did not have a caption, thead or tbody.

    **Fix:** Added `<caption>`, `<thead>` and `<tbody>`.

13. **Table headers had no scope**

    Screen readers could not clearly identify the relationship between the headers and table cells.

    **Fix:** Added `scope="col"` and `scope="row"`.

14. **Link text was vague**

    The text "Click here" did not explain the destination.

    **Fix:** Changed it to "Visit MDN Web Docs".

15. **External link opened a new tab without noopener**

    The link used `target="_blank"` without `rel="noopener"`.

    **Fix:** Added `rel="noopener"`.

16. **Email text was not a label**

    The text "Email" was not connected to the input.

    **Fix:** Added a real `<label>` with `for="email"`.

17. **Input used the wrong type**

    The email input used `type="text"`.

    **Fix:** Changed it to `type="email"`.

18. **Input had no name**

    The form control did not have a `name`.

    **Fix:** Added `name="email"`.

19. **Clickable div**

    The Send control was a `<div onclick="send()">`.

    A div is not a native interactive control and is difficult to operate with a keyboard.

    **Fix:** Replaced it with a real `<button type="button">`.

20. **Missing main landmark**

    The main page content was not identified.

    **Fix:** Added a `<main>` element.

## Automated Tool vs Human Judgement

### Issue Found by a Tool

The HTML validator can detect structural HTML errors such as missing or incorrectly nested elements.

For example, invalid table structure or improperly nested elements can be reported by the validator.

### Issue Automation Cannot Fully Judge

An automated tool cannot fully determine whether the written link text is genuinely meaningful to a human user or whether the alternative text accurately describes the purpose of an image.

Human review is needed to judge whether the content actually makes sense and provides useful information.

## "No ARIA Is Better Than Bad ARIA"

This means that ARIA should not be added simply to make a page appear more accessible.

Native HTML elements already provide accessibility information to browsers and assistive technologies.

For example, a real:

```html
<button>Send</button>
```

is better than:

```html
<div role="button">Send</div>
```

when a normal button is appropriate.

Incorrect ARIA can give screen readers misleading information or override the useful semantics provided by native HTML.

## Why Not Add aria-expanded Yet?

`aria-expanded` communicates whether an interactive control currently controls an expandable or collapsible section.

It should not be added to a button that does not actually open or close anything.

For example, if a button does not currently control a menu, adding:

```html
aria-expanded="false"
```

would communicate functionality that does not exist.

ARIA should describe the actual behaviour of the interface, not promise behaviour that has not been implemented.

## Testing Result

The final website was tested for:

- HTML validity
- Keyboard accessibility
- Native form validation
- Meaningful links
- Skip-link functionality
- Lighthouse accessibility

The debugging challenge was also completed with a repaired `fixed.html` version.
