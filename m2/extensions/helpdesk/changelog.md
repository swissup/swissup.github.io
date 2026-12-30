---
layout: default
title: Helpdesk Changelog
description: Helpdesk changelog
keywords: Helpdesk changelog
category: Helpdesk
---

# Changelog

### Version 1.5.1

> December 30, 2026

 - Fix: ticket notes no longer look empty after the update to 1.5.0. This could happen in stores where *Enable Message Encryption* was turned on and later turned off, mostly in tickets that were closed automatically. The update brings these notes back.
 - Security: Medium — improved protection of passwords in older tickets. The update encrypts all ticket notes and archived tickets you already have, so you no longer need to change each ticket.
 - Please note: run the standard Magento upgrade (`setup:upgrade`) after updating. We recommend a database backup first.
 - Please note: if you already use 1.5.0, do not save tickets whose notes are unexpectedly empty until you update. Saving such a ticket in 1.5.0 erases its notes, and the update cannot bring them back.
 - Please note: backups made before the update are not changed. If your ticket notes contain passwords, we recommend changing them.

### Version 1.5.0

> December 30, 2026

 - Added: shared customer notes. Your staff can keep one note about a customer and see it in all tickets of this customer. Open a ticket and find *Customer Notes (shared)* in the *Custom Info* section. Customers never see these notes, and they are always stored encrypted.
 - Security: Medium — improved protection of passwords in ticket notes. Ticket notes and newly archived tickets are now always stored encrypted, even when *Enable Message Encryption* is off.
 - Security: Low — improved protection of customer passwords in the ticket form. If your form asks for access details, those sections are now closed until the customer opens them, and the browser is asked not to fill in saved passwords.
 - Fix: access details that customers enter in the ticket form are saved in the ticket notes again. Since version 1.4.0 they were lost without any message. This applies only to stores where the form asks for them.
 - Fix: tickets restored from the archive keep the order of messages and show who wrote each one.
 - Fix: very long ticket notes are no longer cut off.
 - Please note: run the standard Magento upgrade (`setup:upgrade`) after updating.
 - Please note: staff members with limited permissions do not see the shared notes until you allow it. Turn on *View and Edit Customer Notes* for their role in *System → Permissions → User Roles*.
 - Please note: notes written before the update are encrypted the next time you change the ticket. Tickets that are already in the archive stay as they are.

### Version 1.4.20

> December 29, 2026

 - Security: Medium — improved protection of archived tickets. When *Enable Message Encryption* is on, the ticket archive is now encrypted too, including notes and messages. Restoring tickets works as before, also for tickets you archived earlier.
 - Please note: run the standard Magento upgrade (`setup:upgrade`) after updating. If *Enable Message Encryption* is on, it also encrypts the tickets that are already in the archive.
 - Please note: backups made before the update are not changed. If your ticket notes contain passwords, we recommend changing them.

### Version 1.4.19

> December 29, 2026

 - Fix: a click on a ticket in the *Tickets* tab of a customer in the admin panel now opens that ticket. Before, it opened an empty form for a new ticket.
 - Fix: *Enable customer notification* now works for each store view when your staff reply to a ticket. Before, the value set for a separate store view could be ignored.
 - Fix: copies of emails now go to the *Archive email* set for the store view of the ticket.
 - Please note: if you use different values of these two settings for separate store views, check them in *Helpdesk → Mail Settings* before you update. Customers of such a store view can start or stop receiving emails about replies from your staff. If the values are the same everywhere, nothing changes.

### Version 1.4.18

> December 29, 2026

 - Fix: when your staff reply to a ticket from the admin panel, the link in the customer's email opens the ticket in your store again. Since version 1.4.11 it led to the admin login page.
 - Fix: the ticket link in emails to your staff now opens the ticket. Before, it opened the admin start page. Staff members need to be signed in to the admin panel first.
 - Fix: the store you choose in a ticket in the admin panel is now saved. Before, the choice was ignored without any message. New tickets start with your default store view.
 - Internal improvements that make the extension easier to maintain.
 - Please note: tickets saved earlier with the wrong store are not changed. If your store has several store views, you can correct the store in the ticket itself.
 - Please note: if a developer extended the helpdesk with custom code, ask them to check that code before you update.

