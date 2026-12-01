---
layout: default
title: Pagespeed Changelog
description: Pagespeed changelog
keywords: pagespeed changelog, pagespeed updates
category: Pagespeed
---

# Changelog

### Version 1.23.0

> December 1, 2026

#### Added

- **Limit how many other websites get a head start**: Pagespeed prepares connections to the websites your pages pull content from, so they load a moment sooner. A page that uses many of them — image servers, fonts, chat, reviews, analytics — can end up preparing a dozen, and every one that goes unused spends your visitor's bandwidth and battery for nothing. A new setting, *Stores › Configuration › Swissup › Pagespeed › Preload, Dns-prefetch and Preconnect › Max preconnect links*, caps the list: the domains you listed yourself come first, then the ones found in the page, and anything past the limit is dropped. It is set to 0 by default, which means no limit and no change for your store — a handful is usually right.

#### Fixed

- **Edits to your theme's critical CSS take effect again**: with Magento's *Minify CSS Files* setting on, changes to a critical CSS file in your theme never reached the live page. The copy published the last time your static files were deployed was used instead, and clearing the cache did not help. Your edited file is used again, and Pagespeed now compresses it before putting it into the page.

**Please note:** this update changes the module's internals, so your usual update routine must run *setup:upgrade* and *setup:di:compile*. If your store runs in developer mode, also clear the *generated* folder.

---

### Version 1.22.0

> November 30, 2026

#### Added

- **Speed up services that load from other websites**: tools like Google Tag Manager, chat widgets or analytics are started by scripts, so Pagespeed could not know about them in advance and never gave them a head start. You can now list them yourself in *Stores › Configuration › Swissup › Pagespeed › Preload, Dns-prefetch and Preconnect › Additional domains to preconnect*, one web address per line. Keep the list to the two or three that matter most on your pages — each one takes a little of your visitor's bandwidth.

#### Fixed

- **The head start Pagespeed prepares is no longer wasted**: Pagespeed starts connecting to other websites before your page asks for them, to save your visitors a moment. Those connections were prepared in a way most browsers could not reuse, so a second connection was opened anyway and the time was lost. Google PageSpeed Insights reported this as a warning about unused preconnects. They are now prepared correctly.
- **More of the services your pages use are given a head start**: anything served from a sub-address of your own store, such as *static.yourstore.com*, or from an address using a port other than the usual one, was skipped and got no head start at all. These are now included.

**Please note:** this update changes the module's internals, so your usual update routine must run *setup:upgrade* and *setup:di:compile*. If your store runs in developer mode, also clear the *generated* folder.

---

### Version 1.21.13

> November 25, 2026

#### Improved

- Internal improvements, no visible changes.

---

### Version 1.21.12

> November 25, 2026

#### Fixed

- Security: Low — *Enable debug mode* can now be returned to its safe default in the admin.
- Security: Low — improved safe handling of critical CSS when *Use built-in critical CSS feature* is on.
- Security: Low — the *Default Critical CSS* field now accepts only CSS.

**Please note:** if *Enable debug mode* was ever saved in your store, it stays on after this update. Open *Stores › Configuration › Swissup › Pagespeed › Main Section* and tick *Use system value* next to *Enable debug mode*, or set it to *No*. If saving Pagespeed settings then shows "Critical CSS contains HTML markup and was rejected", remove the HTML from *Critical CSS Settings › Default Critical CSS*.

---

### Version 1.21.11

> November 19, 2026

#### Fixed

- **Fixed scripts loading twice on some pages**: on some stores, a few scripts were added to the page twice. This could cause errors on the page and stop search analytics from working. Now each script is added only once.

---

### Version 1.21.10

> November 19, 2026

#### Fixed

- **Main product image shows up sooner on mobile**: with *Enable Responsive Support* turned on, phones downloaded the main product photo twice, first a small copy, then the full one. They now download it only once, so the product page looks ready sooner.

---

### Version 1.21.9

> November 17, 2026

#### Performance

- **Faster pages with many product images**: pages with lots of WebP images are prepared a little faster before they are cached. Nothing changes in how your pages look.

---

### Version 1.21.8

> November 11, 2026

#### Performance

- **Faster product, category and home pages**: PageSpeed prepares pages with many images faster before they are cached, especially when WebP is enabled. Your pages look exactly the same.

---

### Version 1.21.7

> November 10, 2026

#### Fixed

- **Fixed broken layout around some product images**: with the *Add picture tag* and *Replace WebP in inline JS* options enabled, a block with several images could show one of them in its old format and repeat part of its content. All images are now shown correctly and in WebP.
- **Faster pages with many WebP images**: pages with many WebP images are prepared several times faster before they are cached.

**Please note:** on rare pages where PageSpeed cannot safely tell where a change belongs, it now builds the page in a slower but safe way instead of guessing. No action needed.

---

### Version 1.21.6

> November 9, 2026

#### Fixed

- **Faster first load of product pages**: pages that are not cached yet are processed about a quarter faster.
- **Fixed optimizations landing in the wrong place**: on some pages PageSpeed could mistake the content after a script for part of that script and change the wrong elements. Scripts are now recognised exactly the way the browser reads them.

**Please note:** Magento's built-in page configuration blocks are no longer compressed, so pages become a few hundred bytes larger. No action needed.

---

### Version 1.21.5

> November 4, 2026

#### Fixed

- **Much faster first load of pages with many WebP images**: on a product page with about 80 WebP images, PageSpeed now needs less than a tenth of a second instead of more than half a second. Pages look exactly the same.

---

### Version 1.21.4

> November 3, 2026

#### Fixed

- **Faster first load of product pages**: PageSpeed no longer runs its internal self-checks on every page, only in debug mode. On the product page that reported the slowdown, this saved about half a second.

---

### Version 1.21.3

> October 27, 2026

#### Fixed

- **Pages with thousands of images are fast again**: category pages that show all products, brand pages with many logos, lookbooks and large image menus are now processed in a fraction of a second instead of several seconds.

---

### Version 1.21.2

> October 27, 2026

#### Fixed

- **Fixed very slow pages with thousands of links**: a large page such as an HTML sitemap could take up to 25 seconds to build and overload the server when search engine bots visited it. Such pages are now processed in under a second.
- **WebP images are back in the product gallery and Page Builder backgrounds**: since version 1.14.0 the *Replace WebP in inline JS* option had no effect, so gallery and Page Builder background images still loaded as JPG or PNG. They load as WebP again, which makes product pages faster on mobile.

---

### Version 1.21.1

> October 15, 2026

#### Fixed

- **Pages no longer show without styles while loading**: with Critical CSS enabled and *Use built-in critical CSS feature* off, the *Default Critical CSS* you entered never reached the page, so it briefly appeared unstyled. It is now added to the page.
- **Styles load normally on pages without critical CSS**: when no critical CSS is set, stylesheets are no longer delayed, so the page does not flash unstyled.
- Security: Low — improved safe handling of configured critical CSS.

**Please note:** stores with *Use built-in critical CSS feature* on, including Breeze themes, are not affected.

---

### Version 1.21.0

> October 9, 2026

#### Changed

- **Advanced JS Bundling moved to its own module**: the feature now comes as a separate module that is installed automatically with this update. Your existing settings keep working, and bundles are rebuilt automatically when their configuration changes.
- **Advanced JS Bundling is no longer turned on during installation**: tests on a live store showed it does not make pages appear faster and can even delay them. Turn it on only after testing your own pages.

**Please note:** after updating, ask your developer to run `rm -rf generated/code/Swissup/Pagespeed`, `bin/magento setup:upgrade` and `bin/magento cache:flush`.

---

### Version 1.20.1

> October 8, 2026

#### Fixed

- Security: Low — debug options are now disabled by default.
- Security: Low — strengthened critical CSS generation: secure connection and content validation.
- Security: Low — improved request handling for critical CSS generation in the admin.
- Security: Low — narrowed Content Security Policy rules on the storefront.

**Behaviour changes:** debugging must now be explicitly enabled, and critical CSS generation uses improved request protection.

---

### Version 1.20.0

> September 30, 2026

#### Added

