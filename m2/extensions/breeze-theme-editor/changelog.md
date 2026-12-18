---
layout: default
title: Changelog
description: Recent updates in Breeze Theme Editor for Magento 2
keywords: breeze theme editor changelog, breeze theme editor updates
category: Breeze Theme Editor
---

# Changelog

### Version 1.3.1

> Dec 18, 2026

 - Fixed saving colors with transparency, colors picked from the theme palette, and font roles. Before, saving such a change showed an "Invalid color format" error and nothing was saved, so the change was visible in the editor preview but never reached your storefront.
 - Semi-transparent colors now look the same on your storefront as in the editor preview.
 - After a page reload, the editor no longer marks colors you did not touch as changed.
 - The color swatch of a background setting is no longer empty after switching between a gradient and a solid color.
 - "Reset published modifications to defaults" now takes effect on your storefront right away. Before, the old look could stay for up to a day unless the cache was cleared.

### Version 1.3.0

> Dec 9, 2026

 - The editor preview keeps working in a browser tab you leave open all day. Before, after about 8 hours, opening another page in the preview or in Content Builder / Layout Builder showed the "not connected" notice until you reopened the editor.
 - Security: Low — the preview's private access key no longer stays in the address of preview pages, so analytics and visitor-recording tools on your storefront do not collect it.

### Version 1.2.1

> Dec 8, 2026

 - Fixed the editor sometimes saving changes to a different store view or website than the one shown in the preview. When you open the editor on a store view, the settings panel now follows that store view instead of the scope you used last time, and keeps your choice after a page reload.

### Version 1.2.0

> Dec 7, 2026

 - Theme developers can now give an on/off switch its own two values, for example "hidden" and "visible", instead of only on and off.
 - Security: Medium — changes that go live on your storefront now always require the "Publish Changes" permission.
 - Security: Medium — improved protection of the admin access key the editor uses; it is no longer kept in the browser after you leave the editor.
 - Security: Medium — unpublished preview values can no longer reach your visitors through cached parts of a page, and preview access ends as soon as an admin loses editor access.
 - Security: Low — values entered in the editor are now checked the same way when saving, importing and previewing.
 - Security: Low — publication history no longer shows admins' email addresses.
 - Security: Low — the developer test page is no longer available on live stores, and test files are no longer part of the package.
 - Each admin now previews only their own unpublished changes, not those of other admins.
 - Child themes: settings inherited from the parent theme now work in import and live preview, and show the parent theme's default when nothing is saved.
 - The editor now warns when the preview loses its connection after a slow page load, instead of silently ignoring your changes.
 - Preview pages keep all of your store's security headers when the store sends more than one.
 - Live preview keeps working when a JavaScript optimizer rebuilds the page's script tags.

**Please note:** values for settings that the theme does not define, or that do not match the setting's type, are no longer saved. The editor itself is not affected; this only matters for direct API integrations.

### Version 1.1.0

> Dec 4, 2026

 - Theme Editor now works for store views that use their own domain, for example a second brand on its own website. Before, the settings panel stayed empty for such store views.
 - Live preview of settings that change page content, not only colors, also works for store views on their own domain.
 - Colors written in the modern `oklch()` format are now accepted in color palettes, color settings, presets and imports.
 - Fixed font palette choices not appearing on the storefront after publishing.

**Please note:** if your web server, CDN or firewall adds its own rule that stops pages from being shown inside another page (`X-Frame-Options`), allow your admin address in it, otherwise the preview stays blank. Magento's own setting is handled automatically.

### Version 1.0.18

> Oct 28, 2026

 - Fixed color fields showing `#000000` when no saved value exists and the default references a palette property such as `--subtle-color`. Palette defaults and runtime values now resolve correctly, including properties without the `--color-` prefix and reset flows for color and background fields.

### Version 1.0.17

