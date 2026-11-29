# Changelog

## [Unreleased] — from 6746376 to 45bb90e (2026-11-29)

### Changed
- Newsletter sign-up at checkout no longer escapes the email address by hand before looking up or saving a member. The database layer already handles this safely, so the email is now used as typed.

### Fixed
- Closed a hole where anyone could change the newsletter settings or details of an existing customer by typing that customer's email address into the checkout while not logged in. If the email belongs to an existing member and the visitor is not logged in, the newsletter processing is now skipped. New members are still created for unknown emails.

### Dependencies
- `sunnysideup/ecommerce`: constraint changed from `*` to `5.x-dev`.
- `sunnysideup/campaignmonitor`: constraint changed from `*` to `5.x-dev`.
- No major version bumps are recorded. The delta file was not attached, so actual installed versions are unknown.

### ⚠️ Review carefully
- Security and user data: guests using an email already registered to a member are no longer subscribed or unsubscribed through the checkout. Check that this behaviour is acceptable to the business.
- Dependencies are pinned to `5.x-dev` branches, which are unstable development versions. This blocks installing with SilverStripe 6 versions of those modules.


To save time and speed up development, we do not maintain a change log.

Please see commit log on github for changes or contact Sunny Side Up for more information.
