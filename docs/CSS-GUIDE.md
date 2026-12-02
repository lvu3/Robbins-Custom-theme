# CSS Guide

## Overview

This document tracks significant CSS changes that affect layout, styling, responsiveness, accessibility, or application behavior.

Update this document whenever CSS is added, modified, or removed in a way that impacts functionality, maintainability, or user experience.

The stylesheet documented here is the custom CSS for an **Omeka S** site (Seward Family Digital Archive). It layers on top of the installed Omeka S theme (which provides `header`, `nav`, `.banner`, `.blocks`, `.resource`, `.static-block`, `.col-container`, `.faceted-browse-page`, etc.) and overrides or extends the theme's defaults.

---

## CSS Areas

| Area | Primary Classes |
|--------|----------------|
| Layout | `.page-layout-normal .static-block`, `.flex-container`, `.flex-item-left`, `.flex-item-right`, `.columns`, `.column`, `.container-flex`, `.col-container`, `.site-page-*` (full-width page overrides), `.top` |
| Components | `.cta-btn`, `.download-cta`, `.banner`, `.banner-text`, `.quicklinks`, `.tabbed`, `.tabs`, `.tab`, `.tab-content`, `.number`, `.table-books`, `.lightbox` / `.lb-*`, `.community-logos`, `.reference-pagination`, `.button.permalink`, `.facet` |
| Content | `.resource .blocks blockquote`, `.img-left`, `.img-right`, `figure`, `figcaption`, `.essay-attribution`, `.person-dates`, `.person-alt-names`, `.pub-dates`, `.pub-alt-names`, `.citations`, `.grid-letter`, `.grid-person`, `.grid-journal`, `.subgrid` |
| Forms | `select`, `form button`, `[type="submit"]`, `.faceted-browse-page select`, `form.sorting select[name="sort_by"]`, `fieldset[data-facet-id="*"]`, `.pagination .button`, `nav.pagination` |
| Navigation | `header nav`, `ul.navigation`, `.sub-menu`, `.breadcrumbs`, `.parent-link`, `.footer-menu`, `.main-footer__bottom` |
| Shared Styles | `.theme-*`, `.person-*`, `.pub-*` (primary image, content, header grid, metadata), `.text-*` (header grid, metadata grid, content), `.text-metadata-label`, `.metadata-section-label`, `.visible`, `#toggle-*` / `#*-list-old` (show/hide lists) |

### Stylesheet Section Map

| Section | Purpose |
|---------|---------|
| Footer | Centers and spaces the bottom footer row (`.main-footer__bottom .bottom`) |
| Blockquotes | Replaces the theme's decorative quote style; fixes legacy verse markup using `<nobr>` |
| Header / body resets | `.main-header` positioning; removes body top padding |
| Theme / Person / Pub / Text item pages | Floated primary images, header grids, metadata grids, label styling |
| Base typography | `html` 20px root; Neuton serif body; heading scale; paragraph and caption spacing |
| Images | `.img-left`, `.img-right` floats and shadows |
| Navigation and breadcrumbs | Link colors, active states, desktop dropdown overrides, hidden breadcrumbs |
| Static blocks | Constrained 900px content panel with tinted background |
| Back-to-top button | `.top` fixed pill button |
| Two-column flex layout | `.flex-container`, `.flex-item-left/right` |
| Home page hero banner | `.banner`, `.banner-text`, responsive heights and overlay |
| CTA buttons | `.cta-btn`, `.download-cta` |
| Home snippets / columns | `.home-snippets`, `.columns`, `.column` |
| Footer and community logos | Footer background, padding, logo row |
| Full-width page styling | Shared `.blocks` background/padding for specific `.site-page-*` slugs |
| Lightbox | Lightbox caption/data container overrides |
| Seward Authored Books table | `.table-books` and `.container-flex` book grid |
| Secondary menu / quicklinks | Sticky quick-links sidebar and two-column first section on selected pages |
| Faceted browse | Dropdown chevron, button colors, pagination, facet legends |
| Item pages (Letter, Person, Journal) | `.grid-letter`, `.grid-person`, `.grid-journal`, `.citations` |
| Facet-specific legends | `fieldset[data-facet-id="23"–"30"]` styling and hidden full-text inputs |
| Toggle lists | `#toggle-*` buttons and `#*-list-old` collapsible lists |
| Person page tabs | Pure-CSS radio-button tabs (`.tabbed`, `.tabs`, `.tab`, `.tab-content`) |

