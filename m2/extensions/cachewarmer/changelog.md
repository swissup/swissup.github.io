---
layout: default
title: Cachewarmer Changelog
description: Cachewarmer changelog
keywords: cachewarmer changelog, cachewarmer updates
category: Cachewarmer
---

# Changelog

### Version 1.2.1

> Dec 24, 2026

 - Products disabled or hidden in only one store view are now handled correctly. Previously a product disabled in your main store view was not warmed in the other ones, even where it was on sale.
 - Products disabled only in another store view are no longer opened there by warm-up.

**Upgrade note:** run `composer update`, then `bin/magento indexer:reindex swissup_cachewarmer_requestentry` once to correct the list of pages. If you update from a version older than 1.2.0, run `bin/magento setup:upgrade` and `bin/magento setup:di:compile` before it.

### Version 1.2.0

> Dec 24, 2026

 - Security: Medium — the *Basic Authentication* password of one store view is no longer sent to the domains of your other store views.
 - *Basic Authentication* and *Verify SSL Certificate* now work separately for each store view. Previously scheduled warm-up used the settings of the main store view everywhere, so pages of store views with another password were never prepared.
 - Scheduled warm-up now skips store views where the module is disabled.
 - *Cron* settings are now shown for the whole store only, because they apply to every store view at once. Your current values are kept.

**Please note:** if the module is disabled for your main store view but enabled for another one, scheduled warm-up now starts working for that other store view. To keep it off, set *Cron → Enable* to *No*.

**Upgrade note:** run `composer update`, then `bin/magento setup:upgrade` and `bin/magento setup:di:compile`. Warm-up does not work until both are done.

### Version 1.1.0

> Dec 24, 2026

 - Warm-up now remembers which pages it has already opened. Every run continues with the pages that are still waiting, and pages opened recently come last.
 - After the whole cache is flushed, your most important pages are prepared first: the home page, then products, categories and other pages.
 - Reindexing no longer starts warm-up from the beginning. It is also faster and needs much less memory: 2 seconds instead of 10 on our test store with 220,000 pages.
 - Disabled and hidden products are now left out also when no *Page Types* are selected.
 - A failed reindex is now reported. Previously it looked successful even when the list of pages was not updated.

**Please note:** after the update all pages are treated as not prepared yet, so warm-up goes through your store once from the beginning.

**Upgrade note:** run `composer update`, then `bin/magento setup:upgrade` and `bin/magento setup:di:compile`. Warm-up does not work until `setup:upgrade` is done.

### Version 1.0.47

> Dec 24, 2026

 - Store views with their own domain are now warmed correctly. On some stores with several domains, warm-up opened these pages but they were not saved, so your customers were still the first to load them.
 - Pages of such store views that are already prepared are now shown as cached in the admin and are no longer warmed again and again.

**Upgrade note:** run `composer update`, then `bin/magento setup:di:compile`. There is nothing to configure.

### Version 1.0.46

> Dec 24, 2026

 - Customers no longer see a page in the wrong currency, from the wrong store view or with guest prices after warm-up. This could happen on stores that use Varnish with Magento 2.4.7 or older.
 - Store views that share one domain are now warmed with their own pages. Previously the main store view was opened instead.
 - The *Customer Group* and *Currency* settings are removed. Warm-up now prepares pages for guests in the main currency of each store view, because pages for other groups and currencies were never prepared correctly.

**Please note:** if your store uses Varnish and has several currencies, several store views on one domain, or customer groups selected in the old setting, flush the cache once after the update.

**Upgrade note:** run `composer update`, then `bin/magento setup:upgrade` and `bin/magento setup:di:compile`. The list of pages is cleaned up automatically.

### Version 1.0.45

> Dec 24, 2026

 - Scheduled warm-up no longer stops after going through your store once. Previously it could stay idle until the whole cache was flushed, so your customers were the first to open pages that were not ready yet.
 - Pages you have just updated are now warmed first, as intended.
 - Removing or redirecting a page no longer empties the list of pages to warm.
 - Updates to the list of pages now respect your *Stores* and *Page Types* settings and leave out disabled products. Previously this worked only after a full reindex.
 - Pages that keep failing no longer slow down the warming of the rest of your store. They are tried again later.

