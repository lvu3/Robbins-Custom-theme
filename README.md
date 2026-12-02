# Robbins Custom Theme for Omeka S
## Robbins Library Digital Projects (RLDP)

## Overview

The **Robbins Custom Theme** is a customized Omeka S theme developed for Robbins Library Digital Projects (RLDP).

This repository is based on the [Freedom S theme](https://github.com/omeka-s-themes/freedom), developed by the Omeka team. It extends the original theme with custom PHP, HTML, CSS, and JavaScript functionality to support the specific content presentation and metadata requirements of RLDP.

The primary customization is a collection of item-display overrides located in:

```text
view/omeka/site/item/
```

These overrides provide item-type-specific display templates for RLDP content while preserving the standard Omeka S page structure and theme behavior.

The item-display architecture was refactored from a single large `show.phtml` file into separate templates. This approach improves maintainability, simplifies troubleshooting, and reduces the risk of introducing errors when making future changes.

For detailed technical architecture, Omeka-specific implementation notes, maintenance guidance, and regression testing information, see the [RLDP Item Display Developer Guide](docs/RLDP-item-display-developer-guide.md).

---

## Technology Stack

- PHP
- Omeka S
- Omeka S Theme Framework
- Omeka API
- HTML
- CSS / Sass
- JavaScript

---

## Repository Structure

The repository follows the standard Omeka S theme directory structure.

```text
Robbins-Custom-theme/
│
├── asset/
│   ├── css/
│   ├── js/
│   └── img/
│
├── config/
│   └── theme.ini
│
├── docs/
│   ├── RLDP-item-display-developer-guide.md
│   └── CSS-GUIDE.md
│
├── view/
│   ├── common/
│   └── omeka/
│       └── site/
│           └── item/
│               ├── show.phtml
│               ├── helpers.php
│               └── item-display/
│                   ├── creator.phtml
│                   ├── genre.phtml
│                   ├── image.phtml
│                   ├── publication.phtml
│                   ├── text.phtml
│                   └── theme.phtml
│
├── sass/
│
├── README.md
└── LICENSE
```

*Note: The structure above highlights the primary files and directories relevant to the theme and custom item displays. Additional files may exist.*

---

## RLDP Custom Item Displays

### Architecture

The custom item-display system provides separate display templates for different RLDP item types.

The high-level display flow is:

```text
Item Request
     ↓
show.phtml
     ↓
helpers.php
     ↓
Item-Type Display Template
     ↓
Rendered Page
```

### Key Components

| File | Responsibility |
|---|---|
| `show.phtml` | Identifies the item type and routes the request to the appropriate display template. |
| `helpers.php` | Provides shared utility functions for metadata formatting, linked resources, and relationship processing. |
| `creator.phtml` | Displays creator records. |
| `genre.phtml` | Displays genre records. |
| `image.phtml` | Displays image records. |
| `publication.phtml` | Displays publication records. |
| `text.phtml` | Displays text records. |
| `theme.phtml` | Displays character, creature, motif, and place records. |

### Item-Type Routing

Routing is currently based on RLDP item sets.

| Item Type | Display Template |
|---|---|
| Character | `theme.phtml` |
| Creator | `creator.phtml` |
| Creature | `theme.phtml` |
| Genre | `genre.phtml` |
| Image | `image.phtml` |
| Motif | `theme.phtml` |
| Place | `theme.phtml` |
| Publication | `publication.phtml` |
| Text | `text.phtml` |

The `show.phtml` template identifies the appropriate RLDP item set and loads the corresponding display template.

Characters, Creatures, Motifs, and Places share the same display implementation because their metadata structures are substantially similar.

---

## Custom Display Functionality

### Creator Display

The creator template handles:

- Creator metadata.
- Name variants and pseudonyms.
- Biography and bibliography.
- Related works.
- Contributor-role displays.
- Essay attribution.

### Genre Display

The genre template handles:

- Genre metadata.
- Related texts.
- Related publications.

### Image Display

The image template handles:

- Image display and rendering.
- Image metadata.
- Related artists.
- Related publications.

### Publication Display

The publication template handles:

- Publication metadata.
- Contributor information.
- Publication citation display.
- Related texts.
- METS URL redirects.

### Text Display

The text template handles:

- Bibliographic metadata.
- Indexing metadata.
- Parent publication relationships.
- Date inheritance.
- Full-text display.
- METS URL redirects.

### Theme Display

The theme template handles four RLDP item types:

- Character
- Creature
- Motif
- Place

Its functionality includes:

- Essay displays.
- Image displays.
- Bibliographies.
- Related texts and publications.

---

## Configuration and Shared Resources

### Shared Helpers

The `helpers.php` file provides shared functions used throughout the custom item-display templates.

Current functionality includes:

- Date formatting for RLDP metadata.
- Linked-resource display helpers.
- Utility functions for relationship processing.

These helpers are loaded once by `show.phtml` and are available to all item-display templates.

When adding new functionality, consider whether it should be implemented as a shared helper rather than duplicating the same logic across multiple templates.

### Custom CSS

Custom styling is maintained in the Omeka S Theme CSS Editor and is not stored within the item-display directory.

For styling documentation and maintenance guidance, see:

[CSS-GUIDE.md](docs/CSS-GUIDE.md)

### Original Freedom S Functionality

The Robbins Custom Theme retains functionality inherited from the original Freedom S theme, including:

- Responsive page layouts.
- Configurable headers and footers.
- Navigation settings.
- Customizable logos and banners.
- Social media links.
- Media display settings.
- Resource tags.
- Browse page layout options.
- Theme color settings.

For additional information about inherited theme functionality, refer to the [original Freedom S repository](https://github.com/omeka-s-themes/freedom).

---

## Installation

### Requirements

The theme inherits the following requirements from Freedom S:

- Omeka S 4.2.0 or later.
- PHP 8.1 or later.

### Installing the Theme

1. Navigate to the `themes` directory in your Omeka S installation.

2. Clone this repository:

   ```bash
   git clone https://github.com/lvu3/Robbins-Custom-theme.git Robbins
   ```

3. Verify that the theme directory is located under:

   ```text
   omeka-s/
   └── themes/
       └── Robbins/
   ```

4. Log in to the Omeka S administrative dashboard.

5. Navigate to the appropriate site's **Site Settings → Theme** section.

6. Select the Robbins Custom Theme and save your changes.

---

## Development and Maintenance

### Modifying Item Templates

When making changes to RLDP item displays, work primarily within:

```text
view/omeka/site/item/
```

Before modifying a template:

- Review the existing PHP implementation.
- Check whether shared functionality already exists in `helpers.php`.
- Review the corresponding original Omeka S template when necessary.
- Preserve existing metadata and relationship processing.
- Test the affected item types after making changes.

The original Omeka S item templates can be found in the Omeka S application directory:

```text
application/view/omeka/site/item/
```

Theme-level templates override the corresponding default Omeka S view templates.

### Updating CSS and Sass

For developers working with Sass, Node.js and npm are required.

Install dependencies from the theme root directory:

```bash
npm install
```

Available development tasks include:

```bash
npm run start
```

Starts the development watcher and recompiles Sass files when changes are detected.

```bash
gulp css
```

Compiles the current Sass/CSS files.

```bash
gulp css:watch
```

Watches Sass files and recompiles CSS when changes are detected.

### Version Control and Upstream Updates

This repository is maintained separately from the original Freedom S theme.

When incorporating changes from Freedom S or Omeka S:

1. Review the upstream changes.
2. Identify modifications affecting customized item templates.
3. Compare the original and customized template files.
4. Merge updates carefully to preserve RLDP-specific functionality.
5. Test the theme before deploying changes to production.

**Important:** Avoid replacing the entire `view/omeka/site/item/` directory with upstream files without first reviewing the custom modifications.

---

## Testing and Regression Checklist

After making changes to item-display functionality, verify the following:

- [ ] Pages load without PHP errors.
- [ ] Metadata displays correctly.
- [ ] Empty metadata does not create blank labels.
- [ ] Related-resource links function correctly.
- [ ] Dates display correctly.
- [ ] Text date inheritance works.
- [ ] Lists remain properly sorted.
- [ ] Image and no-image layouts render correctly.
- [ ] Responsive layouts function properly.
- [ ] METS redirects continue working as expected.

Test multiple item types whenever shared helpers or routing logic are modified.

For additional technical testing guidance, refer to the [RLDP Item Display Developer Guide](docs/RLDP-item-display-developer-guide.md).

---

## Future Improvements

Potential areas for future development include:

- Review and remove unused helper functions where appropriate.
- Consider replacing project-specific item-set routing with Resource Template-based routing.
- Continue improving shared helper functions to reduce duplicated code.
- Expand regression testing as additional item-display functionality is introduced.

---

## Related Documentation

- [RLDP Item Display Developer Guide](docs/RLDP-item-display-developer-guide.md)
- [CSS Guide](docs/CSS-GUIDE.md)
- [Omeka S Documentation](https://omeka.org/s/docs/user-manual/)
- [Freedom S Theme Repository](https://github.com/omeka-s-themes/freedom)
- [Robbins Custom Theme Repository](https://github.com/lvu3/Robbins-Custom-theme)

---

## Credits and Acknowledgments

This theme is based on [Freedom S](https://github.com/omeka-s-themes/freedom), developed by the Omeka team.

Additional PHP, HTML, CSS, and JavaScript customizations were developed to support the content presentation and metadata requirements of Robbins Library Digital Projects.

- **Original Theme:** Freedom S
- **Platform:** Omeka S
- **Custom Project:** Robbins Library Digital Projects (RLDP)
- **Repository:** [Robbins Custom Theme](https://github.com/lvu3/Robbins-Custom-theme)

Please refer to the repository's LICENSE file for applicable licensing and redistribution terms.

---

## Contacts

**Business Owner:**  
Robbins Library

**Technical Lead:**  
Digital Initiatives / Digital Scholarship

**Support Team:**  
Digital Initiatives / Digital Scholarship
