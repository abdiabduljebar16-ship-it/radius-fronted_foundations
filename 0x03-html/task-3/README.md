# Task 3: Tables, Media & Content Elements

## Data Table

The table contains real event data such as the activity, time, location and
participants for the CodeEthiopia Hackathon. It is real tabular data because
each row represents an event activity and each column represents a type of
information about that activity.

The `scope` attribute tells screen readers what each table header describes.
`scope="col"` identifies a column header, while `scope="row"` identifies a
header for a particular row.

## Figures and Captions

I used `figure` and `figcaption` because they keep an image and its caption
together as one meaningful piece of content. This is more semantic than
using a `div` with an image and a paragraph.

## Video Fallback

If the browser cannot play the video, the fallback text is displayed.
The visitor can also use the download link to access the video file.

## Media Credits

- `hackathon-intro.mp4` — Short recording created for this project.
- `hackathon-intro.mp3` — Short audio recording created for this project.
- `hackathon-team.jpg` — Credit: [write the original source or creator here].
- `hackathon-presentation.jpg` — Credit: [write the original source or creator here].

All media files are stored locally in the `images/` and `media/` folders and
are kept under the required 5 MB limit.

## Iframe Security

An iframe can display content from another website, so its source should be
trusted. A trusted source reduces the risk of displaying unsafe or malicious
content on the page.

## Blockquote

The blockquote is used to show a quotation from an external source. The
`cite` attribute identifies where the quoted information came from.

## Code Sample

The `pre` and `code` elements are used to display HTML as code instead of
allowing the browser to interpret it as normal HTML.
