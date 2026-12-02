---
layout: default
title: Legacy Mysql Search Changelog
description: Legacy Mysql Search changelog
keywords: Legacy Mysql Search changelog
category: Legacy Mysql Search
---

# Changelog

### Version 1.1.15

> Dec 2, 2026

 - Security: High — improved protection of catalog search against very heavy requests. Search now works with the first 10,000 matches instead of loading every match at once.
 - Fixed: search results are split into pages again. On some stores every found product appeared on a single page and the page links did nothing.
 - Fixed: filters on the search results page work reliably again. Narrowing a search by a filter could end with an error, and on stores that keep stock in several locations some available products could be missing from the list.
 - Please note: search now shows at most 10,000 results. No action needed — shoppers refine their search long before reaching that point.
 - Please note: ranking changes a little on stores with configurable products or stock in several locations. Products that match in more than one place now appear slightly higher.

### Version 1.1.14

> Oct 8, 2026

 - Security: Low — added limits on search text size to protect the catalog search from excessive load.
 - Fixed: multi-word search in "all words" mode now treats every kind of whitespace as a word separator.

### Version 1.1.13

> Feb 26, 2026

 - Fix: Use explicit nullable type for `$scopeConfig` in `MatchBuilder` (PHP 8.4 deprecation).
 - Closes [#25](https://github.com/swissup/module-search-mysql-legacy/issues/25)

### Version 1.1.12

> Feb 16, 2026

 - **Feature**: Add configurable multi-word search logic (OR vs AND mode)
 - **Enhancement**: New admin setting to choose between OR mode (default, original Magento 2.3 behavior) and AND mode (recommended, Elasticsearch-like behavior)
 - **Configuration**: `Stores > Configuration > Catalog > Catalog Search > Multi-word Search Logic`
 - **Backward Compatible**: OR mode remains default - no breaking changes
 - Closes [#24](https://github.com/swissup/module-search-mysql-legacy/issues/24)

### Version 1.1.5

> Jan 13, 2023

 - Issue 12: Fix source class for virtualType missing; di.xml cleanup

### Version 1.1.4

> Sep 26, 2022

 - Possible fix for indexing bug (close #9 #10)

### Version 1.1.3

> Aug 12, 2022

 - Update README.md


### Version 1.1.2

> Apr 27, 2022

 -  Switch from return type mixed to ReturnTypeWillChange
 -  Fix signature issues

### Version 1.1.1

> Apr 15, 2022

 -  Remove non-working Match class, switch DI type
 -  Rename Match to MatchBuilder

### Version 1.1.0

> Apr 7, 2022

 -  Optimize some sql queries

### Version 1.0.3

> Feb 2, 2022

 -  Fix: CategoryFilter in Layered Navigation not working

### Version 1.0.2

>  Sep 23, 2021

 - Restore lagacy lmysql advanced search strategy

### Version 1.0.1

>  Feb 11, 2021

 - add setup connection validating
 - Fix attributepage no buckets error
 - Fix 'error when using the price filter 90 and above'. Fix price range generation
 - Fix mysql product collection setPageSize
 - Fix price range buildings
 - Fix price index table resolving

### Version 0.1.0

 - Initial release


##### See also

Great! Now you might want to see previous:

 - [Installation](/m2/extensions/search-mysql-legacy/installation/)
