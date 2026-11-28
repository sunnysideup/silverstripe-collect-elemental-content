# Final review

## Fixed
- src/Extensions/SiteTreeContentWriter.php: replaced `$this->owner` with the local `$owner` (`getOwner()`), as the direct property is not reliable in SS6 extensions.
- src/Extensions/SiteTreeContentWriter.php: HTML-escaped element titles in generated anchor links (XSS hardening).