---

## Change Log

### 2026-10-15

**Developer:** [Add developer name]

**Reason for Change:**

Initial documentation of the existing custom stylesheet. This entry records the current baseline so future changes can be tracked against it. It covers the full set of site customizations: typography, navigation, hero banner, full-width pages, item-page grids (Letter, Person, Journal, Publication, Theme, Text), faceted browse styling, lightbox styling, the Seward Authored Books table, and the pure-CSS tabs used on Person pages.

**Affected Files:**

- Site custom CSS (Omeka S site theme settings → CSS field / custom stylesheet)
- Item resource page templates (Theme, Person, Publication, Text, Letter, Journal)
- Site page templates using the `.site-page-*` body classes
- Block templates for the home hero banner (`.banner`, `.banner-text`) and two-column quicklinks sections (`.col-container`)

**Classes Added/Modified:**

*Layout*
- `.page-layout-normal .static-block`, `.flex-container`, `.flex-item-left`, `.flex-item-right`, `.columns`, `.column`, `.container-flex`
- `.site-page-team`, `.site-page-videos`, `.site-page-photographs-of-the-sewards`, `.site-page-library-database`, `.site-page-project`, `.site-page-using-the-archive`, `.site-page-standards`, `.site-page-courses`, `.site-page-seward-authored-books`, `.site-page-news` (`.blocks` and `.breadcrumbs` overrides)

*Components*
- `.cta-btn`, `.download-cta`, `.top`, `.banner`, `.banner-text`, `.quicklinks`
- `.tabbed`, `.tabs`, `.tab`, `.tab-content`, `.number`, `label.disabled`
- `.table-books` and related `th` / `td` rules
- `.lb-dataContainer`, `.lb-data .lb-details`, `.lb-caption`, `.lb-number`, `.lb-close`, `.lightbox .lb-image`
- `.reference-pagination`, `.pagination .button`, `.button.permalink`, `nav.pagination`
- `.community-logos`

*Content*
- `.resource .blocks blockquote` (including `:has(> nobr)` verse handling and `nobr` / `nobr + br` rules)
- `.img-left`, `.img-right`, `figure`, `figcaption`
- `.essay-attribution`, `.person-dates`, `.person-alt-names`, `.pub-dates`, `.pub-alt-names`
- `.grid-letter`, `.grid-person`, `.grid-journal`, `.subgrid`, `.citations`

*Shared / Metadata*
- `.theme-content`, `.person-content`, `.pub-content`, `.text-content`
- `.theme-primary-image`, `.person-primary-image`, `.pub-primary-image`
- `.text-header-grid`, `.text-image-column`, `.text-metadata-grid`, `.text-bibliographic-metadata`, `.text-indexing-metadata`, `.text-metadata-row`
- `.person-header-grid`, `.person-image-column`, `.person-metadata-column`
- `.pub-header-grid`, `.pub-image-column`, `.pub-metadata-column`
- `.text-metadata-label`, `.person-metadata-label`, `.pub-metadata-label`, `.theme-metadata-label`, `.metadata-section-label`
- `.visible`, `#toggle-metadata`, `#toggle-senders`, `#toggle-recipients`, `#toggle-mentions`, `#sender-list-old`, `#recipient-list-old`, `#mention-list-old`

