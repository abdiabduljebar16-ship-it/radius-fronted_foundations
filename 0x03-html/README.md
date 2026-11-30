# CodeEthiopia Hackathon Website

## Topic

**CodeEthiopia Hackathon**

CodeEthiopia Hackathon is a fictional 48-hour technology event for developers. The event focuses on building practical technology solutions for Ethiopian communities.

**Location:** SPEC Venue, Jimma, Ethiopia  
**Date:** December 5–6, 2027  
**Theme:** Ethiopian Community Solutions  
**Target visitors:** Developers

## Website Pages

### Home — `website/index.html`

Introduces the CodeEthiopia Hackathon, including the event purpose, date, location, theme and reasons for developers to participate.

### About — `website/about.html`

Explains the hackathon mission, rules, project themes and community impact.

### Schedule — `website/schedule.html`

Contains the 48-hour event schedule in a semantic table, event images, video, audio, a map, a quotation and an HTML code example.

### Register — `website/register.html`

Contains the developer registration form with HTML5 native validation and a separate GET search form.

## How to Run the Website

Open the `website` folder and start a local HTTP server.

Using Python:

```bash
cd ~/radius-frontend_foundations/0x03-html/website
python -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

in a browser.

The local server is also useful when running Lighthouse because Lighthouse needs a web address.

## Media Credits

### Images

- `hackathon-team.jpg` — [replace with the actual creator/source]
- `hackathon-presentation.jpg` — [replace with the actual creator/source]

### Video

- `hackathon-intro.mp4` — Short recording created for this project.

### Audio

- `hackathon-intro.mp3` — Short recording created for this project.

All media files are stored locally in the website folders.

## Accessibility

The website includes:

- A skip link on all four pages.
- Meaningful link text.
- Keyboard-accessible native controls.
- Connected form labels.
- Alternative text for meaningful images.
- An empty `alt` value for a decorative image.
- A decorative symbol hidden with `aria-hidden="true"`.
- An accessible name for the icon-only back-to-top link.
- Semantic HTML landmarks.
- Native HTML form validation.

## Hardest Problem Solved

The hardest part was debugging the broken HTML and improving accessibility without relying on JavaScript or unnecessary ARIA.

I had to identify problems that are not always reported by validators, such as vague link text, incorrect heading hierarchy, missing form labels and the use of a clickable `div` instead of a real button.

## Validation and Testing

The four website pages were checked with the W3C HTML validator and corrected until they had zero errors.

The pages were also tested with keyboard navigation and Lighthouse accessibility audits.

The debugging challenge includes:

- `task-5/broken.html`
- `task-5/fixed.html`

The repaired file keeps the same information while correcting the structural and accessibility problems.