> Oct 8, 2026

 - Security: Medium — strengthened validation and safe rendering of theme settings and color palette values.
 - Security: Medium — improved authorization for palette and live preview operations.
 - Security: Medium — improved safe rendering of values in the editor panel.
 - Security: Low — improved error handling in the editor and generated stylesheets.
 - Fixed extracting the clean page path from the iframe URL when the layout builder is used.

**Upgrade note:** permission requirements for palette changes have changed; review relevant administrative roles after updating. Custom values may render differently because of stricter output handling.

### Version 1.0.16

> Sep 7, 2026

 -  Fixed `Unable to determine theme for scope default / scopeId 0` on installs where the theme is assigned per store view only — Default and Website scopes now fall back to the theme of the store view they preview.
 -  Fixed the fallback picking a disabled or unrelated store view, which could let the editor save settings for one theme while the preview rendered another.
 -  Improved the error message when no theme is assigned anywhere — it now names the cause and the fix (assign a theme in Content > Design > Configuration, then flush the config cache).

### Version 1.0.15

> Sep 2, 2026

 -  Added a configurable GraphQL authorization header (Stores > Configuration > Swissup > Breeze Theme Editor > General Settings > GraphQL Authorization Header). On sites behind HTTP Basic Auth the browser asked for the Basic Auth password on every request and no correct password stopped it; moving the admin token to a custom header (e.g. `X-Bte-Authorization`) resolves the conflict. Default is `Authorization` — no change for existing installs.

### Version 1.0.14

> Aug 31, 2026

 -  Raised the minimum `swissup/module-core` version to 1.13.1.

### Version 1.0.13

> Jul 31, 2026

 -  Added the `COLOR_BACKGROUND` field type — a color field that accepts either a solid color or a CSS gradient, with a gradient editor (linear/radial, draggable stops, presets, palette colors) in the admin.

### Version 1.0.12

> Jul 27, 2026

 -  Fixed invalid `magento/framework` version constraint (`^2.4`) that broke `composer update` on recent Magento releases — now `^103.0` for Magento 2.4.4–2.4.9.

### Version 1.0.11

> Jul 14, 2026

 -  Fixed Theme Editor menu redirecting to an error page in Commerce/Enterprise setups with admin website-scope restrictions.
 -  Added per-field icon to highlight elements affected by a CSS var.

### Version 1.0.10

> Jul 8, 2026

 -  Fixed status detection treating a cached empty status map as a valid cache entry.
 -  Migrated unit tests off APIs removed in PHPUnit 10-12 while keeping PHPUnit 9.6 compatibility.

### Version 1.0.9

> Jun 23, 2026

 -  Fixed misleading GraphQL errors when `.htaccess` Basic Auth blocks the endpoint with 401 — now detected and reported clearly.

### Version 1.0.8

> Jun 4, 2026

 -  Fixed palette swatches not restored visually after page reload in draft mode.
 -  Fixed palette section header badges (Changed N / Reset) not restored after page reload in draft mode.

### Version 1.0.7

> Jun 4, 2026

 -  Added raw CSS injection for code fields without `property`.
 -  Added preview iframe reload via cookie override for PHP-only field changes.
 -  Fixed session expiry during CSS load — login toast is shown instead of a silent failure.
 -  Fixed live preview to update the `--preview-color` variable instead of `background-color`.
 -  Fixed cache handling after Publish/Rollback — clean cache types instead of invalidating them.
 -  Synced JS GraphQL selection sets with the schema.
 -  Enabled the module by default.
 -  Fixed Marketplace EQP errors.

### Version 1.0.6

> May 29, 2026

 -  Removed `notifyUsers` field from the Publish GraphQL input.

### Version 1.0.5

> May 28, 2026

 -  Added `media` property support with device switcher integration.
 -  Added ref-sync module for live two-way field synchronization.
 -  Fixed live preview to respect the CSS selector and propagate `data-selector` to all field templates.
 -  Fixed setup patches to use prefix-aware table name resolution.
 -  Added number field styles to the Theme Editor panel.

### Version 1.0.4

> May 20, 2026

 -  Fixed missing `suggestPublicationTitle` in the GraphQL client.

