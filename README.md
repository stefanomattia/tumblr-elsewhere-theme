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

### Static pages and text posts

Text-post and custom-page titles use **Title Font** and the theme text colour. Their body content uses **Body Font** and the theme text colour, consistent with captions. Custom HTML or inline formatting in a Tumblr page may override these styles.

### Minimal Look

**Enabled (default):** Hovering over a photograph reveals a small control box aligned flush with its top-right corner. Text-only posts have a corresponding hover control area. The controls are:

1. **Chain link:** Opens the individual post permalink. The SVG icon is displayed at its natural orientation (0° rotation).
2. **Reblog:** Tumblr's native Reblog button.
3. **Like:** Tumblr's native Like button.

The controls remain visible on touch devices, where ordinary hover is unavailable. The date and note count below posts are hidden in this mode.

**Disabled:** The hover box is replaced by a row below each post with its relative publication date, note count, and native Reblog and Like buttons. The note count links to the post's notes. The older triangle permalink control is no longer used.

## Tumblr compatibility

Elsewhere includes Tumblr's mobile viewport and app headers, page descriptions, contextual page titles, and `{PostTypographyStyles}`. The theme also supports `{CustomCSS}` for additional styles entered through Tumblr's customization interface. Pagination is shown only when Tumblr reports pagination, and the footer Ask link is shown only when asks are enabled.

These features are included alongside responsive layout and NPF presentation improvements.

## Tumblr compatibility

Elsewhere includes Tumblr's mobile viewport and app headers, page descriptions, contextual page titles, and `{PostTypographyStyles}`. The theme also supports `{CustomCSS}` for additional styles entered through Tumblr's customization interface. Pagination is shown only when Tumblr reports pagination, and the footer Ask link is shown only when asks are enabled.

These features are included alongside responsive layout and NPF presentation improvements.

## Responsive layout and accessibility

The theme retains its configured desktop post width but constrains the layout on viewports narrower than 672px, with 16px side gutters. Legacy photo posts include Tumblr's `{PhotoAlt}` text; image, video, and embedded content are constrained to their containers. The post stream and pagination are grouped in a semantic `<main>` landmark. Keyboard focus outlines and focus-revealed post controls have also been added, and hover-action transitions respect reduced-motion preferences.

These changes should be checked on a real Tumblr blog, particularly at 320px, 375px, 768px, and desktop widths, with Minimal Look on and off. Accessibility is improved but not claimed to be fully audited; Tumblr's native controls and arbitrary embedded post HTML may need separate testing.

## NPF index captions and reblogs

When **Show Index Captions** is off, image-bearing NPF text posts hide accompanying paragraphs, headings, and reblog commentary on the index, whether the text comes before or after the images. Text-only posts are unaffected. When enabled, NPF text remains visible. Permalink pages always show the complete post and reblog trail. Legacy photo and photoset captions continue to use their existing Tumblr conditional blocks.

This uses CSS `:has()` and recognises Tumblr's common NPF image containers. Unusual HTML with text and an image in the same paragraph, or custom markup outside these structures, may require further handling. Test a reblog with commentary before and after the photographs in both settings.

## NPF typography and embedded media

NPF chat and link elements inherit the configured Body Font, text size and colour. Link cards wrap long text without exceeding the post column. Embedded video, audio, iframes and other players are constrained to the available width; native Tumblr poll controls are deliberately left intact, with only their container width constrained. No new JavaScript or external dependencies were added.

Check an NPF chat post, a link card with a long title, video and audio embeds, and a poll on desktop and mobile. Some third-party iframes set fixed internal dimensions that CSS outside the frame cannot fully control.

## Code cleanup

Removed unused CSS selectors inherited from earlier theme iterations: `#header`, `.sidebar`, `.text-style-1`, `.text-style-2`, `.text-style-5`, `.text-style-10`, `.post-permalink`, and `.post-permalink-link`. Retained `.text-style-7`, which is used for the legacy external-audio download link. No HTML templates, theme settings, or JavaScript behaviour were intentionally changed.

The blog title uses the same link colour and Title Font as the footer navigation and social links. Post titles use the configured text colour. Separate Title and Text Title colour settings are not needed.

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

Elsewhere uses the [MIT License](LICENSE). Before publishing, replace `[Copyright Holder]` in `LICENSE` with the appropriate name or pseudonym and confirm that any code inherited from earlier themes permits redistribution under MIT.
