# Changelog

## 0.1.3 - 2026-12-17

### Changed

- Internal modernisation with Rector (typed class constants, form errors typed `mixed`), no behaviour change.
  The plugin already required PHP `^8.3`.

## 0.1.2 - 2026-10-16

### Changed

- Accepts `tmonier/sylius-channel-access-plugin` `^0.1 || ^0.2` (0.2 adds configurable restricted routes; the
  contract used by this plugin is unchanged).

## 0.1.1 - 2026-10-16

### Fixed

- The waiting and "registration received" pages are rendered in the locale of the visitor (it was
  the default locale), including the JSON 403 of the shop API; a forged locale falls back to the
  channel default.

## 0.1.0 - 2026-10-16

### Added

- Registration approval for the channels listed in `tmonier_sylius_registration_approval.channels`:
  the account created by a registration of the shop (page, registration after checkout, shop API) is
  `pending` until an administrator approves or rejects it. Four additive columns on
  `sylius_customer` (trait `ApprovalTrait`, migration `Version20261016300000`); existing customers
  stay `approved`.
- A pending or rejected customer is anonymous for `tmonier/sylius-channel-access-plugin`
  (decorated resolver) and gets a 403 waiting page (JSON 403 for the shop API) where an anonymous
  visitor would be sent to the login.
- Admin: *Customers > Registrations* (filter on the status, default pending), approve / reject
  buttons (POST, CSRF token, administration role), optional internal reason, decision stored with
  date and author, a decision is never replayed.
- E-mails of approval and rejection (Sylius mailer, seven languages); a mailer failure is logged and
  never blocks the decision.
- No account enumeration on the registration page and the shop API of the validating channels.
- Public contract: `ApprovalStatus`, `RegistrationApprovalManagerInterface`, `ApprovalDecidedEvent`,
  `VisitorApprovalInterface`, `ApprovalPolicyInterface`.

### Security

- Every self-service registration is `pending` whatever the channel (was: only on validating
  channels), closing the register-elsewhere-then-sign-in bypass.
- The duplicate e-mail path hashes a throwaway password (no timing difference).
- `tmonier:registration-approval:check` and a registration-time warning for a validating channel left
  in `open` mode.

### Compatibility

- Requires Sylius 2.3 and PHP 8.3 (the hook `condition` option does not exist in Sylius 2.2).