### Version 1.4.17

> December 28, 2026

 - Fix: customers and staff no longer receive an email about a ticket that could not be saved. Emails are now sent only after the ticket is saved.
 - Fix: on Magento 2.4.8, when a customer answers an email from your staff, the answer is added to the same ticket even if the customer changed the subject. Before, it opened a new ticket.
 - Fix: customers no longer receive the email meant for your staff when no reply template is selected for the department.
 - Faster collection of emails in stores with many tickets.
 - Please note: run the standard Magento upgrade (`setup:upgrade`) after updating. It can take longer than usual if you have a lot of tickets.
 - Please note: if a developer turned off or changed the helpdesk emails in your store with custom code, ask them to check that code before you update. Otherwise, emails that were turned off may be sent again.

### Version 1.4.16

> December 28, 2026

 - Fix: customer emails are no longer lost when a ticket cannot be created right away, for example because of a short database problem. This affected mailboxes connected over IMAP. The email is now tried again on the next check.
 - Fix: an email that somebody opened in the mailbox before the helpdesk collected it is no longer deleted. It stays in the mailbox.
 - Fix: emails without a valid sender address, such as those from servers, printers and mail delivery systems, now become tickets. Before, they were deleted or stayed in the mailbox. The original sender is shown in the ticket notes, and nothing is emailed until you enter a real address in the ticket.
 - Please note: emails that are already marked as read now stay in an IMAP mailbox. To turn one into a ticket, mark it as unread.
 - Please note: you may see more tickets from servers and devices than before. Add the senders you do not need to *Email Blacklist*.

### Version 1.4.15

> December 24, 2026

 - Security: Medium — improved protection of the mailbox passwords saved in *Email Storages*. They are now stored encrypted and are no longer shown to the browser. To keep the saved password when you edit a mailbox, leave the field as it is.
 - Fix: an email sent from several addresses at once now becomes a ticket. Before, it stayed in the mailbox and your staff never saw it. Replies go to the first address, and all senders are listed in the ticket notes.
 - Fix: simple emails, such as those sent by scripts and devices, are no longer skipped when they do not say what type of content they have.
 - Please note: run the standard Magento upgrade (`setup:upgrade`) after updating. It encrypts the passwords you already have, so there is no need to enter them again. We recommend a database backup first.
 - Please note: emails that got stuck in your mailbox for these reasons can appear as new tickets after the update. In mailboxes connected over IMAP, such emails may have been deleted earlier. This is fixed in version 1.4.16.

### Version 1.4.14

> December 24, 2026

 - Fix: deleting an admin user no longer deletes the replies this person wrote in tickets. The replies stay in the ticket. Your customers see them as written by "Support".
 - Fix: editing a message in a ticket no longer changes the status, priority, department and assigned user of the ticket itself. Before, this happened even if you closed the editing window with *Cancel* and then saved the ticket.
 - Fix: after you edit a staff reply, its author is shown correctly right away.
 - Please note: run the standard Magento upgrade (`setup:upgrade`) after updating, and before you delete any admin users. We recommend a database backup first. Replies that were already deleted cannot be restored by this update.

### Version 1.4.13

> December 24, 2026

 - Fix: the extension can be installed and updated with recent Composer versions again. A third-party library it requires was being rejected because of known security issues.
 - Security: Medium — updated the third-party library that processes the text of customer messages.
 - Fix: replied tickets are now closed automatically only after 30 days without changes. Before, they were all closed the following night.
 - Fix: ticket notes no longer become unreadable after a customer reply or a bulk change of status or priority. This affected stores with *Enable Message Encryption* turned on.
 - Fix: restoring a ticket from the archive no longer sends its old messages to the customer and your staff again.
 - Please note: notes that were already damaged are repaired during the standard Magento upgrade (`setup:upgrade`). We recommend a database backup first. Notes that cannot be repaired are left as they are.

