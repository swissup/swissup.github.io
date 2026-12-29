---
layout: default
title: AskIt Changelog
description: >
    magento2 product questions askit module
keywords: >
    magento product questions module, product questions on magento
     product page, magento askit module installation
category: AskIt
---

# Changelog

### Version 1.14.35

> December 29, 2026

 - Fixed: in rare cases a question or answer was not saved if another error had just happened in your store, for example when a product could not be added to the cart. The customer could also see a "page not found" page.

### Version 1.14.34

> December 29, 2026

 - Security: Medium — improved protection of answers to private and unpublished questions.
 - **Please note:** after the update, run `bin/magento setup:di:compile` and flush the cache. If your store has custom code that changes AskIt, ask your developer to test it with this version before you update.

### Version 1.14.33

> December 28, 2026

 - Fixed: customers could not reply to their own private question after you approved it, although the answer form was shown.
 - Fixed: customers got an email about an answer to their question when you saved that answer with the status "Close", although such answers are hidden in your store. The email is now sent when you approve the answer.
 - Fixed: customers can no longer vote for a closed answer.
 - **Please note:** after the update, run `bin/magento setup:di:compile` and flush the cache. If you closed an answer before version 1.14.32 and approve it now, the customer gets an email about it, even if they were already notified.

### Version 1.14.32

> December 28, 2026

 - Fixed: customers got an email about an answer to their question before the answer was published. The email is now sent once, when you make the answer visible in your store.
 - Improved: customers now also get this email when you approve an answer written by another customer.
 - Fixed: apostrophes and quotes in this email were shown as codes, such as `&apos;`.
 - Fixed: with Google reCAPTCHA enabled, a question or answer could be lost without any message if the form was sent with a page reload.
 - **Please note:** after the update, run `bin/magento setup:upgrade` and flush the cache. If you created unpublished answers before this update, their customers were already notified and will get one more email when you approve them.

### Version 1.14.31

> December 28, 2026

 - Fixed: the "Ask Your Question" button on AMP pages led to a "page not found" error when there were no public questions yet. It now opens the question form on the regular version of the same page.
 - Fixed: "Change Status" in the admin panel with no status selected hid the selected answers from your store. You now have to select a status.
 - Fixed: the admin panel showed an error if the notification email could not be sent, although the answer was saved. Saving again created a duplicate. The answer is now saved once, and you see a warning about the email.
 - Improved: question lists open faster in stores with many questions and answers.
 - **Please note:** after the update, run `bin/magento setup:upgrade` and `bin/magento setup:di:compile`, then flush the cache. Answers that were hidden by an empty status before this update stay hidden until you set their status again.

### Version 1.14.30

> December 24, 2026

 - Security: Low — error messages on the storefront no longer show technical details of your store.
 - Fixed: ordinary questions, such as "Does it work with C++ projects?", were rejected as suspicious.
 - Fixed: signed-in customers could be left without the question form when guests are not allowed to ask questions.
 - Fixed: visitors kept seeing an old version of the page after a question was approved, changed or deleted.
 - Fixed: a question or answer was saved, but the visitor saw an error if the notification email could not be sent.
 - Fixed: the separate questions page of a product no longer opens when all of its questions are private.
 - Fixed: editing an answer in the admin panel sent the "your question was answered" email to the wrong person. The email is now sent only for new answers, to the author of the question.
 - Fixed: bulk actions with "Select All" in the admin panel could change or delete questions and answers you did not select.
 - Fixed: "Assign to ..." and "Unassign" with "Select All" reported success but changed nothing.
 - Fixed: the "Questions" tab of a product, category or CMS page listed all questions of the store.
 - Fixed: a new question in the admin panel could take over the answers and products of the question opened before it.
 - Fixed: sorting or filtering answers in the admin panel added a second "Add New Answer" form.
 - Improved: pages with questions no longer load data of unrelated questions.
 - **Please note:** after the update, run `bin/magento setup:di:compile` and flush the page cache once. Pages cached before the update will not refresh on their own when their questions change.

