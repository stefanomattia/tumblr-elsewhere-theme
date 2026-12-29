
# Elsewhere

[![Release](https://img.shields.io/github/v/release/stefanomattia/tumblr-elsewhere-theme?style=flat-square)](https://github.com/stefanomattia/tumblr-elsewhere-theme/releases/latest)
[![License](https://img.shields.io/github/license/stefanomattia/tumblr-elsewhere-theme?style=flat-square)](https://github.com/stefanomattia/tumblr-elsewhere-theme/blob/main/LICENSE)
[![Support](https://img.shields.io/badge/support-GitHub%20Issues-lightgrey?style=flat-square)](https://github.com/stefanomattia/tumblr-elsewhere-theme/issues)

*A minimal, photography-focused Tumblr theme.*

Elsewhere gives photographs room to breathe. It supports older Tumblr posts alongside Neue Post Format (NPF) content, with optional captions, a lightbox, and two ways to present post controls.

![Elsewhere theme on a Tumblr blog](screenshots/elsewhere-light-dark.png)

## Features

- Minimal, adjustable-width layout with configurable text size, colours and fonts.
- Light, Dark and Match device appearances.
- Support for legacy photo posts and photosets, text posts, and NPF images and reblogs.
- Image lightbox, including navigation and swipe gestures for legacy photosets.
- **Minimal Look** option for hover-based or traditional post controls.
- Native Tumblr Like and Reblog buttons, with a chain-link permalink icon.
- Optional captions on the index page; captions remain available on individual post pages.
- Pagination, tag and search page headings, footer text, and optional social links.
- Optional tag links on individual post pages.
- Keyboard navigation on index pages: **j** for the next post, **k** for the previous one.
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
| **Appearance** | Light | Light uses your configured colours. Dark uses a built-in dark palette. Match device follows the visitor's light or dark device setting. |
| **Minimal Look** | On | Switches between hover controls and the metadata row below posts. |
| **Show Index Captions** | Off | Shows or hides captions on the index page. |
| **Show Post Tags** | Off | Shows the post's tags on its post page. Each tag links to the blog's page for that tag. |
| **Post Width** | `640` | Controls the width of the post area. |
| **Text Size** | `13` | Sets the text size. |
| **Body Font** | Times New Roman | Font for body text, captions, footer text, quote, Elsewhere theme credit and pagination. |
| **Title Font** | Arial | Font for site headings, post titles, title links and footer navigation/social links. |
| **Footer Text** | *(blank)* | First footer line. Leave blank to show `© [blog title]. All rights reserved.` |
| **Footer End Quote** | `Somewhere, elsewhere.` | Italic second footer line. |

Additional options include colours for the background, text, links, hover state, post metadata, bold text, title background and tags; typography settings; and optional Twitter, Flickr, Facebook, Website, YouTube and Instagram links.

### Appearance

**Light (default)** uses the colours and background image configured in the customisation panel ([screenshot](screenshots/elsewhere-light.png)).

**Dark** replaces all configured colours with a built-in dark palette and hides the background image. Fonts, sizes and layout are unchanged. The colour settings remain in the panel but have no effect in this mode ([screenshot](screenshots/elsewhere-dark.png)).

**Match device** uses the configured colours on devices set to light mode and the dark palette on devices set to dark mode.

| Colour | Dark value |
| --- | --- |
| Background, title background | `#111111` |
| Text, links | `#cfcfcf` |
| Bold | `#e0e0e0` |
| Hover | `#5a5a5a` |
| Post metadata, tags | `#6e6e6e` |

To change the dark palette, edit the `:root.appearance-dark` block and the matching `prefers-color-scheme: dark` block at the top of the stylesheet.

Some content is styled by Tumblr or third parties rather than by the theme, such as NPF link cards, polls, reblog trails and embedded players. These may keep a light appearance in Dark mode. Tumblr's own controls and buttons keep their grey icons.

### Post tags

When **Show Post Tags** is on, each post page lists its tags below the post, as `#tag` links in the **Tags** colour, using **Body Font** in italics. Each tag opens the blog's page for that tag. Long tag lists wrap onto more lines on narrow screens. Posts without tags show nothing.

### Static pages and text posts

Text-post and custom-page titles use **Title Font** and the theme text colour. Their body content uses **Body Font** and the theme text colour, consistent with captions. Custom HTML or inline formatting in a Tumblr page may override these styles.

### Minimal Look

**Enabled (default):** Hovering over a photograph reveals a small control box aligned flush with its top-right corner. Text-only posts have a corresponding hover control area. The controls are:

1. **Chain link:** Opens the individual post permalink.
2. **Reblog:** Tumblr's native Reblog button.
3. **Like:** Tumblr's native Like button.

The controls remain visible on touch devices, where ordinary hover is unavailable. The date and note count below posts are hidden in this mode.

**Disabled:** The hover box is replaced by a row below each post with its relative publication date, note count, and native Reblog and Like buttons. The note count links to the post's notes.

### Keyboard navigation

On index pages (the home page, tag pages and search results), visitors can move through posts with the keyboard, as on the Tumblr dashboard:

- **j** scrolls to the next post.
- **k** scrolls to the previous post.

Each key press brings the top of the post to the top of the screen, with a small gap above it. On the last post, **j** opens the next page; on the first post, **k** opens the previous page, when those pages exist.

The keys do nothing while the visitor is typing in a text field, while the lightbox is open, or when Cmd, Ctrl or Alt is held, so browser shortcuts keep working. Scrolling is smooth unless the visitor's device is set to reduce motion. There is no setting for this feature; to swap the two keys, change `NEXT_KEY` and `PREVIOUS_KEY` at the start of `setUpKeyNavigation()` in the theme's script.

## Tumblr compatibility

Elsewhere includes Tumblr's mobile viewport and app headers, page descriptions, contextual page titles, and `{PostTypographyStyles}`. The theme also supports `{CustomCSS}` for additional styles entered through Tumblr's customization interface; these styles load after the theme's own, so they can override it. Pagination is shown only when Tumblr reports pagination, and the footer Ask link is shown only when asks are enabled.

Tag pages show the tag name above the posts. Search pages show the number of results and a short message when nothing is found. On individual post pages, legacy posts with a content source show a source line above the notes, followed by the post's tags when **Show Post Tags** is on.

## Responsive layout and accessibility

The theme retains its configured desktop post width but constrains the layout on viewports narrower than 672px, with 16px side gutters. Legacy photos and photosets include Tumblr's `{PhotoAlt}` text and their real width and height, which reduces layout shifts while images load. Image, video, and embedded content are constrained to their containers, legacy video embeds keep a 16:9 ratio when scaled down, and long URLs in captions wrap instead of widening the page. The blog title is a heading inside a `<header>`, and the post stream and pagination are grouped in a semantic `<main>` landmark. Keyboard focus outlines and focus-revealed post controls have also been added, and hover-action transitions respect reduced-motion preferences.

These changes should be checked on a real Tumblr blog, particularly at 320px, 375px, 768px, and desktop widths, with Minimal Look on and off. Accessibility is improved but not claimed to be fully audited; Tumblr's native controls and arbitrary embedded post HTML may need separate testing.

## NPF index captions and reblogs

When **Show Index Captions** is off, image-bearing NPF text posts hide accompanying paragraphs, headings, and reblog commentary on the index, whether the text comes before or after the images. Text-only posts are unaffected. When enabled, NPF text remains visible. Permalink pages always show the complete post and reblog trail. Legacy photo and photoset captions continue to use their existing Tumblr conditional blocks.

This uses CSS `:has()` and recognises Tumblr's common NPF image containers. Unusual HTML with text and an image in the same paragraph, or custom markup outside these structures, may require further handling. Test a reblog with commentary before and after the photographs in both settings.

## NPF typography and embedded media

NPF chat and link elements inherit the configured Body Font, text size and colour. Link cards wrap long text without exceeding the post column. Embedded video, audio, iframes and other players are constrained to the available width; native Tumblr poll controls are deliberately left intact, with only their container width constrained.

Check an NPF chat post, a link card with a long title, video and audio embeds, and a poll on desktop and mobile. Some third-party iframes set fixed internal dimensions that CSS outside the frame cannot fully control.

## JavaScript

Elsewhere uses native browser JavaScript, on index pages only, for the lightbox, photoset navigation and swipe gestures, hover-control positioning, and j/k keyboard navigation. Avatars and reblog-header icons are excluded from the lightbox. It does not import any external JavaScript libraries. Tumblr's native buttons and embedded content may still load resources managed by Tumblr.

## Compatibility and testing

Tumblr renders legacy and NPF posts differently. Before publishing a new version, test:

- A legacy photograph and an NPF photograph/reblog.
- A legacy photoset, including lightbox navigation and swiping on a touch device.
- A text-only post and an individual permalink page.
- A tag page and a search with no results.
- **Show Post Tags** on a post page with several tags, on and off.
- Each **Appearance** option, including **Match device** with the device in light and dark mode, and Tumblr's controls in the top-right corner.
- Both **Minimal Look** modes, on desktop and touch devices.
- Like and Reblog buttons while logged into Tumblr.
- **j**/**k** navigation on an index page, including at the first and last post and with the lightbox open.
- The footer credit and its GitHub destination.

On some custom domains, browsers may not recognise Tumblr authentication inside native Like controls. Clicking Like can then open Tumblr's post interface instead of liking in place. This is separate from the theme's own JavaScript.

## Contributing

Focused bug reports and pull requests are welcome. For rendering issues, include the browser, post format (legacy or NPF), and expected versus actual behaviour. Do not include private account details or authentication data.

## License

Elsewhere uses the [MIT License](LICENSE). 