### Version 1.4.12

> December 3, 2026

 - Fix: customers can reply to tickets again when reCAPTCHA is enabled for the new comment form.
 - Fix: a failed reCAPTCHA check now shows a message instead of an error page, and the form is no longer submitted.
 - Fix: reCAPTCHA now loads on Breeze themes when it is enabled only for the helpdesk forms.
 - PHP 8.5 compatibility: fixed a warning for tickets without an order.

### Version 1.4.11

> October 16, 2026

 - Security: Medium — strengthened message rendering while preserving template processing for trusted backend messages.
 - Upgrade note: existing messages use conservative rendering behavior after updating.
 - Security: Medium — strengthened attachment upload authorization, request validation, and abuse protection.
 - Security: Medium — strengthened attachment access controls, link protection, content disposition, and preview isolation. Attachment link expiration is now configurable; reducing the lifetime also applies to existing links.
 - Security: Medium — strengthened handling of staff replies received by e-mail. They remain internal by default, with a new option to deliver them to customers when required.
 - Added: simplified secure guest access from customer notification links, including existing tickets.
 - Security: Low — strengthened visitor-aware abuse protection, attachment inspection logging, and administrative access controls. Upload logging is now more resilient.
 - Improved: inbound e-mail deduplication and fault isolation, so repeated messages do not create duplicate tickets and one failure no longer stops remaining pickup.
 - Fix: improved attachment filename compatibility and hardened preview and uploader error handling.
 - Fix: malformed attachment uploads now return consistent errors instead of server failures.
 - Fix: the auto-close cron no longer notifies staff as if the customer had updated the ticket.
 - Documentation: expanded guidance for securing inbound e-mail. Sender authentication must also be enforced by the mail infrastructure.
 - PHP 8.4 compatibility: an implicitly nullable test parameter is typed explicitly.

### Version 1.4.10

> October 14, 2026

 - Security: High — strengthened ticket reply authorization.
 - Security: High — strengthened security for replies received by e-mail.
 - Improved: inbound email processing is more resilient, so one malformed message does not interrupt remaining mailbox pickup.

### Version 1.4.9

> October 8, 2026

 - Security: High — strengthened protection of helpdesk files.
 - Security: High — strengthened validation of attachments submitted with tickets and messages.
 - Improved: inbound email — the mailbox pickup is now skipped with a log message when the required mail library is not installed (Magento 2.4.8 no longer ships it). `laminas/laminas-mail` is now a suggested package.

### Version 1.4.8

