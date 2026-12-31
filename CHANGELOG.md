# Changelog

## [1.4.1] - 2026-12-31

### Fixed
- NPF video embeds now fill the available post width while
  maintaining a 16:9 aspect ratio.

### Changed
- Added author, maintainer, repository, and license information
  to the theme's HTML header.
- Preserved the original responsive styling for legacy video posts.

## v1.4.0

A feature release. With the default settings, existing blogs look the same as in v1.3.0, apart from the quote author change below.

### Added

- Keyboard navigation on index pages: **j** scrolls to the next post and **k** to the previous one. At the last or first post, they open the next or previous page. The keys are ignored while typing in a text field, while the lightbox is open, or when Cmd, Ctrl or Alt is held. Scrolling is instant when the visitor's device is set to reduce motion.

### Changed

- Quote post authors are now shown as typed instead of all capitals, still in italics.

### Documentation

- README updated with a Keyboard navigation section, the JavaScript description and a new testing step.

## v1.3.0

A feature release. With the default settings, existing blogs look the same as in v1.2.1.

### Added

- **Appearance** setting with three options: **Light** (default, your configured colours), **Dark** (a built-in dark palette that replaces the configured colours and hides the background image; fonts, sizes and layout are unchanged) and **Match device** (follows the visitor's light or dark device setting).
- **Show Post Tags** setting (off by default): shows the post's tags on its post page, each linking to the blog's page for that tag.
- **Tags** colour setting for the tag links.

### Changed

- All theme colours are now defined once as CSS variables at the top of the stylesheet.
- The audio player background now follows the page background instead of being fixed white.

### Fixed

- In Dark and Match device modes, Tumblr's embedded controls and buttons keep a transparent background instead of showing a white box.

### Documentation

- README updated with the Appearance and Show Post Tags settings, the dark palette and new testing steps.

## v1.2.1

A small bug-fix release.

### Fixed

- Peeking photos in the legacy photoset lightbox now match the height of the main photo. Previously they were sized by width only, so landscape photos appeared much smaller than the main photo.

## v1.2.0

A bug-fix, standards and cleanup release. The layout and appearance of existing pages are unchanged, apart from the small visible changes listed below.

### Fixed

- Metadata row and audio player no longer overflow the screen on phones when **Minimal Look** is off.
- Chat posts: lines without a label are no longer dropped, and the chat markup is now correctly nested.
- Audio posts now use the correct `{AudioPlayerGrey}` variable.
- Footer: the default first line now shows the blog title correctly. **Footer Text** is blank by default; leave it blank to show `© [blog title]. All rights reserved.`
- Avatars and reblog-header icons no longer open the lightbox or receive the hover actions.
- Legacy video embeds now scale proportionally (16:9) on narrow screens instead of keeping a fixed height.

### Added

- Tag pages show the tag name above the posts.
- Search pages show the number of results, and a short message when nothing is found.
- Individual post pages show a source line for legacy posts with a content source.
- Swipe left and right to move through photoset galleries in the lightbox on touch devices.
- Legacy photos and photosets include their real width and height, reducing layout shifts while images load.

### Changed

- The blog title is now an `<h1>` inside a `<header>`. Its appearance is unchanged.
- Pagination uses a flex layout instead of a table, with the same proportions.
- Deprecated markup removed: `<center>` and inline styles replaced by CSS classes.
- Long URLs in captions now wrap instead of widening the page.
- The lightbox fits the visible area on mobile browsers, so photos are no longer hidden behind browser toolbars.
- In photoset galleries, the main photo is now exactly centred.
- Previous/next lightbox buttons appear as clean arrows when reached with the keyboard.
- Link colour fades both on hover and when the pointer moves away.
- Lightbox styles and the pointer cursor on photos now apply on index pages only.
- The audio Download link now has an Arial fallback font.
- `rel="icon"` replaces `rel="shortcut icon"`.

### Code cleanup

- All theme CSS merged into one organised stylesheet in nine sections; `{CustomCSS}` stays last so it can override the theme.
- Duplicate and redundant rules merged or removed.
- The two scripts merged into one readable script with `setUpHoverActions()` and `setUpLightbox()`.
- Consistent indentation and formatting across HTML, CSS and JavaScript.
- Unused wrappers and development comments removed.

### Documentation

- README updated for the new footer default, tag and search headings, source line, swipe gestures and responsive changes.
- Duplicated "Tumblr compatibility" section removed from the README.

### Upgrade note

If your **Footer Text** setting still contains the old literal `© {Title}. All rights reserved.`, clear the field to use the new default.
