# RLDP Custom Item Displays — Overview

For detailed technical architecture, Omeka-specific implementation notes, maintenance guidance, and regression testing information, see [RLDP Item Display Developer Guide](docs/RLDP-item-display-developer-guide.md).


## Overview

This project contains custom Omeka S item-display overrides for Robbins Library Digital Projects (RLDP).

The customization provides item-type-specific display templates for RLDP content while preserving the standard Omeka page structure and theme behavior.

The display architecture was refactored from a single large `show.phtml` file into separate templates to improve maintainability, simplify troubleshooting, and reduce risk when making future changes.

\---

## Technology Stack

* PHP
* Omeka S
* HTML/CSS
* Omeka API

\---

## Architecture

High-level display flow:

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

* `show.phtml` - Item routing and display dispatch
* `helpers.php` - Shared utility functions
* `creator.phtml` - Creator records
* `genre.phtml` - Genre records
* `image.phtml` - Image records
* `publication.phtml` - Publication records
* `text.phtml` - Text records
* `theme.phtml` - Character, Creature, Motif, and Place records


\---

## Project Structure

```text
item/
├── show.phtml
├── helpers.php
└── item-display/
    ├── creator.phtml
    ├── genre.phtml
    ├── image.phtml    
    ├── publication.phtml
    ├── text.phtml
    └── theme.phtml
```

\---

## Setup

### Display Routing

Current routing is based on RLDP item sets:

|Item Type|Display File|
|-|-|
|Character|theme.phtml|
|Creator|creator.phtml|
|Creature|theme.phtml|
|Genre|genre.phtml|
|Image|image.phtml|
|Motif|theme.phtml|
|Place|theme.phtml|
|Publication|publication.phtml|
|Text|text.phtml|





`show.phtml` identifies the appropriate RLDP item set and loads the matching display template.

Characters, Creatures, Motifs, and Places share the same display implementation because their metadata structures are substantially similar.

\---

## Configuration

### Shared Helpers

`helpers.php` currently provides:

* Date formatting for RLDP metadata
* Linked-resource display helpers
* Utility functions for relationship processing

These helpers are loaded once by `show.phtml` and are available to all item display templates.

### Custom CSS

Custom styling is maintained in the Omeka S Theme CSS Editor and is not stored within this directory.

See `CSS-GUIDE.md` for styling documentation.

\---

## Customizations

### Creator Display

Handles:

* Creator metadata
* Name variants and pseudonyms
* Biography and bibliography
* Related works
* Contributor-role displays
* Essay attribution

### Genre Display

Handles:

* Genre metadata
* Related texts
* Related publications

\---

### Image Display

Handles:

* Image display 
* Image metadata
* Related artists
* Related publications

\---

### Publication Display

Handles:

* Publication metadata
* Contributor information
* Publication citation display
* Related texts
* METS URL redirects

### Text Display

Handles:

* Bibliographic metadata
* Indexing metadata
* Parent publication relationships
* Date inheritance
* Full-text display
* METS URL redirects

### Theme Display

Handles:

* Character
* Creature
* Motif
* Place

Includes:

* Essays
* Images
* Bibliographies
* Related texts and publications



## Testing

After any display-related change, verify:

* Pages load without PHP errors
* Metadata displays correctly
* Empty metadata does not create blank labels
* Related-resource links function correctly
* Dates display correctly
* Text date inheritance works
* Lists remain properly sorted
* Image and no-image layouts render correctly
* Responsive layouts function properly
* METS redirects continue working as expected

\---

## Future Improvements

* Review and remove unused helper functions if no longer needed.
* Item-set routing currently relies on project-specific item-set selection logic; this can be changed to Resource Template handling logic at some point if desired.

\---

## Related Documentation

* CSS-GUIDE.md
* Omeka S Theme Configuration
* Project Source Code

\---

## Contacts

**Business Owner:**
Robbins Library

**Technical Lead:**
Digital Initiatives / Digital Scholarship

**Support Team:**
Digital Initiatives / Digital Scholarship