### Version 1.14.29

> November 27, 2026

 - Security: High — private and unapproved questions could be shown to other visitors on CMS and category pages.
 - Security: Medium — limited how many questions and answers one visitor can post.
 - Security: Low — a question can no longer be attached to a hidden product, category or page, or to one from another store view.
 - Security: Low — the questions counter on the product page now counts published questions only.
 - Fixed: the captcha on the question form showed every visitor the same picture, so nobody could post.
 - Fixed: with several questions on a page, only one answer form accepted the captcha.
 - Behaviour change: on CMS and category pages the question list now loads right after the page. No action needed.

### Version 1.14.28

> October 8, 2026

 - Security: High — strengthened authorization for customer interactions.
 - Security: Medium — improved API input validation, output safety, and abuse protection.
 - Security: Medium — strengthened administrative authorization.
 - Security: Low — improved privacy and store-scope enforcement.
 - Fixed: mass Delete in the answers grid of the question edit page.
 - Fixed: the admin notification subject for new questions.
 - Behaviour change: API voting eligibility requirements have changed; integrators should review client behavior after upgrading.

### Version 1.14.27

> August 19, 2026

 - Fixed the Dutch translation of "answer(s)".

### Version 1.14.26

> August 14, 2026

 - Regenerated the translation dictionary (`en_US.csv`) so all phrases are collected, fixed the malformed "Answer" row in locale files and added Czech, Slovak, Hungarian and Romanian translations.

### Version 1.14.25

