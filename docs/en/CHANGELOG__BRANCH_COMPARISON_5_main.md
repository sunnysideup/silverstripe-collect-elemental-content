# Breaking changes: 5 -> main

Compared: `5` (a2d4e59) -> `main` (221a39d), generated 2026-12-07.

## Summary

The module now requires Silverstripe framework 6 and Elemental 6 only; support for Silverstripe 4 and 5 is dropped.

## Breaking changes

### PHP

- `Sunnysideup\CollectElementalContent\Extensions\SiteTreeContentWriter` now extends `SilverStripe\Core\Extension` instead of `SilverStripe\CMS\Model\SiteTreeExtension`. Code that relies on the old parent class or its methods may break. Check any subclasses or custom hooks and adapt them to the `Extension` API (the rename itself follows the framework 6 change).
- Anchor link output in the generated `Content` changed: element titles are now HTML-escaped with `htmlspecialchars()`. Titles that contained HTML or special characters will now be rendered escaped.
- The private constants `BASE_UNSEARCHABLE_FIELDS` and `BASE_UNSEARCHABLE_TYPES` now use typed constants (`const array`), which requires PHP 8.3 or higher.

### Composer

- `silverstripe/framework` constraint changed from `^4.0 || ^5.0` to `^6.0`. Sites on Silverstripe 4 or 5 cannot install this branch. Upgrade to Silverstripe 6 first.
- `dnadesign/silverstripe-elemental` constraint changed from `^4.0 || ^5.0` to `^6.0`. Upgrade Elemental to 6.
- The code uses typed class constants, so PHP 8.3+ is effectively required, although `composer.json` does not declare it (unconfirmed).