*Forms / Faceted browse*
- `select`, `form button`, `[type="submit"]`, `.faceted-browse-page select`, `.faceted-browse-page .pagination-buttons`, `.facet`, `.facet legend`
- `form.sorting select[name="sort_by"] option[...]` (hides "created" and "resource_class_label" sort options)
- `fieldset[data-facet-id="23"]` through `fieldset[data-facet-id="30"]`
- `.browse-controls .advanced-search` (hidden)

*Navigation*
- `header nav`, `ul.navigation`, `.sub-menu` (hidden), `.breadcrumbs` (hidden), `.parent-link`, `.footer-menu`, `.main-footer .main-footer__bottom .bottom`

*Global / Base*
- `html`, `body`, `h1`–`h6`, `p`, `a`, `hr`, `footer`, `#content`, `.main-header`
- `[data-term="dcterms:abstract"]` (hidden)

**Notes:**

- Base font size is set to `20px` on `html`; headings and many components use `rem`, so changing this value scales the whole site.
- Brand accent color is `#920b0b` (dark red), used for links in nav, buttons, tab highlights, and counters. Body text is `#4f4f4f`; headings are `#212121`; content panels use `#f4efef`.
- Primary font is "Neuton" (serif). Buttons, tabs, captions, and the lightbox use Arial / Open Sans (sans-serif) for UI text.
- Breadcrumbs and `.sub-menu` are intentionally hidden (`display: none`).
- Item pages for Theme, Person, and Publication share the same pattern (floated image + content area); Person and Pub header grids are near-identical and can be consolidated.
- Tabs on Person pages are CSS-only (hidden radio inputs + `:checked` sibling selectors) and support a **maximum of 5 tabs** (see Dependencies).

---

## Responsive Behavior

After layout-related changes, verify:

- Desktop layout
- Tablet layout
- Mobile layout
- Image and media display
- Long text content
- Empty or missing content
- Accessibility and readability

**Breakpoints currently in use:**

| Breakpoint | Used for |
|------------|----------|
| `max-width: 480px` | Item page grids stack to block layout; `.img-right` unfloats; smaller `h1` on items |
| `min-width: 481px` and `max-width: 1024px` | `.grid-person` becomes a single column |
| `max-width: 700px` | Primary image (`.theme-/.person-/.pub-primary-image`) unfloats; `.pub-header-grid` stacks |
| `max-width: 768px` | Mobile content padding, community logos wrap, quicklinks become static, two-column sections collapse, faceted browse sidebar stacks, permalink and top pagination hidden |
| `max-width: 800px` | Header and nav mobile layout, flex columns stack, `.text-header-grid` / `.text-metadata-grid` stack, reduced `.blocks` padding, table cell borders |
| `min-width: 800px` | Desktop nav dropdown styling, header margin, banner offset |
| `min-width: 48em` | `.columns` stays on one row (`nowrap`) |
| `min-width: 1200px` | `#search` positioning |
| `max-width: 1400px` | Hero banner height (350px) and banner text width |
| `min-width: 1716px` | Footer side padding of 15% |

**Specific checks for this stylesheet:**

- Hero banner overlay (`.banner-text`) on home page at 1400px, 800px, and below
- Floated primary images on Theme / Person / Pub pages at 700px
- Person page tabs scroll horizontally on narrow screens
- `.table-books` scrolls horizontally and sticky header behaves correctly
- Facet sidebar and content stack correctly on mobile
- Long names and titles in `.person-dates` / `.pub-dates` and `.person-alt-names`

---

## Dependencies

Document any CSS that depends on:

- Framework classes
- Third-party components
- CMS-generated markup
- JavaScript-generated elements
- Theme or template structure

**Theme / Omeka S structure**

- Relies on theme-generated classes and structure: `.main-header`, `.main-footer`, `.main-footer__bottom`, `.page-layout-normal`, `.block`, `.blocks`, `.resource`, `.static-block`, `.col-container`, `.block-two-column`, `.faceted-browse-page`, `#container`, `#section-sidebar`, `#section-content`, `.browse-controls`, `.pagination`, `.property`, and `body.site-page-<slug>`.
- Page-specific rules depend on **page slugs** (e.g., `.site-page-team`, `.site-page-courses`). If a page slug changes, its styles stop applying.
- `.resource .blocks blockquote::before` override removes a decorative quote the theme adds.
- `:has()` selector (`blockquote:has(> nobr)`) requires browser support for `:has()`.