**Please note:** if warm-up had stopped on your store, your server will start receiving warm-up requests again after the update. To rebuild the list of pages right away, run `bin/magento indexer:reindex swissup_cachewarmer_requestentry` once.

### Version 1.0.44

> Dec 21, 2026

 - The warm-up command now ends with an error when it had pages to warm and warmed none of them. Previously such a run still finished with "Done!", so a scheduled or post-deploy warm-up looked successful while every page was in fact left cold. A run with nothing to warm still finishes normally.

### Version 1.0.43

> Dec 9, 2026

 - Security: Medium — your store's Basic Auth credentials are no longer sent on when a warm-up request is redirected to another domain.
 - Security: Low — debug output no longer prints your stored Basic Auth password.
 - Security: Low — the Basic Auth password no longer has to be typed on the command line, where it stayed visible in the server's process list and shell history.
 - The warm-up command now stops with a clear message instead of quietly running without the credentials you asked it to use. Previously a scheduled run could report success while every page behind Basic Auth was refused.
 - A single unreachable page no longer stops the whole warm-up run.
 - Pages that answer with an error or a redirect are no longer counted as warmed, so the run summary reflects how much of your store was really warmed. Pages that legitimately answer "not found" are counted again.
 - Very slow pages now count towards the slow-page limit instead of holding the run up.
 - The page load statistics log is now cleaned reliably whatever the Lifetime setting, and an out-of-range Lifetime no longer makes the cleanup fail on every cron run.
 - The cache warmer screens in the admin are faster and no longer disturb the page they are shown on.

**Upgrade note:** run `composer update`, then `bin/magento setup:upgrade` and `bin/magento setup:di:compile` after installing — this version raises the minimum HTTP client version, adds a database index and changes several internal signatures.

### Version 1.0.42

> Oct 8, 2026

 - Security: Medium — improved validation and limits for the page load statistics requests.
 - Security: Low — the Basic Auth password is now stored encrypted.
 - Security: Low — warm requests now verify TLS certificates.
 - Security: Low — the crawler log is now cleaned regularly.

**Upgrade note:** development environments using private or self-signed certificates may require updated certificate trust configuration. Existing saved passwords are encrypted automatically.

### Version 1.0.41

> Oct 8, 2026

 - No functional changes (CI maintenance).

### Version 1.0.40

