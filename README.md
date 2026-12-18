# Elsewhere

*A minimal, photography-focused Tumblr theme.*

Elsewhere gives photographs room to breathe. It supports older Tumblr posts alongside Neue Post Format (NPF) content, with optional captions, a lightbox, and two ways to present post controls.

## Features

- Minimal, adjustable-width layout with configurable text size, colours and fonts.
- Support for legacy photo posts and photosets, text posts, and NPF images and reblogs.
- Image lightbox, including navigation for legacy photosets.
- **Minimal Look** option for hover-based or traditional post controls.
- Native Tumblr Like and Reblog buttons, with a chain-link permalink icon.
- Optional captions on the index page; captions remain available on individual post pages.
- Pagination, footer text, and optional social links.
- No external JavaScript libraries required by the theme.

## Installation

1. Download [`elsewhere.html`](elsewhere.html) or copy its full source from GitHub.
2. In Tumblr on the web, go to **Settings**, select your blog, and enable **Custom Theme**.
3. Open **Edit Theme** > **Edit HTML**.
4. Back up your existing theme HTML, then replace it with the contents of `elsewhere.html`.
5. Update the preview, save, and open `yourblog.tumblr.com` to test the standalone theme.
6. Adjust the settings in Tumblr's theme customization panel.

If the standalone address redirects to Tumblr's internal blog view, check **Enable custom theme** and ensure **Hide [blog] from people without an account** is disabled under **Visibility**.

## Customization

| Setting | Default | Purpose |
| --- | --- | --- |
| **Minimal Look** | On | Switches between hover controls and the metadata row below posts. |
| **Show Index Captions** | Off | Shows or hides captions on the index page. |
| **Post Width** | `640` | Controls the width of the post area. |
| **Text Size** | `13` | Sets the text size. |
| **Body Font** | Times New Roman | Font for body text, captions, footer text, quote, Elsewhere theme credit and pagination. |
| **Title Font** | Arial | Font for site headings, post titles, title links and footer navigation/social links. |
| **Footer Text** | `© {Title}. All rights reserved.` | First footer line. |
| **Footer End Quote** | `Somewhere, elsewhere.` | Italic second footer line. |

Additional options include colours for the background, text, links, hover state, post metadata, bold text, and title; typography settings; and optional Twitter, Flickr, Facebook, Website, YouTube and Instagram links.

### Minimal Look

**Enabled (default):** Hovering over a photograph reveals a small control box aligned flush with its top-right corner. Text-only posts have a corresponding hover control area. The controls are:

1. **Chain link:** Opens the individual post permalink. The SVG icon is displayed at its natural orientation (0° rotation).
2. **Reblog:** Tumblr's native Reblog button.
3. **Like:** Tumblr's native Like button.

The controls remain visible on touch devices, where ordinary hover is unavailable. The date and note count below posts are hidden in this mode.

**Disabled:** The hover box is replaced by a row below each post with its relative publication date, note count, and native Reblog and Like buttons. The note count links to the post's notes. The older triangle permalink control is no longer used.

### Theme credit

A discreet **Elsewhere theme** link appears at the bottom of the page, styled to match the italic footer quote. Its destination is fixed in `elsewhere.html` rather than exposed as a Tumblr customization option. Replace `USERNAME` in the footer link with your GitHub username before publishing. The link currently points to GitHub rather than Tumblr's Theme Garden.

## JavaScript

Elsewhere uses native browser JavaScript for the lightbox, photoset navigation, and hover-control positioning. It does not import any external JavaScript libraries. Tumblr's native buttons and embedded content may still load resources managed by Tumblr.

## Compatibility and testing

Tumblr renders legacy and NPF posts differently. Before publishing a new version, test:

- A legacy photograph and an NPF photograph/reblog.
- A legacy photoset, including lightbox navigation.
- A text-only post and an individual permalink page.
- Both **Minimal Look** modes, on desktop and touch devices.
- Like and Reblog buttons while logged into Tumblr.
- The footer credit and its GitHub destination.

On some custom domains, browsers may not recognise Tumblr authentication inside native Like controls. Clicking Like can then open Tumblr's post interface instead of liking in place. This is separate from the theme's own JavaScript.

## Contributing

Focused bug reports and pull requests are welcome. For rendering issues, include the browser, post format (legacy or NPF), and expected versus actual behaviour. Do not include private account details or authentication data.

## License

Elsewhere is intended to be released under the [MIT License](LICENSE). Before publishing, replace `[Copyright Holder]` in `LICENSE` with the appropriate name or pseudonym and confirm that any code inherited from earlier themes permits redistribution under MIT.
