# Upgrade to Silverstripe CMS 6

## Requirements

⚠️ BREAKING CHANGE: Silverstripe 4 and 5 are no longer supported. Update your project to:

- `silverstripe/framework`: `^6.0`
- `dnadesign/silverstripe-elemental`: `^6.0`

Remove the old `^4.0 || ^5.0` constraints from any project-level requirements that pin this module.

## API changes

### `SiteTreeContentWriter` no longer extends `SiteTreeExtension`

⚠️ BREAKING CHANGE: `SilverStripe\CMS\Model\SiteTreeExtension` was removed in SS6. `Sunnysideup\CollectElementalContent\Extensions\SiteTreeContentWriter` now extends `SilverStripe\Core\Extension`.

- If you subclass `SiteTreeContentWriter`, make sure your subclass is compatible with the `Extension` base class. Update any method signatures that relied on `SiteTreeExtension` hooks.
- Use `$this->getOwner()` instead of `$this->owner` in your own subclasses or extensions of it.
- The existing `_config/config.yml` registration is unchanged, so no config change is needed.

**🚨 CRITICAL REVIEW REQUIRED: Confirm that `onBeforeWrite()` still fires on your pages. `SiteTreeExtension` was the base class that declared this hook. Check that the search content is still written to `Content` on save. The diff does not show any test coverage for this.**

## Behaviour changes

### Anchor link titles are now HTML-escaped

Element titles in the generated `<a id="e{ID}">…</a>` anchor links are now passed through `htmlspecialchars()`. Titles containing `&`, `<`, `>` or quotes will be rendered escaped. This is an XSS hardening. Review any search result templates or tests that expect raw HTML in these titles.

## Other

- `composer.json`: `suggested` changed from `{}` to `[]` (formatting only).
- `.gitignore`: added `.agents/`.