**CMS-generated markup**

- `[data-term="dcterms:abstract"]` is hidden; it targets Omeka S property markup.
- `fieldset[data-facet-id="23"]`–`"30"` rules are tied to **specific facet IDs** configured in the Faceted Browse module. If facets are recreated or reordered, IDs will change and these rules must be updated.
- Legacy verse content uses `<nobr>` elements; the blockquote rules compensate for this markup.

**Third-party components**

- Lightbox (`.lb-*`, `.lightbox`) — Lightbox2-style markup.
- Faceted Browse module — `.facet`, `form.sorting`, `.pagination-buttons`, `.permalink`.
- OpenSeadragon / XML viewer module — `.osd-xml-viewer-view-link-thumbnail`.
- Google font "Neuton" must be loaded by the theme or site settings.
- Twitter follow button (`.twitter-follow-button`).

**Custom markup (templates / page content)**

- Item templates must supply the classes used for Theme, Person, Pub, and Text layouts (`.*-header-grid`, `.*-image-column`, `.*-metadata-column`, `.text-*`).
- Person page tabs require markup of the form: radio inputs followed by `.tabs` list and sibling `.tab-content` elements, in matching order.
- Toggle lists require JavaScript that adds the `.visible` class to `#sender-list-old`, `#recipient-list-old`, and `#mention-list-old` when `#toggle-senders`, `#toggle-recipients`, and `#toggle-mentions` are clicked.

**Notes:**

- The tab CSS only handles **5 tabs**; adding a sixth requires adding another `:nth-of-type(6)` selector to both tab rule groups.
- The `.download-cta::before` icon is loaded from an absolute `http://` URL on `dslab.digitalscholar.rochester.edu/sandbox/`. It depends on that server staying available and may be blocked as mixed content on HTTPS pages.
- `.top` (back-to-top button) assumes markup/JS exists that provides the link and anchor.
- Several rules use `!important` to override theme styles (`body` padding, blockquote `::before`, `.visible`, `.top`, `.banner` heights, `.cta-btn` color, link underlines). Changing theme versions may change which overrides are needed.

---

## Known Issues

- **Duplicate rules:** The `blockquote:has(> nobr)`, `blockquote nobr`, and `blockquote nobr + br` rules appear twice. `.essay-attribution` is defined twice. The `.person-*` and `.pub-*` blocks (dates, alt-names, header grid, image column, metadata column) are duplicates of each other.
- **Link hover color:** `a:hover` uses `#b721ff` (purple), which does not match the site's red accent (`#920b0b`) used elsewhere. Confirm this is intentional.
- **Mixed content risk:** `.download-cta::before` uses an `http://` image URL, which may be blocked on HTTPS pages.
- **Hard-coded facet IDs:** `fieldset[data-facet-id="23"–"30"]` will break if facets are rebuilt.
- **Tab limit:** Person tabs support only 5 tabs.
- **Breakpoint overlap at 800px:** Both `min-width: 800px` and `max-width: 800px` rules exist, so both apply at exactly 800px.
- **Overly global selectors:** `select`, `form button`, `[type="submit"]`, `a`, and `.col-container:nth-child(2) { order: -1 }` (inside the 768px query) apply site-wide and may affect unrelated forms or layouts.
- **Hidden breadcrumbs:** `.breadcrumbs` is `display: none` but still has additional margin and `max-width` rules, which are currently dead code.
- **Mixed units and spacing styles:** Some rules use `px`, others `rem`/`em`; indentation and spacing are inconsistent in places (e.g., footer rules, `.community-logos`, `nav.pagination`).
- **Stray formatting:** The label selector group (`.theme-metadata-label` followed by a line break before `{`) is valid but inconsistent with the rest of the file.
- **Unused or unclear rules:** `.flex-item-right img { margin-top: 100px }`, `.sub-menu { display: none }`, `.quicklinks ul { list-style: disclosure-closed }` (limited browser support), and `.sub-menu` / breadcrumb rules should be reviewed to confirm they are still needed.
- **Accessibility:** Tab labels are small (`0.7rem`) and the active/hover states rely on color and border changes; focus styles for the hidden radio-based tabs are not defined. The `.top` button uses `13px` text on a red background; verify contrast. Several legends use `0.65rem` gray (`#717171`) italic text.