> Jul 6, 2026

 -  Prioritize invalidated pages for immediate re-warm after cache flush.
 -  Fix schema drift on `load_time` column (#16).
 -  Fix PHPUnit 12 compatibility for unit tests (#17).

### Version 1.0.39

> Jun 19, 2026

 -  Add `--url` option to `swissup:cache:warm` command to warm specific URLs (#14).
 -  Prioritize warm queue by page type (homepage, product, category, cms-page) (#15).

### Version 1.0.38

> May 15, 2026

 -  Magento 2.4.9 support

### Version 1.0.37

> Nov 19, 2025

 -  Fixed broken json config.

### Version 1.0.36

> Nov 19, 2025

 -  Fix: Unescaped output detected.

### Version 1.0.35

> Nov 19, 2025

 -  Add analytics enable check for backend graph block.

### Version 1.0.34

> May 23, 2025

 -  Do not update customer_sections after analytics request.

### Version 1.0.33

> April 9, 2025

 -  PHP 8.4 support added.
 -  Magento 2.4.8 support added.

### Version 1.0.32

> Dec 13, 2024

 -  Improve output in --debug mode.

### Version 1.0.31

> Oct 17, 2024

 - Updated logging config since Varnish is supported now

### Version 1.0.30

> Aug 6, 2024

 - Analitics refactored
 - Rewrite toolbar isHit logic
 - Add breeze integration

### Version 1.0.29

> Jul 31, 2024

 - Fix "Error while warming the URLs from command line"

### Version 1.0.28

> Apr 11, 2024

 - Update composer requirements for 2.4.7 compatability

### Version 1.0.27

> Apr 2, 2024

 - Fix 2.4.6 coomposer requirements

### Version 1.0.26

> Oct 16, 2023

 - Fix no visible logic

### Version 1.0.25

> Mar 6, 2023

 - Fix: Error in cache warmer makes it crawl disabled products
 - Add getNotVisibleProductRewriteIds function (memoization) for decrease sql query count

### Version 1.0.24

> Jan 25, 2023

 - Add error message 'user agent table is empty'
 - Add logger and wrap indexer proccess

### Version 1.0.23

> Sep 28, 2022

 - Fix indexer (bad filter)

### Version 1.0.22

> Sep 26, 2022

 - Fix some phpcs warnings
 - Fix Using constant that does not exist
 - Update composer and module.xml requrements (2.3)
 - ArrayInterface => OptionSourceInterface
 - Add x-varnish header checking in debuging toolbar

### Version 1.0.21

> Sep 7, 2022

 - Add Fastly CDN integration (in toolbar)

### Version 1.0.20

> Aug 10, 2022

 - Fix di warnings

### Version 1.0.19

> Jul 8, 2022

 - Fix phpstan errors

### Version 1.0.18

> May 26, 2022

 - Fix php 8.1 ReplaceNewDateTimeNull

### Version 1.0.17

> Apr 27, 2022

 - Update guzzle require

### Version 1.0.16

> Apr 15, 2022

 -  Magento Coding Standard fixes

### Version 1.0.15

> 8 Feb, 2022

**Fixes**
 - Fix: setup_version and setup patch data applying bug

### Version 1.0.14

> 24 Jan, 2022

**Fixes**
 - Update obsolete setup scripts (close #9)

### Version 1.0.13

> 18 Jan, 2022

**Fixes**
 - Move page/ajaxtest toolbar action to graphql api
 - Add basic auth
 - Improve cache checking logic
 - Fix isVarnishEnabled logic error (typo?)

### Version 1.0.12

> 29 Nov, 2021

**Fixes**
 - Set default 'Urls Limit' to 100

### Version 1.0.11

> 13 May, 2021

**Fixes**
 - Add debug option to command

### Version 1.0.10

> 9 Mar, 2020

**Fixes**
 - Improve Varnish integration
 - Fix varnish debug toolbar checking

### Version 1.0.9

> 12 Oct, 2020

**Fixes**
 - Fixed FK error during setup:upgrade hankey

### Version 1.0.8

> 1 Oct, 2020

**Features**
 - Add cron councurency and delay option (close #6)

### Version 1.0.7

> 6 Aug, 2020

**Fixes**
 - Allow to install on Magento 2.4

### Version 1.0.6

> Jul 16, 2020

**Features**
 - Add redirect_type=0 filter for indexing (#4) f7350b

### Version 1.0.5

> Jul 1, 2020

**Features**
 - Add product visibility checking for url_rewrite entries

### Version 1.0.4

> Jun 11, 2020

**Features**
 - Allow to warm only specific pages

### Version 1.0.3

> Apr 18, 2020

**Fixes**
 - Fix php notice array to string (close #1)
 - Fix 500 error at backend statistic page (too many entries and slow cache test)

### Version 1.0.2

> Apr 6, 2020

**Features**
 - Added limit urls config option per a cron task
 - Added local chart.js library version
 - Added batch save in index generation
 - Stored cur page value in fpc cache (in get source requestentry collection)

### Version 1.0.1

> Mar 19, 2020

**Fixes**
 - Fix 'The store ... wasn't found'

**Features**
 - Improved getting store protocol for URLs

### Version 1.0.0

> Feb 28, 2020

 - Initial release


##### See also

Great! Now you might want to see previous:

 - [Installation](/m2/extensions/cachewarmer/installation/)