- **Replace WebP in inline JS** *(#129, closes #126)*: New option `pagespeed/image/optimize_webp_js_replace` (default `1`) in the WebP group, shown when WebP and "Add picture tag" are both enabled. Turn it off to get a real `<picture>` fallback: `<img>` `src`/`srcset` and inline JS keep the original jpg/png, and the `.webp` URLs go only into `<source type="image/webp">`, so browsers without WebP support (Safari/iOS older than 14) load the original image. Without the picture tag the option is forced on, because `<img>` always gets the WebP URL and inline JS such as the Breeze gallery JSON has to match it. Images already inside a `<picture>` or without a WebP variant are left untouched when the option is off.
- **Improved WebP diagnostics**: debug reporting now helps identify eligible background images in inline styles and suggests compatible fallback styling.

#### Fixed

- **Lazy-load offset cached for the wrong device by FPC/Varnish** *(#127, closes #125)*: `LazyLoad::getOffset()` chose between `lazyload_mobile_offset` and `lazyload_offset` from the request User-Agent, but the optimizer runs before the full page cache stores the page and the cache does not vary by device. The first visitor after a purge chose the offset for everyone: a phone warming the cache lazy-loaded desktop above-the-fold images and hurt LCP, while desktop cache warmers made the mobile offset dead. The offset is now `pagespeed/image/lazyload_offset` for every visitor.
- **`<picture>` `<source>` losing `srcset` descriptors and `sizes`** *(#131, closes #130)*: With "Add picture tag" on, the module built one `<source>` from `src` and another from `srcset` with bare URLs, dropping the `w`/`x` descriptors and `sizes`. The `src` one came first and the browser always picked it, so every viewport loaded the smallest WebP: blurry images on desktop, responsive images effectively disabled. A single `<source type="image/webp">` is now emitted, from `srcset` when the `<img>` has one (URLs replaced in place, descriptors kept, `sizes` copied) and from `src` only otherwise. If any `srcset` candidate has no WebP variant, no `<source>` is added, so the `<img>` keeps choosing the right size in the original format.

**Behaviour changes:** `pagespeed/image/lazyload_mobile_offset` has no effect any more (kept for backward compatibility, marked deprecated in the admin). Stores with "Add picture tag" on get different `<picture>` markup: one `<source>` with descriptors and `sizes` instead of two. Defaults of the new WebP option keep the previous output. Flush the full page cache after updating.

---

### Version 1.19.3

> September 28, 2026

#### Fixed

- **WebP markup cached for the wrong browsers by FPC/Varnish** *(#124, closes #123)*: `Config::isWebPSupport()` decided from the request User-Agent (Chrome/Opera/Android/Firefox ≥ 65) whether to emit WebP markup, but the optimizer runs before the full page cache stores the page and the cache does not vary by User-Agent. The first visitor after a purge chose the variant for everyone: a bot, curl or Safari left all visitors on JPEG, and Chrome served `.webp` to every browser. WebP markup now depends only on the WebP config option.

**Behaviour changes:** with WebP enabled, every visitor gets WebP URLs in `<img>` and inline JS, including inside `<picture>` (kept for Breeze gallery compatibility). Browsers without WebP support (Safari/iOS older than 14) get no fallback; the option comments now say so. A separate "Replace WebP in inline JS" option that would allow a real `<picture>` fallback is tracked in #126.

---

### Version 1.19.2

> September 21, 2026

#### Fixed

- **WebP variant not served for images with uppercase extensions** *(#120)*: `UrlResolver::resolve()` lowercased the file extension before building the webp candidate filename, but the webp files generated on disk keep the original extension case (`HandGuard.JPG` → `HandGuard.JPG.webp`). The lookup for `HandGuard.jpg.webp` never matched the real file, so the webp version was silently skipped for any image uploaded with an uppercase extension. The resolver now checks both the original-case and lowercased extension when locating the webp file.

---

### Version 1.19.1

> September 11, 2026

#### Fixed

- **LCP image lazy-loaded on Argento/Breeze product pages** *(#119)*: The lazy-load optimizer skipped only two Luma class names, so the Argento/Breeze product main image (`main-image`), which is the LCP element, got `loading="lazy"` next to the theme's `fetchpriority="high"`. The LCP request was delayed and Lighthouse failed "Largest Contentful Paint image was lazily loaded". Images marked `fetchpriority="high"` are now never lazy-loaded, whatever the theme, and `main-image` joins the ignore list for themes that mark the LCP element without it.

---

### Version 1.19.0

> August 28, 2026

#### Added

- **Font preload budget: `Max font preloads` and `Never preload these fonts`** *(#117)*: Two new options in Stores > Configuration > Swissup > PageSpeed, Preload group (both depend on "Link Preload"). `Max font preloads` (`pagespeed/main/font_preload_limit`, default `0`) caps how many font hints the module generates from the stylesheets in one response; `Never preload these fonts` (`pagespeed/main/font_preload_ignore`) drops fonts whose url contains any of the listed substrings — one per line, matched case-insensitively — which is what decorative icon fonts need. Candidates are ranked by their effective `font-display`: render-blocking faces (`auto`, `block`) first, then `fallback`, then `swap`; `font-display: optional` is never preloaded, since the declaration already tells the browser it may skip the font. The budget is applied once per response, after every stylesheet has been through the improver, so the first stylesheet can no longer spend all of it. Explicit links from the admin's custom preload list are not candidates and are never dropped.

#### Fixed

- **Uncapped font preloads stretching the LCP image download** *(#117)*: Every `woff2` found in the merged stylesheets was preloaded, with no limit and no notion of whether the face blocks rendering. Measured on a live Argento product page, 138 KB of preloaded fonts plus an eager 219 KB footer PNG stretched a 68 KB LCP JPEG into a 3.1 s download; removing them took LCP from 3.83 s to 2.11 s on Slow 4G. Font preloading is now opt-in through `Max font preloads`, and the faces that do get the budget are the ones that actually block the paint.
- **`@font-face` url parsing dropping fonts, and aiming preloads at a nonexistent host** *(#117)*: The url() handling collapsed `//` to `/` and then prefixed `https://`, so a root-relative `/media/fonts/x.woff2` became `https://media/fonts/x.woff2` — a preload pointed at a host that does not exist. Quoted `url('…')` values kept their quotes and were rejected by url validation; the query string was stripped, so a cache-busted font hint never matched the real request and the file was downloaded twice; `#iefix`-style fragments defeated the extension sniff. Values are now unquoted, fragments dropped, queries kept, `data:` uris and non-`woff2` formats skipped, protocol- and root-relative hrefs left in the form the browser will request, and absolute urls mirrored to the protocol-relative form `Improver::process()` rewrites the delivered css to — otherwise the hint addresses a second url.
- **`@font-face` blocks mis-delimited by css comments** *(#117)*: The blocks were matched on the raw stylesheet, so a `}` inside a comment ended a face body early, and `font-display:` was detected with a bare substring test that also matched `font-family: 'font-display'` and urls containing the word. Faces are now delimited and read on a comment-masked copy of the stylesheet (comments blanked to spaces, so byte offsets still line up), `font-display` is only recognised at a declaration boundary, and the injected `font-display: swap` is spliced by offset instead of `str_replace` on the body text — which also rewrote an identical `@font-face` body elsewhere in the same file.
- **Font collection depending on which caller ran first** *(#117)*: Collecting preload candidates is now armed one-shot per `process()` call, so the css resolver plugin relocating urls in a merged stylesheet — long before any response exists to carry a preload link — no longer pushes candidates of its own.

**Behaviour changes:** fonts found in the stylesheets are no longer preloaded after an upgrade — `Max font preloads` defaults to `0`. Every preloaded font is a High priority request competing with the LCP image on the same connection, and with `font-display: swap` injected the fonts do not block rendering anyway, so the setting is opt-in: raise it to `1`–`2` for a weight you know renders above the fold. `Preload` gained a `Config` constructor argument, so run `bin/magento setup:di:compile` after updating.

---

### Version 1.18.8

> August 28, 2026

#### Fixed

- **Third-party script blocked by CORS after receiving a `crossorigin` hint** *(#115)*: `AddLinkPreload` added `crossorigin="anonymous"` to every resource hint whose host differed from the store's base url. That attribute switches the hint to a CORS-mode fetch, so a third-party file whose server sends no `Access-Control-Allow-Origin` had its response blocked by the browser — reported on `s.kk-resources.com/leadtag.js`. Even a permissive third party lost out: a CORS-mode hint never matches the no-cors `<script>` request, so the file was fetched twice. The host check was wrong in the other direction too — `@font-face` fetches in CORS mode even from the store's own domain, so every same-origin font hint was emitted without `crossorigin` and could not be reused by the real font request. `crossorigin` now depends on the asset type alone: fonts always, whatever host they come from; scripts, styles and images never — they mirror the origin element instead. An explicit `crossorigin` from the asset definition or from an existing link is preserved; the rule only governs adding one, and it applies both to newly created preload links and to the ones the theme or a tag manager already placed in `<head>`.

---

### Version 1.18.7

> August 25, 2026

#### Fixed

- **Category page still swapping product images after 1.18.3** *(#113, completes #100)*: The 1.18.3 fix hardened `AttributeBasedStrategy`'s `class`-attribute fallback, but `SmartTagStrategy` runs earlier in the replacement chain and was never touched — it picked the first element whose attributes cleared a 70% similarity score against the patch's `oldHtml`, with no check for a later, better (or exact) candidate. Product images in the same category grid share nearly every attribute (`class`, `style`, `loading`, `decoding`, `width`, `height`, `sizes`, `srcset`) and differ only in `src`/`alt`, comfortably clearing that threshold, so a patch meant for one image could still land on an earlier, unrelated one — reproducing the same symptom on a client site running 1.18.3+. `SmartTagStrategy` now scores every candidate and applies the best-scoring one only when it isn't tied with another at the same score.

---

### Version 1.18.3

> August 4, 2026

#### Fixed

- **Category page rendering two products with each other's image** *(#100)*: On a category grid the first two product images were rendered with each other's `<img>` tag — swapped `src` and `alt` — and only on the images that LCP marks with `fetchpriority="high"`. `AbstractImage::markImageAsProcessed()` wrote the `data-pagespeed-processed` marker through the raw `\DOMElement::setAttribute()` instead of the tracked document, so the DOM changed without a recorded patch. The later `Lcp` patch then had an `oldHtml` that no longer existed in the page, `PatchGrouper` left it as an orphan group, and `AttributeBasedStrategy` fell back to matching on `class="product-image-photo"` — shared by every product image — rewriting the first match. The broken markup was then stored in the full page cache, which is why it looked cache-related. The processed marker now lives in an `SplObjectStorage` registry keyed by node instead of in the DOM, and `AttributeBasedStrategy` tries `class` only as a last resort and skips it entirely when more than one element matches.
- **Remaining RequireJS bootstrap assets moved out of `<head>`** *(#101, completes #99)*: 1.18.2 protected three of the up to eight bootstrap assets Magento renders in `<head>`. The rest — `requirejs-min-resolver.js` (emitted on every store with JS minification on, i.e. production), `mage/requirejs/baseUrlResolver.js`, `requirejs-map.js`, `mage/requirejs/static.js` and the `js/bundle/bundle*.js` pool — were still relocated to the end of `<body>`, reproducing the same wrong static URLs on those configurations. Bootstrap detection was also rewritten: external assets are matched on `src` only, so a third-party script merely mentioning `requirejs-config` in a string is no longer opted out of deferring, and inline blocks are matched on the config statement itself in both spellings — the `require.config()` call and the global `var require = {...}` object emitted before require.js loads.
- **Ignored scripts shifting the optimization thresholds of later scripts** *(#101)*: The processing loop skipped ignored scripts before advancing its counter, so every entry in the ignore list shifted the unpack, async and third-party defer thresholds of all following scripts, silently reducing optimization. On a page with the bootstrap in `<head>` and 8 inline body scripts, 1.18.2 delayed 3 where 1.18.0 delayed 6. Skipped scripts now keep their position.

**Behaviour changes:** `data-pagespeed-processed` no longer appears in page output. Because ignored scripts now keep their counter position, some scripts on a page may receive `async`/`defer` where 1.18.2 left them synchronous — inert blocks (`text/x-magento-template`, `text/html`, JSON payloads) are excluded from the count, since the browser never executes them.

---

### Version 1.18.2

> August 3, 2026

#### Fixed

- **Wrong static URLs from RequireJS when Defer JS is enabled** *(#99)*: With Defer JS and Unpack enabled, RequireJS resolved module ids against the bare baseUrl instead of the `paths`/`map` from `requirejs-config`, requesting e.g. `.../en_US/domReady.min.js` instead of `.../en_US/requirejs/domReady.min.js`. `DeferJs` relocates every `<head>` script to the end of `<body>`, which moved the RequireJS bootstrap behind early synchronous `require([...])` consumers, so `map`/`paths` were not applied in time. The bootstrap is now excluded from move, defer and unpack. See 1.18.3 for the assets this release left uncovered.

---

### Version 1.18.1

> July 29, 2026

#### Fixed

- **Slow page generation from `DirectMatch` on large non-ASCII patches** *(#98)*: `DirectMatchStrategy` branched to `mb_strpos()`/`mb_substr()` for any non-ASCII HTML. On PHP < 8.3 mbstring that path is ~O(n·m): body-level patches (~380KB, containing `£` and other multibyte characters) each spent ~8s in a failing lookup, adding ~24s to page-generation time. Switched to byte-based `strpos()`/`substr_replace()`, which is correct for UTF-8 (self-synchronising) and O(n). Verified on a large catalog: product-page generation dropped from ~29s to ~6.6s.

---

### Version 1.18.0

> July 8, 2026

#### Added

- **Dedicated cache type for optimizer entries**: Added a new Magento cache type (`swissup_pagespeed`) so PageSpeed optimizer cache entries no longer pollute the `block_html` cache type. Fixes Redis "Default" cache pollution where 1.2M+ `SWISSUP_PAGESPEED` entries were mixed into `block_html`; optimizer cache is now independently manageable in Stores > Cache Management.

#### Fixed

- **Preload `rel`/`fetchpriority` per resource type** *(closes #93, #94)*: Replaced the global priority counter with per-type counters — fonts unlimited, styles limited to 2, image/LCP limited to 1, scripts get `rel=prefetch` instead of `preload`. Also fixed `isEnabled()` being hardcoded to `true` instead of respecting the "Link Preload" config option.
- **Scripts downloaded twice via preload + DOM** *(closes #95)*: Removed `DeferJs::addPreloadLinks()` — every external `<script src>` remained live in the DOM while also getting a `<link rel=prefetch>` hint, causing the browser to fetch the file twice (confirmed with CookiePal, Elfsight, requirejs-config-breeze on mobile). Added a defensive guard in `AddLinkPreload` to skip any script href already present as a `<script src>` tag in the DOM.

#### Removed

- **Expire Header feature** *(closes #91)*: Removed the `Body\Expire` optimizer, its `pagespeed/expire/*` config, and admin section. The feature set `Cache-Control: public, max-age=31536000` on guest page HTML; browsers and hosting-side proxies invisible to the Varnish config check could cache such pages for up to a year, preventing merchants from pushing content/price updates to returning visitors.

---

### Version 1.17.8

> June 3, 2026

#### Fixed

- **Double-backslash handling in ScriptTagEscaper JS parser**: `\\` in JS strings incorrectly caused the following character to be treated as escaped, making `findClosingScriptTag` never exit string literals and stripping `</body>` and `</html>` from the page. Fixed with an `isPrecededByOddBackslashes()` helper.
- **New Relic (NREUM) scripts moved out of `<head>` by DeferJs**: NREUM scripts must run synchronously in `<head>`. DeferJs was relocating them to body end, breaking New Relic initialization. Added NREUM signatures to the DeferJs ignore list and removed the overly broad check that disabled all optimization when any page content contained `newrelic`.
- **Script parsing error with New Relic (`Unexpected token '<'`)**: Fixed a script parsing issue triggered by New Relic inline scripts.
- **TTL missing on optimizer cache entries**: Added a 30-day TTL to `CacheManager` entries to prevent stale entries from accumulating indefinitely.
- **`block_html` cache tag on optimizer cache entries** *(closes #90)*: Removed the `block_html` tag from optimizer cache entries in `CacheManager` to prevent premature cache invalidation.

---

### Version 1.17.7

> May 15, 2026

#### Added

- **Magento 2.4.9 native defer option support**: Added compatibility with Magento 2.4.9's built-in `dev/js/defer_non_critical` config option.

#### Fixed

- **CLI execute command on Magento 2.4.9**: Fixed a compatibility issue with the CLI command runner.
- **`Zend_Cache` constant removed in Magento 2.4.9**: Replaced `Zend_Cache` constant with its string equivalent for Magento 2.4.9 compatibility.

---

### Version 1.17.6

> May 12, 2026

#### Changed

- **Logger extracted to `swissup/module-logger`**: Logger functionality moved to the dedicated `swissup/module-logger ^2.0` package; updated namespaces and module sequence accordingly.

#### Fixed

- **Interaction mode in RequireJS override**: Fixed `touch` → `touchstart` event for proper mobile support; added `requestIdleCallback` as idle fallback; added 2s `setTimeout` fallback to ensure JS loads without user interaction; fixed `DOMContentLoaded` race condition via `readyState` check.

---

### Version 1.17.5

> April 17, 2026

#### Fixed

- **Fatal error on Magento DI compilation**: PHP 8.1 "new in initializers" syntax (`new TagIndex()` as constructor default value in `IndexedAttributeOffsetFinder`) caused Magento's DI compiler to serialize `TagIndex` via `var_export()`, requiring a `__set_state()` method that did not exist. Fixed by removing the default value and passing `$tagIndex` explicitly from `TrackerFactory` and test setup trait.

---

### Version 1.17.4

> April 17, 2026

#### Fixed

- **WebP `<picture>/<img>` offset calculation**: Corrected offset calculation for pages with script templates containing inline HTML tags that polluted the tag index and shifted sibling indexes.
- **Orphan DOM chains after WebP conversion**: `<picture>` elements were left without their `<img>` child after WebP conversion. Fixed by folding orphan DOM chains so `<picture>` always contains `<img>`.

---

### Version 1.17.3

> March 5, 2026

#### Fixed

- **HTML minification silently discarded**: `Pipeline::run()` was checking `isDirty()` after `Html::processContext()` already called `getHtml()` (which resets the dirty flag), so the minified result was never applied to the response. Fixed by comparing the final HTML string against the original instead of relying on the dirty flag.
- **Patch limit too low causing HTML size increase**: `PatchManager` had a hard limit of 500 patches. Real Magento pages generate 562+ patches; when the limit was exceeded validation failed, `applyPatches()` returned an empty string, and the pipeline fell back to `DOMDocument::saveHTML()` — causing ~12.7% HTML size inflation due to libxml normalization. Limit raised from 500 to 2000.
- **Misleading debug measurements in `TrackedDomDocument::indexNodes()`**: `current_bytes` was measured via `parent::saveHTML()` (bypassing the UTF-8 override, adding ~900 bytes from charset meta and libxml normalization), and the "DOM modified before indexing" comparison was tautological (variable compared to itself). Fixed by capturing an `$initialNormalizedHtml` snapshot immediately after `loadHtmlWithUtf8()` and comparing against it.

---

### Version 1.17.2

> February 16, 2026

#### Fixed

- **PHP 8.4+ logger compatibility**: Fixed a deprecation/fatal error in the logger caused by implicit nullable parameter types, which became illegal in PHP 8.4.

---

### Version 1.17.1

> February 9, 2026

#### Fixed

- **Self-closing tag handling**: Added all HTML5 void (self-closing) elements to `SELF_CLOSING_TAGS` constant to prevent malformed HTML output when processing tags such as `<area>`, `<base>`, `<col>`, `<embed>`, `<param>`, `<track>`, and `<wbr>`.
- **Corrupted CSP SRI data**: Handle gracefully when `window.sriHashes` data is corrupted or contains unexpected structure, preventing a fatal error in the PageSpeed plugin.

---

### Version 1.17.0

> December 22, 2025

#### Refactored

- **Logger System**: Removed `$debugMode` constructor parameters from 25+ classes
  - Debug mode auto-detected from `PAGESPEED_DEBUG` constant via `LoggerSingleton`
  - Deleted `Logger/LoggerFactory.php` (replaced by `LoggerSingleton`)
  - `LoggerSingleton:: getInstance()` no longer accepts `$debug` parameter
  - Added `LoggerSingleton::isDebugEnabled()` and `getLoggerType()` methods
  - `LoggerAwareTrait` uses lazy initialization
  - Simplified constructors across codebase
  - Classes now use `LoggerAwareTrait` instead of injected logger:
    - `DuplicateValidator`, `PatchGrouper`, `PatchApplicator`, `ParentPatcher`
    - `DuplicateOffsetDetector`, `OffsetStatistics`
  - Performance: Added `isDebugEnabled()` checks before expensive operations
  - ~200 lines of code removed

- **Offset Finding**:  Complete strategy chain refactoring
  - Priority order: `UniqueMarker` → `IndexedAttribute` → `DirectAttribute` → `SiblingIndexTag` → `ParentContext` → `Content`
  - Added `UniqueMarkerOffsetFinder` - O(1) lookup with temporary `data-pspd-n` markers
  - Added `IndexedAttributeOffsetFinder` - pre-built index for fast hash lookup (27% coverage)
  - Added `DirectAttributeOffsetFinder` - priority attributes handler (2% coverage)
  - Added `SiblingIndexTagOffsetFinder` - fallback for non-unique tags
  - Added `Helper/TagIndex` - shared index with duplicate detection
  - Added `ContentDisambiguationOffsetFinder` - JSON key extraction
  - Removed `FastTagOffsetFinder`, `SignatureOffsetFinder`, `AttributeOffsetFinder`
  - Result: 100% accurate tracking, ~50x faster than signature-based

- **DOM Architecture**:
  - Extracted debug logs injection into separate `InjectDebugLogsPlugin`
  - Simplified logging architecture in DOM pipeline
  - Extracted `TrackedDomDocument` into focused traits
  - Moved mode detection from `Manager` to `TrackedDomDocument`
  - Migrated to Magento-generated `ContextFactory`
  - Centralized UTF-8 BOM constant to `TrackedDomDocument`
  - Renamed `DomManager:: getDom()` to `getDocument()`
  - Moved `DomManager` to `Model/Dom/Manager`

#### Fixed

- `TrackedDomDocument:: __construct()` - fixed double `$this->` typo
- `Pipeline::runOptimizer()` - fixed undefined variables
- `Chain::logDebugInfo()` - proper debug check
- Preserve script tracking in `DeferJs` with `DocumentFragment`
- Fix data-mage-init attribute corruption in DOMDocument processing (#85)
- UTF-8 charset handling with meta charset injection
- Losing `<script>` tags in DOM operations

#### Performance

- **11x faster**:  Removed `SignatureOffsetFinder`, added profiling
- **16x faster**: `DeferJs` - reverted to native DOM from DocumentFragment
- **41x faster**: `OffsetBasedStrategy` - optimized with fast path and UTF-8 fallback
  - ASCII detection cache for common cases
  - `mb_*` → `substr_replace` for ASCII strings
  - UTF-8 fallback only when needed
- **5.75x faster**: Added `FastTagOffsetFinder` strategy
- Optimized node indexing with combined XPath queries
- XPath query batching for DOM indexing
- Centralized profiler usage with `ProfilerLoggingTrait`

#### Added

- **Unique Markers System**: `Model/Patch/UniqueMarkers.php`
  - Temporary `data-pspd-n` markers for accurate offset tracking
  - Integrated as highest priority strategy
- XPath query validation with debug-aware logging
- Moved default XPath queries to `Tracker`
- Robust UTF-8 charset handling and structure restoration
- `PatchManager`: exact regex check for `<html>`/`<head>`/`<body>`, better logging

#### Tests

- Added `UniqueMarkersIntegrationTest`
- Added `OffsetFinderChainSetup` trait
- Comprehensive `DeferJs` ignore logic tests with execution order validation
- Regression test for emoji and special characters (#84)
- Fixed tests for selective XPath indexing
- UTF-8 encoding tests
- All tests passing

#### Improved

- **LCP Optimizer**: batch node indexing, XPath constants
- **PatchManager**: better duplicate detection and validation
- **Tracker**: Added `//style` to default queries
- `DirectMatchStrategy`: clean up core fast/UTF-8 replacement logic
- Drop global ASCII cache in `OffsetBasedStrategy`, use local fragment check
- Critical CSS API:  improved error messages
- Breeze integration updates

### Version 1.16.8

> December 16, 2025

- Fix:  Preserve script tracking in DeferJs with DocumentFragment
- Sync composer version with last tag

### Version 1.16.5

> December 11, 2025

- Performance: Optimize OffsetBasedStrategy - 41x faster (mb_* → substr_replace)
- feat(performance): add FastTagOffsetFinder strategy for 5.75x speedup
- perf(tracker): optimize node indexing with combined XPath queries

### Version 1.16.3

> December 10, 2025

- Performance: optimize DOM indexing with XPath query batching
- Refactor: centralize profiler usage with ProfilerLoggingTrait

### Version 1.16.2

> December 5, 2025

- Updated Breeze integration

### Version 1.16.1

> November 25, 2025

- Fix data-mage-init attribute corruption in DOMDocument processing (close #85)

### Version 1.16.2

> December 5, 2025

 -  Updated Breeze integration.

### Version 1.15.0


#### Added

- **Browser Console Logger**: Added a new PSR-3 compatible logger (`Logger/BrowserConsoleLogger.php`) that outputs logs to the browser via JavaScript, supporting color output, structured data, performance metrics, and log grouping.
- **Logger Factory and Singleton**: Added `Logger/LoggerFactory.php` and `Logger/LoggerSingleton.php` for centralized logger management.
- **LoggerAwareTrait**: Added trait `Model/Logger/LoggerAwareTrait.php` for easy logging integration into classes.
- **NodeIdManager**: Added `Model/Dom/NodeIdManager.php` for stable DOM node ID management using `SplObjectStorage`, preventing conflicts when reusing `spl_object_id()`.
- **NodeIdManager Integration**: Integrated stable node ID system into `TrackedDomDocument`, `NodePositionTracker`, and `NodeSignatureBuilder`.
- **Batch Modify Element**: Added the `batchModifyElement()` method to `TrackedDomDocument` to group multiple DOM element changes into a single patch.

#### Fixed

- **PHP 8.1+ Compatibility**: Fixed deprecation warnings by explicitly declaring nullable types for the `NodePositionTracker` constructor parameters (close #76).
- **UTF-8 Encoding**: Fixed UTF-8 encoding corruption in AJAX responses by adding BOM and properly handling HTML fragments.
- **DOM Patch System**: Improved reliability and performance of DOM patches with better duplicate detection and validation.
- **ElementExtractor**: Fixed "undefined array key" error on empty input.
- **PatchManager**: Improved duplicate patch detection using offset + content length.
- **HtmlReplacer**: Added offset-based search with radius for more accurate content replacement.
- **Context Fragment Handling**: Fixed proper handling of HTML fragments vs. full documents with improved extraction logic.

#### Improved

- **Logging System**: Replaced direct `consoleLog()` calls with structured debug methods via LoggerAwareTrait.
- **DeferCSS Optimizer**: Fixed bug skipping stylesheet links during iteration (collecting nodes before processing).
- **DeferCSS Loader Script**: Improved CSS loader script to wait for preload completion before converting to stylesheets.
- **AddLinkPreload**: Fixed removal of preload links by other optimizers and preserved onload/onerror attributes.
- **DomManager**: Simplified API—removed `normalizeEncoding` parameter, added `isDocument()` method to determine HTML type.
- **TrackedDomDocument**: Uses normalized HTML for accurate node position indexing.
- **Patch Application**: Improved error handling—continues patch application even if some fail, falls back to saveHTML() on critical errors.

#### Performance

- **TrackedDomDocument**: Delayed node position indexing until patches are applied.
- **PatchManager**: Optimized logging—outputs only basic information and results.

#### Tests

- **Integration Tests**: Added tests for `AddLinkPreload` with defercss/deferjs optimizers.
- **Real HTML Tests**: Added integration tests with production-like HTML to catch real-world bugs.

### Version 1.14.2

- **UTF-8 Fix + Cleanup**: Fixed UTF-8 encoding in AJAX responses.

### Version 1.14.1

- **Fragment Detection**: Correct handling of HTML fragments vs. full documents in Context.

### Version 1.14.0

- **Magento Coding Standard**: Fixed coding standard violations for unit tests (part II).

### Version 1.13.0

#### Added

- Introduced **stream-based optimization pipeline** for HTML transformations. Optimizers now use a shared `Context` object for DOM operations, improving performance and modularity.
- **New cache management system**: `Model/Cache/CacheManager.php` added for unified optimizer caching with LRU in-memory support.
- **New context system**: `Model/Optimizer/Context.php` and `ContextFactory.php` for shared state during optimizations.
- **Centralized DOM utilities**: `Model/Optimizer/DomManager.php` for robust DOM parsing and manipulation.
- **Stream-aware optimizer interface**: `Model/Optimizer/StreamOptimizerInterface.php` enables pipeline compatibility.
- **JavaScript manager**: `Model/Optimizer/Js/JsManager.php` for third-party script detection and content fixes.
- **HashManager**: For hash-based tracking of HTML elements (e.g., scripts) during optimization.
- **Unit Tests**: Extensive PHPUnit test coverage for all major optimizer classes (see `Test/Unit/...`).
- **New optimizer architecture**: Most image, CSS, JS, and preload optimizers migrated to stream-based classes for improved reliability.
- **Responsive image optimizer**: Now generates `srcset` and `sizes` for product and CMS images with flexible resolutions.
- **Critical CSS optimizer**: Refactored to support stream processing and improved inlining.
- **LCP optimizer**: Refactored to preload above-the-fold images for home, CMS, product, and category pages.
- **DNS Prefetch and Preconnect optimizers**: Add `<link rel="dns-prefetch">` and `<link rel="preconnect">` for third-party resources.
- **Unit tests**: Added for all new/changed classes.

#### Changed
- **Refactor**: All major optimizers (HTML minification, defer CSS/JS, lazy load, responsive images, specify dimensions, WebP conversion, preload, DNS prefetch, preconnect) now use stream-based context and pipeline.
- **Image lazy load optimizer**: Improved logic for skipping LCP candidates and configurable offset.
- **Defer CSS optimizer**: More robust stylesheet detection, preload limit based on merge settings, CSS loader script added for styles-l.
- **Defer JS optimizer**: Now moves scripts using hash markers, supports ignore attributes/signatures, adds defer/async based on position and type.
- **WebP optimizer**: Improved support for `<picture>` tags and JS-based replacements.
- **Preload optimizer**: More robust asset deduplication and attribute extraction.
- **Expire header optimizer**: Now stream-based, restricts to allowed page types, respects Varnish configuration.
- **ExtractHosts**: Now uses modern PHP syntax, improved host detection, and caching.
- **Image file extension extraction**: Logic improved to strip query strings and support edge cases.
- **Abstract optimizers**: Unified interface and

### Version 1.11.6

> May 26, 2025

 - Preload only 1-6 first stylesheet in defercss optimizer

### Version 1.11.5

> Apr 24, 2025

 - Fix: data-pagespeed-hash breaks the 'text/x-magento-init' script with an unescaped attribute (script inside another script)
 - Prev commit refactored

### Version 1.11.4

> Apr 23, 2025

 - Fix: 'Scripts relocation' text/x-magento-template

### Version 1.11.3

> Apr 11, 2025

 - Remove reqs laminas/laminas-dom (for php 8.4 compatibility)
 - Fix: DOMDocument::loadHTML(): Argument #1 () must not be empty (close #74)

### Version 1.11.2

> Apr 4, 2024

 - Prevent parsing non html response (robots.txt)
 - Fixed implicitly marking parameter as nullable error in PHP 8.4
 - Improve ExtrractHosts(use in preconnect, dns-prefetch)
 - Spicify crossorigin attribute for link rel=preconnect
 - Improve LCP detecting logic (add easyslide img on homepage)

### Version 1.11.1

> Mar 11, 2024

 - Prevent (Bundle\Manager __construct running) advanced js bundling if it disabled
 - Fix bad string replacing Magento\Deploy\Service\Bundle
 - Improve code readability

### Version 1.11.0

> Feb 28, 2024

 - Add link rel='preload' strong order styles, fonts, scripts, images
 - Improve AddLinkPreload
 - Move ExtaractHosts model in more correct place
 - Move Html minifier in more correct place
 - Move service classes to Model dir


### Version 1.10.0

> Feb 12, 2024

 - Added LCP optimizer
 - Added standalone preload optimizer
 - Removed excessive replaces in lazyload
 - Avoided marking too many requests with high priority
 - Prevented lazyload offset problems
 - Removed SERVER PUSH implementation
 - Fixed criticalCss search in HTML
 - Fixed criticalCss duplication
 - Ignored images with class 'product-image-photo' in lazyload optimizer

### Version 1.9.9

> Dec 20, 2024

 - Fix .webp.webp 404 when image url is the same in srcset attribute
 - Move preload after </title> tag

### Version 1.9.8

> Dec 9, 2024

 - Return 'Use Pagespeed at' and write logic for it
 - Disable page speed on firecheckout/checkout pages by default
 - Config sections was refactored
 - Possible solution for not deferiing requirejs scripts

### Version 1.9.7

> Dec 4, 2024

 - Fix integrity attributes bug (once again)
 - Fix place of insertion for advanced bundling (after requirejs-min-resolver)
 - Add defering for obsolete 'application/javascript' js
 - Fixed broken styles on mobile devices
 - Fix getting random category url for critical css generation service
 - New logic in get store ids method for critical css
 - Fix get category url on backend (generate critical css)
 - Fix backslash bug in script type='text/html' (breeze)
 - Force init mage components from header sections

### Version 1.9.6

> Nov 29, 2024

- Improve loading of deferred styles to prevent CLS
- Use DOMContentLoaded insteadof load event in override.js

### Version 1.9.5

> Nov 27, 2024

- Fix ignore by signature logic in deferjs optimizer
- Add varnish checking in expire optimizer
- Remove adding unnecessary 'defer' and 'async' in defer js optimizer
- Fixed possible unprocessed deferred scripts on Safari
- Simplify unpack script


### Version 1.9.4

> Nov 14, 2024

- Fix getStoreIds when website '0'

### Version 1.9.3

> Nov 13, 2024

- Move 'Generate themes criitical css' into standalone config option

### Version 1.9.2

> Nov 12, 2024

- Add {pagespeed_asset_url} support to custom preloaded resources (close #70)
- Add 'Generate critical css for theme(s)'
- Add View/Asset/PlaceholderReplacer
- Fix : 'Deprecated Functionality: str_replace(): Passing null to parameter #3 () of type array|string is deprecated Helper/Config.php on line 487'

### Version 1.9.1

> Oct 30, 2024

- Add 'Enable Critical Css for Pages' config option

### Version 1.9.0

> Oct 29, 2024

- Improve isAllowedCriticalCssOnCurrentPage logic
- Add hidden config option pagespeed/css/critical_handles which set pages integrated with critical css feature
- Preserve same order of js files regardless of data-defer-js-ignore attr
- Improve generate critical css button extra html
- Fix Incorrect JavaScript File Loading Order After Enabling CSP module magento/magento2#39274
- Move couple requirejs scripts to subdir
- Rename config option method


### Version 1.8.15

> Oct 8, 2024

- Add enable/disable html processing config option
- Image also should preloaded
- Add debug mode
- Add options for 'Enable/Disable Pagespeed per page type'

### Version 1.8.14

> Oct 7, 2024

- Fix short sriHashes patch placeholder after minification


### Version 1.8.13

> Oct 4, 2024

- Fix sriHashes performance issue

### Version 1.8.12

> Oct 1, 2024

- add fetchpriotity=high

### Version 1.8.11

> Oct 1, 2024

- Fix greedy behaviour LIBXML_HTML_NOIMPLIED
- Add LIBXML_SCHEMA_CREATE (#68)
- Fix double urlencoding
- Fix wrong redirecting
- Add button for generate default critical css

### Version 1.8.10

> Sep 18, 2024

- Fix file.min.js and file.js dublicate loading for '_' and '$' rjs contexts
- Prevent integrity adding (broke js files including) if another files doesn't have integrity
- Prevent 'jsbuild' js error

### Version 1.8.9

> Sep 9, 2024

 - Remove js bundles from breeze pages

### Version 1.8.8

> Sep 2, 2024

 - Fix config path move_inline_to_bottom => move_script_to_bottom


### Version 1.8.7

> Sep 2, 2024

 - Fix csp integrity wit older magento versions (close #67)

### Version 1.8.6

> Aug 30, 2024

 - Add integration advanced bundles with csp module (generate integaration hashes)
 - Fix advanced js bundling file adding
 - Fix isDeferJsUnpackEnable logic
 - Fix phpstan (phpdoc) error

### Version 1.8.6

> Aug 27, 2024

 - Move PcreBacktrackLimit patch in standalone class and wrap all optimizers with it

### Version 1.8.4

> Aug 27, 2024

 - Increase pcre.backtrack_limit (close #66)
 - Fix wrong doublication and defering window.sriHashes =

### Version 1.8.3

> Aug 13, 2024

 - Fix mailformed html loading &amp; (close #65)

### Version 1.8.2

> Aug 13, 2024

 - Up swissup/module-image-optimizer to 1.0.3

### Version 1.8.1

> Aug 7, 2024

 - Improve image searching in webp optimizer (#63)
 - Move part image config options into swissup/module-image-optimizer

### Version 1.8.0

> Jul 29, 2024

 - Fix nonce attribute in defer js (CSP integration)
 - Add (move part code to) swissup/module-image-optimizer

### Version 1.7.40

> Jul 16, 2024

 - Catch all exceptions until image optimize
 - Fix empty message error

### Version 1.7.39

> Jul 12, 2024

 - Fix:Static content deploy compact strategy compatibility (close #62)

### Version 1.7.38

> Jul 10, 2024

 - Prevent vanilla js events DOMContentLoaded deferring
 - Fix for autogenerated scripts

### Version 1.7.37

> Jul 3, 2024

 - Fix too long `sriHashes =` script (PREG_BACKTRACK_LIMIT_ERROR)

### Version 1.7.36

> Jun 27, 2024

 - Fix Uncaught ReferenceError: require is not defined (close #57)

### Version 1.7.35

> Jun 13, 2024

 - Preload image if main `<img>` tag in `<picture>` tag is already has .webp extension
 - Add Http2 server_push option comments about deprecating

### Version 1.7.34

> Jun 6, 2024

 - Preload images if don't loading='lazy' it
 - Add attribute fetchpriority='high' in preload <link tags

### Version 1.7.33

> Jun 3, 2024

 - Add ignoring by css class in lazyload optimizer

### Version 1.7.32

> May 28, 2024

 - Add swissup/module-speculation-rules requirements
 - Fix: 'Uncaught SyntaxError: Function statements require a function name' in unpack-defer.js

### Version 1.7.31

> May 21, 2024

 - Fix double data-mage-init initialization for components in viewport
 - Move `ignore` config option up to depend `enable` option

### Version 1.7.30

> May 21, 2024

 - Increase the Mobiledetect version

### Version 1.7.29

> May 10, 2024

 - Prevent broken attributes parsing data-mage-init=' { }'

### Version 1.7.28

> Apr 23, 2024

 - Fixed "Invalid header value" error when image has newlines around src

### Version 1.7.27

> Apr 5, 2024

 - Remove useless (old version) of ParamsBuilder
 - Fix curl options in custom admin form field(s)

### Version 1.7.26

> Mar 28, 2024

 -  Remove `psr/log:^1` dependency. We support all psr/log versions now.

### Version 1.7.25

> Mar 19, 2024

 - Reworked image adapter(s) integration (preference => plugin)
 - Fix 'Deprecated Functionality: Automatic conversion of false to array is deprecated' (close #55)
 - Fix phpstan errors

### Version 1.7.24

> Mar 12, 2024

 - Fix: "Uncaught Error: Script error for 'jquery' and 'mage/apply/main'\'; too early run require() before requirejs-min-resolver, mixins, etc.

### Version 1.7.23

> Mar 11, 2024

 - Fixed custom images over-optimizing

### Version 1.7.22

> Feb 29, 2024

 - Remove unused code

### Version 1.7.21

> Dec 1, 2023

 - Fix: Cannot use object of type Laminas\Http\Headers as array
 - Fix phpstan zend warning
 - Fix gzip header detection
 - Fix HTTP2 detecting (skip default http_ver param)
 - Add focusin observer in requirejs-override
 - Add init data-mage-init js component(s) in viewport (init menu defore interaction)

### Version 1.7.20

> Nov 17, 2023

 - Fix unpack defering with enabled merge js

### Version 1.7.19

> Nov 17, 2023

 - Merge head scripts blocks
 - Fix console warning messages
 - Fix mapping in advance js bundling

### Version 1.7.18

> Nov 13, 2023

 - Improve 'interactive' config description
 - Fix checkoutConfig defering error

### Version 1.7.17

> Nov 10, 2023

 - Override require.config for interactive deps loading
 - Fix js defer, add ignore "window.checkout =""

### Version 1.7.16

> Oct 26, 2023

 - Up magento framework composer requirements (2.4.4)


### Version 1.7.15

> Oct 24, 2023

 - Fix firefox integration

### Version 1.7.14

> Oct 19, 2023

 - Fix phpstan error

### Version 1.7.13

> Oct 19, 2023

 - Fix js unpacking for delayed scripts

### Version 1.7.12

> Oct 16, 2023

 - Add interactive unpacking mode for delayed scripts
 - Add load-all-requirejs-scripts.js (disabled)

### Version 1.7.11

> Sep 15, 2023

 - Add 'Catalog media URL format' checking before run 'images:optimize' command
 - Fix broken srcset if webp some size doesn't exist
 - Replace origin src in <img> tag inside <picture> (webp) for breeze compatability
 - Run html optimizers early to prevent race condition with breeze

### Version 1.7.10

> Aug 18, 2023

 - Prevent: PHP8.1 Deprecated function
 - Fix phpstan errors

### Version 1.7.9

> Aug 2, 2023

 - Fix file extension detecting with query params in url (webp)
 - Fix broken path detection /media//

### Version 1.7.8

> Jul 20, 2023

 - Fix phpstan errors
 - Fix some phpstan warnings

### Version 1.7.7

> Jul 6, 2023

 - Add magento/module-media-gallery-renditions integration (close #53)

### Version 1.7.6

> Jul 6, 2023

 - Add rjs configuration level app/etc/rjs.json

### Version 1.7.5

> Jul 4, 2023

 - Fix: Warning: strpos(): Empty needle

### Version 1.7.4

> Apr 5, 2023

 - Decrease laminas/laminas-* composer requirements for old magento versions

### Version 1.7.3

> Apr 5, 2023

 - Fix guzzlehttp/psr7 requirements

### Version 1.7.2

> Mar 31, 2023

 - Added missing laminas-dom dependency


### Version 1.7.1

> Mar 31, 2023

 - Fix htaccess is not a valid file path (DenyListPathValidator.php)
 - Update composer and module.xml requirements
 - Replace Zend_Http_ regarding Magento Coding Standards
 - Fixed using wrong variable
 - Added 'attribute' directory to have wepb images available for product


### Version 1.7.0

> Mar 15, 2023

 - PHP 8.2 compatibility
 - Resize only important image types
 - Add standalone Resizer.php and Scaler.php models
 - Add Model/Image/Product/DestanationPathResolver.php

### Version 1.6.8

> Feb 21, 2023

 - Add env checking in CheckImageOptimizerExisting.php

### Version 1.6.7

> Feb 7, 2023

 - Fix: PHP 8.1 Deprecated Functionality: preg_match_all

### Version 1.6.6

> Jan 27, 2022

 - Prevent: PHP8.1 Deprecated function trim(): Passing null to parameter
 - Force to string converting before Minify_HTML
 - Don't minify data-breeze scripts (fix for JSMin: Unterminated RegExp)

### Version 1.6.5

> Jan 19, 2022

 - Fix/Prevent: Deprecated Functionality: preg_replace_callback(): Passing null to parameter 3

### Version 1.6.4

> Jan 17, 2022

 - Add config option enable/disable image optimization logging (closed #50)

### Version 1.6.3

> Jan 3, 2022

 - Fix: PHP Exception: no class registered for scheme 'moz-extension'

### Version 1.6.2

> Dec 19, 2022

 - Fix: Notice: Undefined property: ParamsBuilder::magentoMetadata
 - Off caching ('private') content for logged in customer(s) (#47)

### Version 1.6.1

> Dec 9, 2022

 - Fix product image params wrong sort order (in 2.4)
 - add media/logo dir to target dirs

### Version 1.6.0

> Nov 10, 2022

 - Fix backward compatability with old magento versions (2.4.1)
 - Failure image optimising command only if All optimisers Not Executable
 - Added image optimization via remote API
 - Fix for require(['vimeo/*'], ...) magento/magento2#36435
 - Add new composer requirements guzzlehttp/guzzle
 - Improve CheckImageOptimizerExisting

### Version 1.5.14

> Oct 12, 2022

 - Update composer requirements
 - Fix removing empty `<style>` tags
 - Remove dublicate messages

### Version 1.5.13

> Sep 26, 2022

 - Update advanced js bundling configuration (magento 2.4.5)

### Version 1.5.12

> Sep 5, 2022

 - Add pagebuilder integration (data-background-images)

### Version 1.5.11

> Sep 5, 2022

 - Remove all occurences of sourceMappingURL and sourceURL when JS files are aggregated


### Version 1.5.10

> Aug 18, 2022

 - Fix Deprecated Functionality: strpos(): Passing null to parameter 1 part

### Version 1.5.9

> Aug 18, 2022

 -  Prevent Deprecated Functionality: strpos() in php 8.1

### Version 1.5.8

> Aug 10, 2022

 - Fix wrong user agent detection
 - Removed jquery.cookie from deps (fixed Magento 2.4.5 broken add to cart)
 - Do not add requireJs lazy loading script if module is disabled
 - Fix phpstan errors
 - Fix MEQP warnings
 - Prevent not isset notices

### Version 1.5.7

> May 17, 2022

 - Fix: Don't add negative sizes
 - Fix: Implicit incompatible float to int conversion is deprecated, float array keys

### Version 1.5.6

> May 5, 2022

 - Fix:In PHP 8.1 Automatic conversion of false to array is deprecated (close #42)
 - Fix: PHP 8.1 'Deprecated Functionality: explode(): Passing null to parameter #2 () of type string is deprecated'

### Version 1.5.5

> Apr 27, 2022

 - Fix: meqp warnings
 - Fix: Notice: getimagesize(): read of 8192 bytes failed with errno=21

### Version 1.5.4

> Apr 7, 2022

 - Fix: CSS improver break svg icons xmlns inside critical css (part II)

### Version 1.5.3

> March 9, 2022

 - Fix: CSS improver break svg icons xmlns inside critical css (close #41)

### Version 1.5.2

> Jan 21, 2022

 - Fix: TypeError: strlen() expects parameter 1 to be string, null given

### Version 1.5.1

> Jan 21, 2022

 - Replace \Zend\Dom => \Laminas\Dom
 - Fix: Avoid using self-closing tag with non-void html element

### Version 1.5.0

> Jan 18, 2022

 - Don't defer css loader script (fix pagespeedCss is not defined)
 - Improve image service generators
 - Improve option(s) logic in swissup:pagespeed:images:resize command
 - Supress symfony process runtime exception (in image optimize)

### Version 1.4.27

> Aug 31, 2021

 - Fix analyze button store base url
 - Fix: prevent deferring scripts if body tag doesn't exist

### Version 1.4.26

> Aug 17, 2021

 - Fix class Optimizers\Cwebp not found
 - Add optimization for View\Result\Layout
 - Fix lose 'quality' param
 - Fix logic 'isset() will return false when checking a variable that has been assigned to null'


### Version 1.4.25

> Jul 28, 2021

 - Add config option for image optimizer timeout
 - Prevent 'Unable to unserialize value.'
 - Fix potential php warnings/errors (phpstan)

### Version 1.4.24

> July 1, 2021

 - Add our custom OptimizerChainFactory(without svgo)
 - Rename our cwebp optimizer to ConvertToWebp
 - Add CheckImageOptimizerExisting getMessages
 - Remove dublicate checking cwebp


### Version 1.4.23

> June 23, 2021

 - Removed direct marketplace module requirements
 - Fixed blown up critical css textarea at system config.

### Version 1.4.22

> June 22, 2021

 - Fix marketplace dependency

### Version 1.4.21

> June 18, 2021

 - Add marketplace installer (#34)
 - Add swissup:pagespeed:configure (#34)
 - Add criticalcss:generate command
 - Add swissup:pagespeed:[disable|enable] commands
 - Add image optimize tool checking in pagespeed:images:resize command
 - Move critical css generation into service
 - Improve command warnings and descriptions
 - Added lightboxpro to ResizeCommandTargetDirs

### Version 1.4.20

> May 17, 2021

 - Generation advanced bundles while run 'setup:static-content:deploy'
 - Decreased cron limit option default value to 100 (#35) b05edf

### Version 1.4.18

> May 17, 2021

 -  Fixed incorrect image/picture tag markup when responsive images is used, but
    the images itself are not ready to use (not found).

### Version 1.4.17

> May 14, 2021

 -  [Breeze](/m2/extensions/breeze/) integration added.
 -  Fixed broken html when using critical css feature.

### Version 1.4.16

> Apr 14, 2021

 -  Enable defer/critical css only on cms,catalog pages (#32)
 -  Disable build-in magento asyncCss on not allowed pages (#32)
 -  Added checking is image optimization was already enabled before CLI command run

### Version 1.4.15

> Apr 6, 2021

 -  Fixed invalid font url when deploying theme from terminal

### Version 1.4.14

> Mar 23, 2021

 -  Added synax highlighter to the "Advanced bundling" and "Default critical css"
    config options.
 -  Decreased layout shifts when using image lazyload feature.
 -  Fixed now working WebP images when original IMG has only `src` attribute.
 -  Added ability to use `{% raw %}{{pagespeed_asset_url}}{% endraw %}` in critical css.
    This feature allows you to include font or background urls as shown below:

    ```css
    src: url('{{pagespeed_asset_url}}/fonts/opensans/light/opensans-300.woff2') format('woff2');
    ```


### Version 1.4.12

> Nov 26, 2020

  - Add --with-custom, --with-product options to ImagesResizeCommand.
  - Advanced bundling improvement - better file resolving when minify js is enabled.
  - Small code improvments.

### Version 1.4.11

> Sep 23, 2020

  - Add preloading for custom resources.

### Version 1.4.10

> Aug 25, 2020

 -  Fixed broken mobile styles when critical css is enabled.
 -  Fixed js error when require.js loaded from CDN.

### Version 1.4.9

> Aug 6, 2020

 -  Fixed not working url to the CriticalCSS generator service.

### Version 1.4.8

> Aug 5, 2020

 -  Minimize layout shifts with own css loader.
 -  Don't push/preload images from `<picture>` tag.
 -  Fix webp+picture and lazyload data-srcset bug combination.
 -  Config refactoring.

### Version 1.4.7

> Jul 29, 2020

**Improvments**
 - Allow to install on Magento 2.4
 - Use swissup/module-image to get image dimensions
 - Optimize image dimensions calculation for luma-based themes
 - Added including custom page critical css (css/critical/[cms_index_index|...]-[1column|2column|...].[css|less])
 - Allow to include css without 'layout' suffix
 - Add config option 'Merge custom critical css files from your theme'
 - Prevent page jumping when lazy load and image placeholders are enabled
 - Override mage/bootstrap; Add requestIdleCallback wrapper in mage/bootsrap

**Fixes**
 - Remove duplicated preload css (if Magento already preloaded it)
 - Don't lazyload images that aren't visible on initial page load
 - Increase lazyload offset to 7 (Better for Argento themes)
 - Small improve lazyload (xs-hide, sm-hide)
 - Fix broken Result\Page usage; Illegal state

### Version 1.4.6

> Jul 10, 2020

**Improvments**
 - Added alternative recommendations
 - Added requirejs.nextTick setTimeout => requestIdleCallback
 - Added experimental idle forced requirejs loading
 - Improved getRjsJsonConfig function
 - Added Preloder (http2pusher before)

**Fixes**
 - Do not show filepath as config value if it was mistakenly written to config
 - Do not show critical file path when config is not saved and file is not exist
 - Fixed removing script(s) with ignoring attributes (ex:data-defer-js-ignore)

### Version 1.4.4

> Jul 1, 2020

**Improvments**
 - Add optionality `<link rel='preload'` if http2 push disabled
 - Add preconnect (close #24)
 - Add ExtractHosts (lost Preconnect)

**Fixes**
 - Fix many cloned source in <picture> if image repeats

### Version 1.4.3

> Jun 9, 2020

**Fixes**
 - Fix //pub/static/ in font url
 - Fix in remove empty 'criticalCss' `<style>`

**Improvments**
 - Improve js config options sort order

### Version 1.4.2

> May 7, 2020

**Improvments**
 - Add font http/2 pushing
 - Add ignore defer js signatures

### Version 1.4.1

> Apr 30, 2020

**Fixes**
 - Magento 2.3.5 CSP compatibility
 - Do not execute image resize task too often

### Version 1.4.0

> Apr 24, 2020

**Improvments**
 - Added ANALYZE; google pagespeed integration in config
 - Add image optimize cron schedule
 - Added filename filter argument to 'images:resize' console command
 - Added limit filter argument to 'images:resize' console command

**Fixes**
 - Fix (remove) empty data-type="criticalCss"
 - Move dublicate code in abstract class (custom config fields)
 - Added comments about heavy server load for some features
 - Add 'data-srcset' attribute to prepare list in WebP optimizer

### Version 1.3.17

> Mar 20, 2020

**Fixes**
 - Fix umlauts in image name bug
 - Fix C14N internalization bug
 - Fix php DOMDocument utf-8 international string (add prefix \xEF\xBB\xBF)
 - Remove code dublicates

**Improvments**
 - Improve bundling r.js config (swissup themes integration)
 - Move require js config default value into separate file rjs.json
 - Add AbstractImage optimizer
 - Image opimizers code was refactored
 - Move htt2push to construct di
 - Update lazysizes.min.js version to 5.2.0

### Version 1.3.15

> Feb 17, 2020

 - Marketplace data added

### Version 1.3.13

> Feb 5, 2020

**Fixes**
 - Possible fix 'Killed' bin/magento; recursion and allowed memory after install
 - Compilation not generating factories declared in di.xml (magento/magento2#12100)

### Version 1.3.12

> Jan 31, 2020

**Fixes**
 - Fix webp.webp.webp naming inside js
 - Fix $ext var notice

### Version 1.3.11

> Jan 27, 2020

**Fixes**
 - Ignore 'text/x-magento-template' in deferJs (close #19)
 - Add custom img attributes for webp optimiser
 - Fix webp naming inside js

### Version 1.3.10

> Jan 20, 2020

**Fixes**
 - Fix: backward compatability with magento 2.[1-2] was added
 - Add bugfix patch for 'segmentaion fault' with cacheInterface plugin

### Version 1.3.9

> Jan 17, 2020

**Improvments**
 - Move critical css output to page head (before <link>)

**Fixes**
 - Fix config path to use_css_critical_path

### Version 1.3.8

> Jan 16, 2020

**Fixes**
 - Fix possible bug 'sent too big header' http/2 over 4k (nginx max) 286c00
 - Fix advanced js bundlimg with .min.js suffix 3e4e6c

**Features**
 - Add integration with option 'Use CSS critical path' adf828
 - Minify block_html before save to cache (#17) 9a459a
 - New naming rule for webp files, name.jpg => name.jpg.webp (close #18) e8fb4a

### Version 1.3.7

> Dec 30, 2019

**Fixes**
 - Fix broken admin configuration page

### Version 1.3.6

> Nov 18, 2019

**Features**
 - Move fast image initialization to adapter
 - Add AbstractCachableOptimiser class
 - Add local cache in webp optizator

**Fixes**
 - Fix gzip checking (h2+zend1)
 - Fix lazyload image placeholder with srcset+sizes by html spec

### Version 1.3.5

> Sep 12, 2019

**Fixes**
 - Fix: Add root media files to resize images collection
 - Fix: webp images in media root located
 - Fix: Warning: implode(): Invalid arguments passed for mage 2.3.0
 - Fix: Pesponsive order media matching condition 857cd6
 - Fix: (Safari+webp) Don't change original <img> url if <picture> tag was add
 - Fix: Intagrate lazyload and <picture>

### Version 1.3.4

> Aug 19, 2019

**Features**
 - Add bundling from minified sources
 - Improve image resize command
 - Add bunling option docs link

**Fixes**
 - Fix: background notice in magento 2.2
 - Fix: logic to add <picture> tag

### Version 1.3.3

> Aug 6, 2019

**Fixes**
 - Fix: md5 not secure hash
 - Fix: Add <picture> tag wrapper for safari webp compatability

### Version 1.3.2

> Jul 23, 2019

**Fixes**
 - Fix: escaped tag(s) <\/tag> in text/x-custom-template
 - Fix: bug remove comments in x\-custom\-template(s) if start with comment '<' (or ends -->)

### Version 1.3.1

> Jul 17, 2019

**Fixes**
 -  Fix: apache_get_modules() function does not exist in php-fpm

### Version 1.3.0

> Jul 17, 2019

**Features**
 - Add advanced js bundling
 - Add lazyload custom config options
 - Dublicate move_inline_to_bottom config option

**Fixes**
 -  Remove native curl function calls; Improve HTTP/2 checking
 -  Remove get_headers() from gzip checking
 -  Fix http/2 push for remote links

### Version 1.2.5

> Jun 21, 2019

**Fixes**
 -  Fix srcset logic in responsive optimiser
 -  Improve dimensions checking at image resize command

### Version 1.2.4

> Jun 7, 2019

**Features**
 -  Add webp logic for images inside x-magento-init (fotorama at product page)
 -  Move js polyfills initialization to requirejs-config
 -  Upgrade lazysizes to 5.1.0 version
 -  Upgarde loadCss js library code

**Fixes**
 - Fix empty html warning in dnsprefetch
 - Fix 'Warning: strpos(): Empty needle'

### Version 1.2.3

> May 21, 2019

 -  Compatibility with Swissup_ProLabels module. Previously there was an issue when HTML minification enabled - some labels do not render.

### Version 1.2.2

> May 14, 2019

**Features**
- Remove using php DomDocumenr save HTML

**Fixes**
- Added <picture> tag patch at webm optimizer for safari compatibility
- Fixed paypal x-magento-template's bug
- Fixed :Uncaught Error Class 'Swissup/../Gallery' not found

### Version 1.2.1

> Mar 18, 2019

**Features**
- Add translates

**Fixes**
- Fix magento 2.2.5 integration
- Fixed GZIP test url in config

### Version 1.2.0

**Features**
- Add Responsive Images feature
- Add HTTP/2 support
- Add webp image support
- Add console command swissup:pagespeed:images:resize
- Add font-display:swap by default for @font-face in merged css
- Add profiling

**Fixes**
- Fix ignore lazyload bug
- Fix Zend_Dom_Query class not exist
- Fix </script> inside scrip
- Fix undefined CURL_HTTP_VERSION_2_0
- Fix gzip checking
- Improve deferjs optimizer
- Add AMP checking ?amp=1

### Version 1.1.0

- Rename composer package

**Fixes**
- Fix set expires for all page
- Add debugging traps

### Version 1.0.1

**Fixes**
- Improve defer css. add onerror
- Fix null response
- Override _removeScriptCB (add exceptions for application/ld+json, etc.)
- Add critical CSS
- Fix: View and view dir after unzip

### Version 1.0.0

**Features**
- [Minify HTML content](https://github.com/mrclay/minify)
- Optimise catalog images ([optimisation tools](https://github.com/spatie/image-optimizer#optimization-tools))
- Optimise css delivery ([loadCss](https://github.com/filamentgroup/loadCSS#why-loadcss))
- Add critical CSS
- Add [image lazy loading](https://github.com/aFarkas/lazysizes)
- defer js (Remove render-blocking JavaScript)
- Add dns-prefetch
- Add Expire header
- Auto add specify image dimension
- Add developer mode compatibility
- [Test GZIP compression](https://checkgzipcompression.com/)
- etc.

### Version 0.1.0

 - Initial release


##### See also

Great! Now you might want to see previous:

 - [Installation](/m2/extensions/pagespeed/installation/)