### Version 1.0.3

> May 15, 2026

 -  Added Magento 2.4.9 compatibility — replaced `Zend_Cache` constants with strings.

### Version 1.0.2

> May 12, 2026

 -  Updated `swissup/module-logger` dependency to `^2.0` and removed it from the module sequence.

### Version 1.0.0

> April 30, 2026

 -  Added Breeze Layout Builder integration.
 -  Added `BteLogger` with structured server-side logging via `swissup/module-logger`.
 -  Added checkerboard background for transparent colors in the color picker preview.
 -  Replaced `window.confirm`/`window.prompt` with Magento UI modal dialogs.
 -  Added `values[]` array to all GraphQL mutation payloads.
 -  Replaced `setTimeout` calls with `Bsync` promises for reliable async sequencing.
 -  Fixed form accessibility warnings in the Theme Editor panel.
 -  Extracted `base-palette-renderer.js` — deduplicated accordion, badge updates, and escape helpers across palette renderers.
 -  Extracted `ToolbarUrlProvider` — moved URL-building logic out of `AdminToolbar`.
 -  Extracted `ColorPipeline` — replaced static `ColorConverter` calls in `CssGenerator`.
 -  Decomposed `AbstractConfigResolver` into dedicated `Formatter` classes.
 -  Replaced magic numbers and strings with named constants across JS modules.
 -  Removed unused `.bte-control-group` legacy CSS block and dead `url-builder.js` methods.
 -  Translated all remaining Ukrainian inline comments to English.

### Version 1.0.0-beta.4

> April 16, 2026

 -  Fixed GraphQL coercion errors on save: JS client still sent removed
    `autoPublish`/`publicationTitle` fields to `SaveBreezeThemeEditorValues`
    after they were dropped from the schema in beta.3 — closes #15.
 -  Fixed `StoreManagerInterface` regression introduced during css-var shim
    cleanup: dependency was accidentally made nullable again, silently breaking
    the `stores → websites → default` scope inheritance chain.
 -  Removed `css_var` backward-compat shims (breaking): all installed Breeze
    themes use `property` exclusively. Removed from `CssVariableBuilder`,
    `AbstractConfigResolver`, `PaletteProvider`, `PaletteResolver`,
    `SavePaletteValue`, `SaveBreezeThemeEditorPaletteValueInput` GraphQL schema,
    and JS panel handlers (`settings-editor.js`, `css-preview-manager.js`).
 -  Removed dead GraphQL input fields: `autoPublish`/`publicationTitle` from
    `SaveBreezeThemeEditorValuesInput` and `notifyUsers` from
    `PublishBreezeThemeEditorInput` — never read by any resolver.
 -  Removed 10 speculative Collection query-builder methods (`Value`,
    `Status`, `Changelog`) — all access goes through SearchCriteria API.
 -  Eliminated `window.breezeThemeEditorConfig` global: split into two AMD
    closure singletons — `config-manager.js` (static readonly config) and
    `scope-manager.js` (runtime scope/theme state). 14 JS files migrated.
 -  Added `ResolverAclGuardrailTest` — security guardrail enforcing all 22
    GraphQL resolvers implement `BreezeResolverInterface`; added `SECURITY NOTE`
    to `AclAuthorization::beforeResolve()` explaining the silent-bypass risk.
 -  Extracted `CssGenerator::EMPTY_CSS_OUTPUT` constant and
    `hasRealCssContent()` static method — replaced 4 hardcoded `:root {}\n`
    literals across 4 files.
 -  Extracted `StatusCode::draftUserId()` / `draftUserIdForSave()` static
    helpers — removed 7+ inline ternary duplications across resolvers and
    services.
 -  Extracted `PublishService::applySnapshot()` private helper and unified
    `saveChangelog` / `saveChangelogFromOld` into a single method.
 -  Extracted `ValueRepository::toRow()`, `AdminUserLoader::buildUserData()`,
    `ConfigProvider::mergeById()` private helpers to eliminate code duplication.
 -  Added per-request memoisation to `ThemeResolver::loadTheme()` — eliminates
    redundant DB queries in `getThemeInfo`, `hasParentTheme`,
    `getParentThemeId`, `buildThemeHierarchy`.
 -  Removed empty `FrontendPageUrlProvider` class and its `di.xml` preference
    entry — parent `PageUrlProvider` works identically for frontend context.
 -  Removed deprecated `hexToRgb`/`rgbToHex` wrapper methods from
    `palette-manager.js`, `.permission-notice` CSS block, and no-op tooltip
    stub from `_utilities.less`.
 -  Applied DRY refactoring across JS panel handlers: extracted
    `_handleFieldAction` (base.js), `_applyConfig` (settings-editor.js),
    `_traverseScopes` (scope-selector.js), `_extractErrorMessage`
    (action-executor.js); removed `preview-manager.js` `_injectCSS` duplicate.