> May 18, 2026

 -  Fix: show error message when attachment file is missing instead of throwing an exception (close #63).

### Version 1.4.7

> May 15, 2026

 -  PHP 8.5 compatibility.
 -  Minimum PHP version requirement updated to 8.1

## Version 1.4.5

> Apr 2, 2026

**Fixes:**

 -  Fixed deprecated functionality for PHP 8.4 compatibility.
 -  Fixed file upload security: validate MIME type and content before saving attachments — rejects polyglot files, fake PDFs, and invalid images.
 -  Fixed safe default extensions fallback — returns `['gif','jpeg','jpg','png','txt','pdf']` when `allowed_extension` config is empty.

## Version 1.4.4

> Apr 2, 2026

**Fixes:**

 -  Fixed false positive "Mass Assignment attack" security log entries on every legitimate admin ticket save — split forbidden fields into context-aware lists: frontend vs admin.
 -  Fixed `TicketDataFilter` to use empty `FORBIDDEN_ADMIN_FIELDS` (whitelist is the actual defense in admin context).
 -  Fixed missing keys in `ADMIN_ADDITIONAL_FIELDS` that caused admin replies to never create `TicketMessage` records.

## Version 1.4.3

> Mar 2, 2026

**Fixes:**

 -  **Fixed:** Admin replies to tickets never created a `TicketMessage` record and never sent email notifications to customers — `swissup_helpdesk_ticket_message`, `http`, `website`, and `ftp` keys were silently stripped by `filterAdminData()` before reaching `ResourceModel`.
 -  **Fixed:** Saving an existing ticket from the admin panel failed with a "field is required" validation error — required-field check now runs only when creating a new ticket, not on every edit.
 -  **Fixed:** Enricher no longer overwrites `store_id`, `status`, and `priority` when editing an existing ticket.
 -  **Fixed:** Removed rate-limit remaining count from the ticket creation success message.

## Version 1.4.2

> Mar 2, 2026

**Fixes:**

 -  **Fixed:** False positive "Mass Assignment attack" log entries on every legitimate admin message save — `message_id` and `email_message_id` are expected hidden form fields and must not be treated as forbidden (the whitelist filter already blocks them).

## Version 1.4.1

> Mar 2, 2026

**Fixes:**

 -  **Fixed:** Admin replies via AJAX form did not send email notifications to customers — `user_id` from the backend auth session is now set before saving the message so the `CustomerNotification` observer fires correctly.
 -  **Fixed:** Apply `MessageDataFilter` whitelist to admin AJAX message save to prevent mass assignment of forbidden message fields; forbidden field attempts are logged via `SecurityLogger`.

## Version 1.4.0

> Feb 16, 2026

**Security Enhancements:**

 -  **Fixed:** Prevent unauthorized modification of ticket fields (status, priority, department)
 -  **Added:** Automatic protection against spam and bot attacks with rate limiting
    - IP-based limits: 5 tickets/15min (logged-in), 3 tickets/15min (guests), 10 messages/15min
    - Automatic IP blocking after 10 violations (1 hour block)
    - Privacy-friendly: IP addresses are hashed using SHA-256
 -  **Added:** Whitelist-based input filtering for better security
 -  **Added:** Security logging for blocked attempts (mass assignment and rate limits)

**New Features:**

 -  Add admin security warnings for guest tickets without CAPTCHA protection
 -  Show remaining rate limit attempts in success messages for transparency
 -  Add rate limiting admin panel with enable/disable toggle
 -  Add CAPTCHA status detection (reCAPTCHA + native Magento CAPTCHA)

**Improvements:**

 -  Replace `json_*` functions with Magento `SerializerInterface` for better error handling
 -  Replace direct `$_SERVER` access with Magento `HTTP\Header` API
 -  Add Statistics API for rate limiting monitoring (`getStats` method)
 -  Improve security context logging with `ticket_id` and `admin_user` tracking

**Technical:**

 -  New services: `TicketDataFilter`, `TicketDataValidator`, `TicketDataEnricher`, `MessageDataFilter`, `SecurityLogger`, `RateLimiter`
 -  Backend validation model for guest ticket configuration
 -  Cache-based rate limiting with sliding window algorithm
 -  Compatible with Redis/File/Memcached cache backends


### Version 1.3.13

> Sep 12, 2025

 -  Fix: Resolve Symfony MIME header compatibility issues in email notifications.

### Version 1.3.12

> Sep 8, 2025

 -  Fix: Compilation from source: LESS file is empty jquery.fileupload-ui.less.

### Version 1.3.11

> Jul 1, 2025

 -  Fix: Guest ticket error (close #58).

### Version 1.3.10

> Jun 23, 2025

 -  Fix: main. CRITICAL: TypeError: Swissup\Helpdesk\Model\TicketViewers::remove(): Argument 1 (ticketId) must be of type int, null given (close #56).
 -  Removed textarea animation styles (close #57).

### Version 1.3.9

> Jun 16, 2025

 -  Fix CRITICAL: Error: Call to a member function getNumber() on bool (close #55).
 -  Fix: AbstractNotification::sendEmail(): Argument 1 must be of type array, string given.

### Version 1.3. 8

> Jun 12, 2025

 -  Fix XssTemplate.FoundUnescaped (close #53).
 -  Use correct template escaper.

### Version 1.3.7

> Jun 9, 2025

 -  Add Symfony mail message supporting for Magento 2.4.8.

### Version 1.3.6

> Jun 6, 2025

 -  Supress error reporting in file action (close #52).

### Version 1.3.5

> Jun 4, 2025

 -  Fix: Fatal error: Declaration of Swissup\Helpdesk\Mail\Message methods compatibility with Magento\Framework\Mail\Message.
 -  Fix: Class Laminas\Mail\Message not found.
 -  Fix addBcc for 2.4.8.
 -  Fix splitBody logic.

### Version 1.3.4

> May 30, 2025

 -  Add correct page title for each ticket on frontend. Add page.main.title custom blocks (close #51).
 -  Add 'People currently checking this ticket' like in M1 version (close #46).

### Version 1.3.3

> April 9, 2025

 -  PHP 8.4 support added.
 -  Magento 2.4.8 support added.

### Version 1.3.1

> Sep 20, 2024

 -  Added integration with oauth2.

### Version 1.3.0

> Sep 4, 2024

 -  Added integration with [Swissup_GDPR](/m2/extensions/gdpr/) module.
 -  Removed empty spaces from textarea in ticket and message forms.

### Version 1.2.43

> Mar 28, 2024

 -  Remove `psr/log:^1` dependency. We support all psr/log versions now.

### Version 1.2.42

> Mar 1, 2024

 - Fix: Argument 1 (array) must be of type array, null given
 - Replace \Zend\ namespace to \Laminas\ cb10ab

### Version 1.2.41

> Jan 26, 2024

 - Add priority(and status) color to frontend (close #43)
 - Force customers to pick department (close #44)
 - Add and integrate sort order field for Departments (close #42)
 - Show admin name to clients (close #41)

### Version 1.2.40

> Dec 1, 2023

 - Fix phpstan error - 'Undefined variable: $formId'
 - Integration with Google ReCaptcha

### Version 1.2.39

> Oct 16, 2023

 - Fix: File upload doesn't work on Breeze

### Version 1.2.38

> Sep 12, 2023

 - Add mass actions (delete/change status/change priority) for the tickets grid
 - Add massSuspend action for the tickets grid

### Version 1.2.37

> Aug 21, 2023

 - Fix: Incorrect DATETIME format

### Version 1.2.36

> May 27, 2023

 - Refactor email expression in TicketMessage collection select query
 - Fix (sync) ui-select component code

### Version 1.2.35

> May 1, 2023

 - Fixed 404 error when viewing ticket for logged-in customer
 - Refactor Ticket View Controller to improve readability

### Version 1.2.34

> Apr 27, 2023

 - Fix too late FLAG_NO_DISPATCH setting
 - Fix: Deprecated Functionality: preg_match(): Passing null to parameter #2

### Version 1.2.33

> Mar 31, 2023

 - Replace \Zend_Mail (zf1) for 2.4.6 compatability
 - Replace \Zend_Validate (zf1) for 2.4.6 compatability
 - Fixed passing null to parameter 2 of preg_match
 - Replace \Zend_Date => \DateTime

### Version 1.2.32

> Mar 14, 2023

 -  Stability improvements.

### Version 1.2.30

> Oct 19, 2022

**Fixes**
 - Fix email messages pickup logic(s)
 - Fix mime type detection in email message parser
 - Fix getTicket logic for new tickets
 - Update composer requirements

### Version 1.2.29

> Oct 4, 2022

**Fixes**
 - Fix fatal error in generate number logic

### Version 1.2.28

> Aug 22, 2022

**Fixes**
 - Fix 'Deprecated Functionality: explode(): Passing null to parameter (close #37)
 - Fix UCT 'critical' errors
 - Prevent null to string converting errors

### Version 1.2.27

> Jul 18, 2022

**Fixes**
 - Improve code quality
 - Fix MCS warnings

### Version 1.2.26

> May 26, 2022

**Fixes**
 - Remove file extension part in url for some nginx conf

### Version 1.2.25

> May 17, 2022

**Fixes**
 - Fix: PHP 8.1 compatibility. count expect countable argument, boolean given.
 - Fixed php error in CloudCommerce on PHP 8.1 (Fixed missing nameInLayout)

### Version 1.2.24

> Mar 9, 2022

**Fixes**
 - Fix: 'Duplicate entry '1' for key 'PRIMARY', query was: INSERT INTO'

### Version 1.2.23

> Feb 10, 2022

**Fixes**
 - Fix: array_combine(): Both parameters should have an equal number of elements

### Version 1.2.22

> Feb 10, 2022

**Fixes**
 - Fix: Item with the same ID "" already exists.
 - Fix: Fix: array_merge(): Expected parameter 2 to be an array, null given

### Version 1.2.21

> Feb 8, 2022

**Fixes**
 - Fix: initial setup data patch does't work with setup_version
 - Fix: in unArchivate action add prevention for error like 'same ID already exists'
 - Fix: 'NOTICE: TRYING TO ACCESS ARRAY OFFSET ON VALUE OF TYPE BOOL IN ABSTRACTNOTIFICATION.PHP ON LINE 94'

### Version 1.2.20

> Jan 25, 2022

**Fixes**
 - Fix: InstallData scripts are obsolete.
 - Fix: InstallSchema scripts are obsolete.
 - Fix: Avoid using self-closing tag with non-void html element
 - Add custom frontname(module_name) for helpdesk page(s) (close #36)

### Version 1.2.17

> Nov 3, 2021

**Fixes**
 - Remove old zend composer requirement (close #35)

### Version 1.2.16

> Aug 30, 2021

**Fixes**
 - Fixed broken customer edit page at backend

### Version 1.2.15

> Aug 19, 2021

**Fixes**
 - Fix potential php warnings/errors (phpstan)
 - Use separate group for merged css. This makes global bundle persistent across all site.

### Version 1.2.14

> Jan 20, 2021

**Features**
 - Added short messages about status, department, priority, etc.  changes

### Version 1.2.13

> Nov 20, 2020

**Fixes**
 - Fix: disable strong email hostname validation (close #34)

### Version 1.2.12

> Nov 19, 2020

**Fixes**
 - Add dynamic_id:true in wysiwig for fix hiding broken 'Show/Hide Editor' (close #33)
 - Hide My Tickets tab in account if extension disabled
 - Fix :Column 'created_at' in where clause is ambiguous

### Version 1.2.11

> Nov 18, 2020

**Fixes**
 - Fix unarchive CONSTRAINT errors
 - Rename AutoClose button
 - Prevent to delete a department if this department is assigned to the ticket.
 - Fix 'The department is displayed at the storefront if it disable.'

### Version 1.2.10

> Nov 13, 2020

**Fixes**
 - Added disabling behavior for submit button to prevent many cloned tickets (close #30)
 - Fix Deprecated Functionality: strpos() Non-string needles
 - Fix Warning rand with 1 argument
 - Add checking imap functions support
 - Disable some file uploading exceptions
 - Small grammar improvments.
 - Rename title column to subject (close #29)
 - Hide ecrypted text in subject column

### Version 1.2.8

> Nov 9, 2020

**Fixes**
 - Fixed Undefined index: text in Ui/Component/Listing/Column/Title.php:66 (#28).

### Version 1.2.7

> Nov 7, 2020

**Fixes**
 - Fix :Column 'store_id' in where clause is ambiguous (#27).

### Version 1.2.6

> Nov 2, 2020

**Fixes**
 - Fix :Column 'email' in where clause is ambiguous (#26 1)
 - In Ticket Form the Field 'email' is required now (#26 2).

### Version 1.2.5

> Oct 30, 2020

**Fixes**
 - Fix customer searching logic (#24)
 - Fix order searching action (#24)

### Version 1.2.4

> Oct 28, 2020

**Fixes**
 - Fix file allowed extension logic (close #23)
 - Implement IdentityInterface in abstract ticket block
 - Add cacheable=false for ticketMessage listing block
 - Set open status for ticket when customer add new answer (close #22)


### Version 1.2.3

> Oct 15, 2020

**Fixes**
 - Fix wysiwyg add_images: false bug
 - Add toggle_button:false (disable wysiwyg editor)
 - Disable pagebuilder integration (#20)
 - Fix saving empty message text but with adding files

### Version 1.2.2

> Oct 9, 2020

**Fixes**
 - Fix archive.csv file doesn't exist (close #19)
 - Fix null given to string convertation error

### Version 1.2.1

> Sep 25, 2020

**Fixes**
 - Remove Mail/Message code dublicate; replace at Reflection (close #18)

**Features**
 - Smaller icon and match other icons color df97dd
 - Do not show notification count when empty be2df1

### Version 1.2.0

> Sep 14, 2020

**Fixes**
 - Fix message plain_text not update after ajaxSave
 - Fix double intallation bug
 - Fix message plain_text not update after ajaxSave
 - Fix 'enable' single-checkbox set value wrong behaviour
 - Fix save message button not work

**Features**
 - Change ticket edit interface layout (2column-right)
 - Add store encrypted data in db (#17)
 - Add ticket archivate/restore action and interfaces (#16)
 - Add etc/db_schema.xml

### Version 1.1.10

> Aug 5, 2020

 - Magento 2.4 compatibility (Error on contacts page)
 - Improve contact form styles
 - Translations updated

### Version 1.1.8

> Jul 22, 2020

**Fixes**
 - Removed add session param to url: 2.3.5 compatibility
 - Remove wrong data-mage-init in notifications

**Features**
 - Add custom grid severity styles
 - Add ticket preview (#15)
 - Add new ticket indicating

### Version 1.1.7

> Mar 2, 2020

**Fixes**
 - Fix Call to undefined method 'addBcc'

### Version 1.1.6

> Feb 13, 2020

**Fixes**
 - Add i18n translates for statuses,priotity,department
 - Improve translate on frontend (#14)
 - Email backward compatability with 2.3(3-4)
 - Marketplace data added 90fe85

### Version 1.1.5

> Jan 16, 2020

**Fixes**
 - Add AuthorName in email templates (re close #9)

### Version 1.1.4

> Nov 15, 2019

**Fixes**
 - Meqp improvements (severity 8)
 - Fix typo
 - Fix filename conflict for apache %2f+ AllowEncodedSlashes On (close #10)
 - Fix typo in department::addStoreIdFilter

### Version 1.1.3

> Oct 25, 2019

**Fixes**
 - MEQP2 Fix: md5 => sha1
 - Possible fix for store silter
 - Revert gravatar url
 - Installation instructions for clients added

### Version 1.1.2

> Sep 12, 2019

**Fixes**
 - Add param deparment for select by default in form
 - Add store filter(s)

### Version 1.1.1

> Jul 8, 2019

**Fixes**
 - Fix 'No captcha at default contacts form' #11
 - Fix get relitive path logic for attachments #10

### Version 1.1.0

> Jun 7, 2019

**Features**
 - Add author_name column

**Fixes**
 - Fix 'No contacts form when module disabled'


### Version 1.0.5

> Apr 25, 2019

**Fixes**
 - Fix Call to undefined method CurrentCustomer::getEmail() in ResourceModel/Ticket.php:206
 - Fix comma typos in email templates

### Version 1.0.4

> Apr 16, 2019

**Fixes**
 - Add Mail/Message::setFromAddress for 2.3.1 compataqbility

### Version 1.0.3

> Mar 18, 2019

**Features**
 - Added nl2br

**Fixes**
 - Fixed customer and order ui-select (s) js freezing

### Version 1.0.2

> Mar 11, 2019

**Features**
 - Added footer link
 - Added translations
 - Make priority labels translatable

**Fixes**
 - Fixed table prefix bug
 - Fixed in 'Warning: array_merge()' Model/Ticket/Source/Order.php:44
 - Fixed 'Warning: Invalid argument supplied for foreach' ResourceModel/Ticket.php:351

### Version 1.0.0

 -  Initial Release