> July 27, 2026

 -  Fixed: "Using null as an array offset is deprecated" notice on the new product form (PHP 8.5). (closes [#68](https://github.com/swissup/module-askit/issues/68))

### Version 1.14.24

> July 16, 2026

 -  Fixed PHP 8.4 error: "Cannot unset property $totalCount because it might have hooks in a subclass".
 -  Fixed Breeze (BCB) preview by using the frontend URL builder directly in blocks.
 -  PHPUnit 12 compatibility.

### Version 1.14.23

> May 29, 2026

 -  Added Swissup ReCaptcha protection for the "Ask question" form.
 -  Fixed: AJAX form submission is no longer processed when reCAPTCHA validation fails.

### Version 1.14.22

> May 15, 2026

 -  Magento 2.4.9 support

### Version 1.14.19

> December 9, 2025

 -  Fixed mass actions ignoring grid filters in the admin grid. (closes [#66](https://github.com/swissup/module-askit/issues/66))

### Version 1.14.18

> December 5, 2025

 -  Updated Breeze integration.

### Version 1.14.11

> May 4, 2025

 -  Fix string is not valid
 -  Add data(email) validation in graphql request
 -  Remove commented code
 -  Fix 'mage.dataPost' require in data-vote.js
 -  Implement direct link to question (close #60)
 -  Fix 'applyBinding' undefined

### Version 1.14.10

> April 9, 2025

 -  PHP 8.4 support added.
 -  Magento 2.4.8 support added.

### Version 1.14.9

> Mar 5, 2024

 - Fixed error in email "CSS inlining error: Compilation from source..."


### Version 1.14.8

> Nov 20, 2024

 -  Fixed color contrast errors to pass WCAG tests.

### Version 1.14.7

> Sept 23, 2024

 - **Questions Page Enhancement:** Option "enable when has questions" now respects question status. Closes #62.
 - **New Config Group:** Added a new config group "Questions page." Options include disabling it entirely, showing the page only when it has at least one question, or always showing it. Closes #62.
 - **Messages Repository Update:** Messages repository now allows selection by `item_id` and/or `item_type_id`.
 - **Fix (Add) Component:** Fixed and added `data-vote` component for non-ajax listing.

### Version 1.14.6

> Sep 4, 2024

 - Fixed empty askit form in breeze. Needs to update Breeze module.

### Version 1.14.5

> Aug 30, 2024

 - add askit default captcha integration for breeze themes
 - Fix captcha param losing when data-form-part is not set

### Version 1.14.4

> Jun 21, 2024

 - Breeze: update to latest version

### Version 1.14.3

> Jun 11, 2024

 - Breeze: remove global variables
 - Breeze: Load questions when element comes into the viewport

### Version 1.14.2

> Mar 28, 2024

 -  Remove `psr/log:^1` dependency. We support all psr/log versions now.
 -  Prevent 404 error on product page caused by ajax request.
>>>>>>> 83a8ef395d6c030d4f3232831d10111536cbaef5

### Version 1.13.2

> Sep 26, 2023

 -  PHP 7.4 compatibility. Removed trailing comma in constructor.
 -  Fix undefined variable in captcha observer.

### Version 1.13.0

> Jul 13, 2023

 -  Support of Google ReCaptcha v3 for question and answer forms at storefront.
 -  Fix some minor errors.

### Version 1.12.16

> Jul 3, 2023

 - Add createVote graphql mutation (like, dislike)
 - Add 'provide the graphQL can return the product (item) data'

### Version 1.12.15

> Apr 18, 2023

 - Fixed class not found on submitting question.
 - Add Danish translations (frontend only)

### Version 1.12.14

> Mar 31, 2023

 - Replace \Zend_ for 2.4.6


### Version 1.12.13

> Mar 17, 2023

 - PHP 8.2: fixed dynamic properties creation

### Version 1.12.12

> Mar 14, 2023

 -  Magento 2.4.6 compatibility.

### Version 1.12.11

> Feb 28, 2023

 - Remove unused filterOutputHtml method and fix #58
 - Removed deprecated complete callback (Magento 2.4.6 fix)

### Version 1.12.10

> Jan 16, 2022

 - Add correct refer (url) param (closed #56)
 - Prevent js errors when ajax request was failed (404)

### Version 1.12.9

> Jan 9, 2022

 - Add richsnippet integration

### Version 1.12.8

> Nov 24, 2022

 - Fix PHP error "call to a member function getAssignPages()"

### Version 1.12.7

> Oct 21, 2022

 - Fix routing logic, it was always match if url path starts with 'questions'
 - Prevent string null errors
 - Cleanup messages container before sending new request
 - Cleanup the form after question was sent

### Version 1.12.6

> Oct 12, 2022

 - Update composer requirements

### Version 1.12.5

> Sep 26, 2022

 - Fix: Backend grid is breakling on questions assigned to deleted product (close #54)

### Version 1.12.4

> Sep 9, 2022

 - Fix: Notice: Undefined property: Controller\Question\Save::_eventManager_ (consequence of decomposition)

### Version 1.12.3

> Sep 8, 2022

 - Add cache identity for correct cache invalidating
 - Replace deprecated dependency Magento\Backend\Helper\Data
 - Remove duplicated code
 - Replace registry to custom service
 - Remove unused coreRegistry calls

### Version 1.12.2

> Aug 30, 2022

 - Fix _construct context initialization order (Call to a member function getHomePageId() on null)

### Version 1.12.1

> Aug 26, 2022

 - Fix UCT 'critical' errors
 - Controller(s) decomposition
 - changed deprecated messageManager functionality
 - update composer requirements

### Version 1.12.0

> Jun 15, 2022

 - Remove unused layout update files. Fixes incorrect layout on cms edit page.
 - Improve Magento Coding Standarts
 - Fix phpstan errors

### Version 1.11.6

> Jun 15, 2022

 -  Fixed "My Questions" link visibility when module is disabled
 -  Breeze fix: do not write fullname to the storage when submit question as guest

### Version 1.11.5

> May 5, 2022

 -  Fixed potential possibility to create question even if module is disabled
 -  Strict type convert

### Version 1.11.4

> Apr 20, 2022

 -  Fixed missing helper method exception after commit

### Version 1.11.3

> Apr 19, 2022

 -  Fix JQMIGRATE: jQuery.fn.click() event shorthand is deprecated.
 -  Fix meqp warnings
 -  Revert last change for both PHP 8.1 and 7.4 compatiblity

### Version 1.11.2

> Apr 13, 2022

 -  Php 8.1 - remove deprecated zend dependency (since 2.3.0), jsonSerialize must return mixed
 -  Php 8.1 - strip_tags doesn't work with nulls

### Version 1.11.1

> Jan 28, 2022

 -  Magento Coding Standard fixes
 -  [Breeze Theme](https://breezefront.com) integration added

### Version 1.10.6

> Sep 14, 2021

 -  Updates breeze integration.
 -  Fixed undefined index notice when persistent shopping cart is used.

### Version 1.10.0

> May 19, 2021

**Bugfixes**

 -  Escape question text inside MessageAssignDataProvider to prevent XSS
 -  Fix 'Removing answer lead to removing question'
 -  Remove not exists grid mass action 'Edit'

### Version 1.9.6

> May 14, 2021

 -  [Breeze](/m2/extensions/breeze/) integration added.

### Version 1.9.5

> Apr 26, 2021

  - Add answer in admin notification email

### Version 1.9.4

> Feb 26, 2021

  - Added Persian translation

### Version 1.9.3

> Feb 17, 2021

  - Fixed JS error related to questions form component.
It doesn't occur in dev enviorement. But often appears when JS bundling enabled
  - Disable cache at customer questions page.
This fixes PHP error with Mageplaza_Blog module.

### Version 1.9.2

> Jan 13, 2021

  - Don't hide 'Ask Your Question' button on click

### Version 1.9.1

> Nov 30, 2020

  - Rework ajax listing of questions. Get rid of controller action listAjax
  - Fix to integrate AskIt Listing with SEO Pager module.

### Version 1.9.0

> Oct 15, 2020

  - Add/Update graphQl queries and mutations
  - Do not show askit questions on 404 page. Closes #47

### Version 1.8.4

> Sep 23, 2020

  - Styles improvements.
  - AMP: Product questions are missing
  - Improve validator(s) for magento 2.3.5 integration

### Version 1.8.3

> Aug 25, 2020

  - Fixed notice at Magento less than 2.4.x about undefined varual in Magento Admin when adding new question or editing one.
  - Minor styles improvements on frontend.
  - Slight change in translations.

### Version 1.8.2

> Aug 5, 2020

 -  Fixed issue when unable to assign product/category/page to question.
 -  Magento 2.4 compatibility (unexpected token 'case' error in backend).

### Version 1.8.0

> Jun 22, 2020

  - New mass actions in Questions grid - "Assign to...".
  - Added few spaces in customer notification email for better look.
  - Fixed error when post answer from Admin grid with questions.
  - Improvements and fixes to admin interfaces of edit questions/answers.

### Version 1.7.5

> Apr 30, 2020

 -  Correct '%' symbol in tranlation file.
 -  Remove common phrases found in Magento. Typo fix: wan't => want.
 -  Add/Update translations ar_SA, uk_UA, sw_SE, es_ES, ru_RU, pt_PT, pl_PL, nb_NO, ko_KR,
    ja_JP, it_IT, he_IL, de_DE, fr_FR, nl_NL, zh_CN etc.

### Version 1.7.1

> Apr 6, 2020

 -  Fixed poorly working askit widget at homepage. Question didn't assigned to correct page. Questions list not showing up.
 -  Remove template and js that is no more in use.

### Version 1.7.0

> Mar 20, 2020

 -  Totally reworked internal implementation at frontend.
 -  Question and Answer forms build with UI Component according latest Magento trends.
 -  Questions list loaded with Ajax request reacts immediately on customer actions (voating, page changing).
 -  Improved UX at backend also.

### Version 1.6.4

> Feb 3, 2020

 - Check 2.3.4 compatability
 - Update Json serializer
 - Add/Update module dependencies
 - Fix 2.3.4 setMassactionIdField bug (close #41)

### Version 1.6.3

> Oct 23, 2019

**Bugfixes**

 - Fix 2.3.3 compatability

### Version 1.6.2

> Sep 12, 2019

**Bugfixes**
 - Fix:redirect+coockie message.

### Version 1.6.1

> Aug 19, 2019

 - Fixed grid mass action title(s).

### Version 1.6.0

> Jun 20, 2019

 -  Integrated with [Swissup AMP module](../../amp/). Works for tabbed Askit blocks as well as questions pages.

### Version 1.5.0

> Jun 12, 2019

 -  Improved storefront styles.
 -  Button "Ask Your Question" to show ask question form. Form initially hidden.
 -  Fixed error 'The element with "left" id was not found' in admin at some Magento instances.

### Version 1.4.4

> May 29, 2019

 -  Fix answer wysiwyg editor initialization after ajax response
 -  No questions message was changed
 -  Improve collection status filter function
 -  Hide wysiwyg editor by default
 -  Changed question status by answer status
 -  Set 'approved' question status if added new answer

### Version 1.4.3

> May 24, 2019

 -  Add abstract save message action
 -  Add explain error message(s) in save question action(close #37)
 -  Fixed invalid data in the grid after filters reset
 -  Fix Phpstan warnings

### Version 1.4.2

> May 13, 2019

 -  Add 'review_product_list' use case
 -  Fix magento 2.2 compatability (GraphQl interface not exist)

### Version 1.4.1

> Mar 27, 2019

 -  Removed potential information leak

### Version 1.4.0

> Feb 26, 2019

 -  Added ability to write response with HTML code (for admin users only)
 -  Removed duplicate ids in HTML output
 -  Disaply proper questions and answers on the "Edit Cart Item" page

### Version 1.3.1

 -  Fixed form visibility at the homepage

### Version 1.2.17

 - Added email template subject translation

### Version 1.2.16

 -  Removed email header and footer templates, to be compatible with Magento 2.2.4
 -  Added client-side form validators

### Version 1.2.15

 - Fix captcha with full page cache (varnish)
 - Fixed missing answer and customer email send

### Version 1.2.14

 - Few technical changes to submit question form on storefront. Major one - removed css class `.primary` from Submit button.

### Version 1.2.13

- Add i18n translation
- Fix customer session bug
- etc.

### Version 1.2.12

- Fixed getEntityTypeLabel return null bug
- etc.

### Version 1.2.11

- Fixed not unique form element ids
- etc.

### Version 1.2.10

- Fix escapeHtmlAttr for old version (< 2.2)
- Update ui_components according to the latest requirements

### Version 1.2.9

- Fix blockGroup bug
- Make no questions notification optional

### Version 1.2.8

- Code dublicate cleanup (phpcpd)
- Fix gravatar proto
- Add new answer action
- Fix listing collection logic
- Show message for guest users that they should login
- Improve customer account questions page
- Add js forms validation
- etc.

### Version 1.2.7

- ACL instructions added to ui components
- Code cleanup (phpcbf)

### Version 1.2.6

- Add integration for cms pages
- Add integration for catalog categories
- Rename table (interfaces, models) swisup_askit_item to swissup_askit_message
- Add backend global search by questions
- Fix grid massactions logic
- Fix grid filterpool index search
- etc.

## Hyvä Compatibility {#hyva}

Changes in the [`swissup/hyva-askit`](/m2/extensions/askit/installation/hyva/) module.

### Version 1.0.1

> November 26, 2026

 -  The first page of questions is rendered with the page.
 -  Smoother pagination: smaller loaders, the list is dimmed while the next page loads and scrolled into view.
 -  Fixed reCAPTCHA validation and guest answers in AskIt forms.

### Version 1.0.0

> June 9, 2026

 -  Initial release: AskIt questions and forms for Hyvä themes with reCAPTCHA and GDPR consent support.