### Version 1.0.0-beta.3

> April 8, 2026

 -  Fixed critical bug: scope chain was broken on production when `StoreManagerInterface`
    was missing from `ValueInheritanceResolver` DI wiring — store view values were
    not inheriting from default/website scope correctly.
 -  Fixed iframe proxy URL being incorrectly saved as the frontend page URL.
 -  Fixed URL restoration to use `FrontNameResolver` for admin path detection.
 -  Fixed category and product page URLs to use URL rewrites in page selector.
 -  Fixed `uenc` encoding for iframe URL path param to survive Cloudflare.
 -  Fixed panel accordion sections with no rendered fields now hidden correctly.
 -  Fixed CSS scope passed to `CssManager.init` to prevent null mode on default scope.
 -  Fixed admin category URL fallback using cascading category lookup.
 -  Introduced `configManager` as single source of truth for `scope`/`scopeId`/`themeId`.
 -  Introduced `publication-state` singleton as single source of truth for current status.
 -  Extracted URL restoration logic into dedicated `url-restoration` AMD module.
 -  Unified `panel/css-manager` and `editor/css-manager` into a single stateless module.
 -  Removed unused PHP methods across 8 classes (dead code cleanup).

### Version 1.0.0-beta.2

> March 19, 2026

 -  Added multi-scope support (Default / Website / Store View) with full inheritance chain.
 -  Added color palette system with palette picker and opacity (hex8) support.
 -  Added font palette system with role-based font assignments.
 -  Added `font_picker` field type with local font support.
 -  Added `spacing` field type (4-sided padding/margin control).
 -  Added `repeater` field type for dynamic lists.
 -  Added `HEADING` field type for section separators.
 -  Added live search in settings panel.
 -  Added publication selector with rollback, discard, and Live badge.
 -  Added scope selector with URL and cookie persistence (F5 restore).
 -  Added Phosphor Icons support for navigation and config sections.
 -  Added Content Builder integration.
 -  Added Toastify notifications.
 -  Added `inheritParent` flag for theme config inheritance control.
 -  Added Import/Export support.
 -  Added Preset system (quick theme switching, Light/Dark modes).
 -  Moved Theme Editor menu to Swissup > Breeze.
 -  Fixed import/export key mismatch (`importedCount`/`skippedCount`).
 -  Fixed validation service type mismatch on import.
 -  Fixed dead observer `SetThemePreviewCookie` — moved to frontend context.
 -  Fixed invalid URI schema in `etc/frontend/di.xml`.

### Version 1.0.0-beta.1

> February 26, 2026

 -  Initial beta release.
 -  Live preview with instant CSS variable updates.
 -  Draft/Publish workflow with publication history and rollback.
 -  Admin-based authentication (no separate token endpoint).
 -  14 field types: color, text, textarea, number, range, select, toggle, code,
    color_scheme, social_links, icon_set_picker, image_upload.
 -  Theme inheritance via `settings.json` with parent config merging.
 -  GraphQL API for all editor operations.
 -  Multi-store architecture foundation.