---

## Future Improvements

- Consolidate duplicate `.person-*` / `.pub-*` / `.theme-*` styles into shared classes (e.g., `.item-header-grid`, `.item-dates`, `.item-alt-names`, `.item-metadata-label`).
- Remove duplicate blockquote and `.essay-attribution` rules.
- Fix `a { color: #black; }` and decide on a single link hover color.
- Define CSS custom properties for repeated values (`--color-accent: #920b0b`, `--color-bg-panel: #f4efef`, `--color-border: #ccc`, `--font-body`, `--font-ui`).
- Replace hard-coded facet ID selectors with a more stable hook (a class or a `data-` attribute applied via template).
- Move the `.download-cta` icon to a local asset or inline SVG over HTTPS.
- Add `:focus-visible` styles for tabs, buttons, and links; verify color contrast for small text.
- Refactor the tabs to support any number of tabs (e.g., via `<details>` / JS, or a scoped class-based approach).
- Standardize breakpoints (e.g., 480 / 768 / 1024 / 1400) and avoid the 800px overlap.
- Reduce `!important` usage by increasing specificity in a controlled way or relying on theme options.
- Group the stylesheet with clear section headers and consistent formatting (indentation, spacing).
- Remove dead rules (hidden breadcrumbs styling, unused `.sub-menu`, etc.) after confirming they are not needed.
- Consider splitting into multiple files (base, layout, components, item pages, faceted browse) if the platform allows.

---

## Testing Checklist

Before deployment, verify:

- No visual regressions
- Responsive layouts function correctly
- Forms remain usable
- Navigation functions correctly
- Images and media display properly
- Accessibility requirements are maintained
- Cross-browser testing completed (if applicable)

**Additional checks for this site:**

- Home page hero banner and CTA button display correctly at desktop, 1400px, and mobile widths
- Static-block pages (900px max width) and full-width `.site-page-*` pages keep correct padding and background
- Blockquotes display correctly, including legacy verse with `<nobr>` (no stray line breaks or decorative quote mark)
- Item pages for Theme, Person, Publication, Text, Letter, and Journal render header grids and metadata correctly, with and without images
- Person page tabs: switching, disabled tabs, count badges (`.number`), and horizontal scroll on mobile
- Sender / recipient / mention toggle lists open and close
- Seward Authored Books table and book grid scroll and align properly; sticky header works
- Faceted browse: sort options hidden, dropdown chevrons render, facet legends display, pagination and permalink button styling, mobile stacking
- Lightbox caption, counter, and close button positioning
- Footer layout and community logos at all widths; footer image scales on mobile
- Back-to-top button does not overlap content or other controls
- `:has()` behavior verified in target browsers

---

## Maintenance Notes

When making CSS changes:

- Reuse existing styles when possible.
- Remove unused styles when identified.
- Favor responsive design patterns.
- Avoid overly specific selectors unless required.
- Document significant design or architectural decisions.

**Site-specific guidance:**

- Check whether a rule already exists for `.person-*`, `.pub-*`, or `.theme-*` before adding a new one; prefer shared classes.
- Keep new page-specific rules grouped with the existing `.site-page-*` lists, and update both the desktop and `max-width: 800px` lists when adding a full-width page.
- Add a new entry to the Change Log (with date, developer, reason, files, and classes) for every significant change.
- Re-check the hard-coded facet IDs and page slugs after any Omeka S module, theme, or content restructure.
