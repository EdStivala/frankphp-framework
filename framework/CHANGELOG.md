# Changelog

## [3.0.1] - 2026-12-09

### Human-readable summary

FrankPHP 3.0.1 makes `users.accessed_at` show when a person last used the app, not just when they last signed in. Because sessions last 28 days, people rarely sign in, so the old value fell far behind real use. The value is now refreshed while the person uses the app, at most once an hour, and never while a platform user is acting as a tenant owner. There are no database, route or breaking changes.

### Added

- `Versions/FrankPHP_v3.0.1_upgrade_notes.md`.
- `codebase.md` §17 "Releasing FrankPHP (maintainer only)": the files involved and the release steps in order (version and changelog, codebase header, upgrade notes and migration, manifest, build, inspect, commit and tag, publish, verify). Moved here from the user docs site, where it no longer appears.

### Changed

- `users.accessed_at` now records the user's last access, not only their last sign-in. `AuthMiddleware` calls `UserService::recordLogin()` on logged-in requests, at most once an hour (it passes the stored `accessed_at`, and nothing is written while that is less than an hour old). It is not written during support access (`Session::supportAccess()`), so a platform user acting as a tenant owner changes neither person's `accessed_at`. Sign-in still always writes it. API-key requests do not.
- `UserService::recordLogin()` takes an optional third argument, `?string $lastAccessedAt = null`. Existing calls are unchanged.

### Removed

- `tests/boot_layout_test.php` and the `tests/` folder (added in 2.1.1 without the owner's instruction). `tools/build_release.php` no longer lists `tests` among its exclusions.

### Upgrade notes

1. Replace `framework/` as usual. No database migration and no app changes are needed.
2. Existing `accessed_at` values hold each person's last sign-in until they next use the app.
3. Screens that show `accessed_at` (the starter app's User Screen labels it "last login") now show last use. Change the wording in your own views if you want it to match.

## [3.0.0] - 2026-11-17

> **BREAKING RELEASE.** Passwords are removed. One screen signs people in and signs new people up with an emailed 6-digit code. The database must be migrated (`sql/migrations/v3.0.0_passwordless.sql`) and `app/` views, routes and config that mention passwords or `/signup` must be updated.

### Human-readable summary

FrankPHP 3.0.0 is passwordless. At `/login` a person enters an email address and is emailed a 6-digit code (a code only, no link). The code lasts 15 minutes, and 3 wrong guesses cancel it. At most 5 codes can be requested per hour per IP address. Known and unknown addresses behave identically until the code is verified. A known address with the right code is logged in. An unknown address with the right code gets a new tenant and an owner user straight away and is logged in, with no "create account?" step. When `signup.require_terms` is on, an unknown address is shown the Terms step before anything is created.

One email is now one user in one tenant (`users.email` is globally unique). Staying logged in lasts 28 days and renews while the person keeps using the app. A fresh install starts empty: there is no seeded tenant and there are no seeded users.

### Added

- `Core/Session.php`: `Session::start()` is now the only place a session is started. 28-day rolling session, `HttpOnly`, `SameSite=Lax`, `Secure` on HTTPS, session files in `app/private/sessions` (created on demand, mode 0700, git-ignored) so another site on the same PHP install cannot garbage-collect them early, an hourly cookie refresh, and idle-expiry destruction. `Session::destroy()` ends a session.
- `Services/LoginCodeService.php` (singleton): `requestCode()`, `verifyCode()`, `acceptTerms()`, `isTermsStepOpen()`, `cleanupExpiredCodes()`. Replaces `SignupService` and `PasswordResetService`.
- Table `login_codes` (`email`, `code_hash`, `attempts`, `expires_at`, `used_at`, `created_at`, `ip_address`, `user_agent`).
- Routes: `GET/POST /login/verify`, `POST /login/resend`, `GET/POST /login/terms`. `AuthController` actions `showVerify`, `verify`, `resend`, `showTerms`, `acceptTerms`.
- `User` model: `insertLoginCode()`, `invalidatePendingLoginCodes()`, `markLoginCodeUsed()`, `incrementLoginCodeAttempts()`, `findMostRecentPendingLoginCode()`, `countRecentLoginCodesByIp()`, `deleteExpiredLoginCodes()`.
- `EmailService::sendLoginCode()` and `Templates/LoginCodeEmailTemplate` (template key `login_code` for `mail.templates` overrides).
- `sql/migrations/v3.0.0_passwordless.sql` (hand-run, idempotent).
- App template views `auth/login-verify.php` and `auth/login-terms.php`.
- User and tenant operations (codebase.md §16.10). The framework supplies operations; the app owns the screens, friction and housekeeping, and the framework adds no routes, controllers or views for them. The user operations use the methods `User` inherits from `BaseModel` (`find()`, `save()`, `delete()`); no delete or role functions were added to the `User` model. `UserService::recordLogin()` now also uses the inherited `find()` and `save()`, and `User::updateLastAccessed()` is removed; a login sets `accessed_at` only and does not change `updated_at`. `Tenant` model: `deleteTenant(tenantId)` (the existing `ON DELETE CASCADE` removes the tenant's users). `UserService::deleteUser(tenantId, targetUserId)` refuses a user not in that tenant (`not_found`) and the owner (`owner_requires_tenant_delete`). `UserService::changeRole(tenantId, targetUserId, newRole)` refuses a user not in that tenant, a target who is `owner` or `platform` (`role_protected`), a new role of `owner` or `platform` (`role_not_assignable`), and an empty or over-50-character role (`validation`); it checks no list of roles, and sets `updated_at` with `Clock::nowUtcString()` before `save()`. `TenantService::deleteTenant(actingUser, tenantId)` refuses unless the acting user is the owner of that tenant or a `platform` user (`forbidden`). These services do not decide who may call them; the app does.
- `UserService::saveSettings()` now accepts `name` (trimmed, required, max 255; an invalid name fails the save). Timezone behaviour is unchanged. `email` remains not writable.
- `UserManagementService::getUserDashboard()`: each user row now also carries `tenantId`, so a screen listing users across tenants can act on the right tenant.
- App template: the root address `/` now sends a logged-in person to their own dashboard (`HomeController@root`, auth check only). Before, `/` went through the tenant check, which has no tenant in the address and so redirected to `/logout`, ending the 28-day login. **Apps with their own `/` route must make the same change.** `TenantMiddleware` itself is unchanged.
- App template (not shipped in the framework zip): worked example `Controllers/UserAdminController.php` with routes in `bootstrap.php` (delete my account, delete the tenant, edit or delete another user, edit or delete another tenant); editable name and "Delete my account" (role `user` only) on `settings/account-settings.php`, now titled User Settings and linked from the top-bar Profile item; owner-only "Delete tenant" on `settings/tenant-settings.php`, now titled Tenant Settings and linked from the top-bar tenant Settings item; new `settings/tenant-delete.php` (warning, type the tenant name), `users/user-edit.php` (platform or owner: edit a user's name, delete the user), `users/tenant-edit.php` (platform: edit a tenant's details, delete it by typing its name) and `partials/csrf-field.php`. The Users screen shows the logged-in person in a "Your details" card beside the stats and puts an edit icon on every other row (owner rows open Edit Tenant). Single deletes ask one confirmation; tenant delete needs the tenant name typed exactly (checked on the server). Every new POST form carries the CSRF token.

- Invites (codebase.md §16.11). `Services/InviteService.php` (singleton): `createInvite(email, tenantId, kind, invitedByUserId)`, `findOpenInvite(tenantId, token)`, `acceptInvite(tenantId, inviteId, accepted)`, `termsRequired()`; kinds `join_tenant` (joins the sender's tenant as `user`) and `new_tenant` (a new tenant as `owner`). Refused if the address has an account or a live invite from the sender's tenant; lasts 7 days, works once, cannot be cancelled. The invite is saved and its email sent in one transaction, so a failed send saves nothing. Only the token's SHA-256 hash is stored and the token is never returned. No code is needed to join: the link opens a welcome screen and the account is created only when the person presses its button (mail scanners open links). An accepted invite is deleted in the same transaction that creates the account.
- Table `invites` (`tenant_id` = the sender's tenant, `email`, `kind`, `invited_by_user_id`, `token_hash`, `expires_at`, `created_at`) and `Models/Invite.php`, which has no methods of its own (inherited tenant-scoped `where()`, `find()`, `fill()`, `save()`, `delete()` only). Added to `schema.core.sql` and as step 6 of `sql/migrations/v3.0.0_passwordless.sql`.
- Routes: `GET /invite/{tenant_id}/{token}` (`AuthController@showInvite`) and `POST /invite/accept` (`AuthController@acceptInvite`, CSRF-checked). `AuthController` now also injects `InviteService` and uses the session key `invite`.
- `Services/AccountService.php` (singleton): `create(email, placement, now, termsAcceptedAt, termsVersion, alsoInTransaction, via)` — the one place a new account is created, for sign-up and invites, in one transaction. Stores `terms_version` trimmed to 50 characters.
- `Services/JoinTenantAsUser.php`: the `SignupTenantResolver` for an owner's invite.
- `Services/Email/EmailAddress.php`: static `normalise()` and `isValid()`, the one place for email rules; callable from app code.
- `EmailService::sendInvite(email, inviteUrl, expiryDays)` and `Templates/InviteEmailTemplate` (template key `invite` for `mail.templates` overrides).
- Continue with Google (codebase.md §11), written without outside libraries. `Services/GoogleSignInService.php`: `authorizationRequest()` (Google's sign-in address with a random state and nonce) and `exchangeCode(code, expectedNonce)` (swaps Google's code for the address at Google's token endpoint by curl; checks issuer, audience, expiry and nonce; refuses an address Google has not confirmed — "Google did not confirm this email address."). Routes `GET /login/google` (`AuthController@googleStart`) and `GET /login/google/callback` (`AuthController@googleCallback`); session key `google_signin`. A confirmed address goes the same way as a correct code: known address signed in, unknown address to the terms step (when on) or a new tenant and owner.
- `LoginCodeService::signInConfirmedEmail(email, now = null)`: what happens once a person has proved an address (correct code or Google). `verifyCode()` now ends by calling it; behaviour unchanged.
- Optional sign-in keys `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `MICROSOFT_CLIENT_ID`, `MICROSOFT_CLIENT_SECRET` (`app/env.example`), read into a new `oauth` section of `app/Config/config.php`. The sign-in screen shows a "Continue with Google" button, disabled unless both Google keys are set. Microsoft sign-in is not built in this release: its keys are stubs for a future release and its button is commented out in `auth/login.php`, so setting them enables nothing.
- `Core/Url.php`: static `Url::isHttps()` (moved from `Session`) and `Url::baseUrl()`, the one place the site's address is built — used for invite links, the Google return address and the `Secure` cookie flag.
- `Session::csrfToken()` and `Session::csrfValid(array $data)`: the one place the CSRF token is made and checked.
- Support access (codebase.md §11): a `platform` user logs in as a tenant owner at will, with no record kept. Routes `POST /tenant/{tenant_id}/support/start` (`AuthController@supportStart`, field `target_tenant_id`) and `POST /tenant/{tenant_id}/support/stop` (`AuthController@supportStop`), both CSRF-checked. `UserService::ownerForSupportAccess(actingUser, tenantId)` (refuses anyone not `platform` and a tenant with no owner; finds the owner with the inherited `User::where()`) and `UserService::platformUserForSupportReturn(userId, tenantId)` (re-checks the returning user with the inherited `User::find()`). The platform user's `user_id` and `tenant_id` are kept in the new session key `support`. Neither step calls `recordLogin()`, so nobody's last login changes. `Session::supportAccess()` is true while support access is on.
- App template: a Capture Tenant button on Edit Tenant (`users/tenant-edit.php`, which also gains a top row with Back to Users on the left and Capture Tenant on the right). During support access the whole top bar is red (`.topbar--support` in `app-header.css`, set in `layouts/app-main.php`) and `partials/app-header.php` shows a Release Tenant button and an "Acting as Tenant Owner" chip, centred.
- App template views `auth/invite-welcome.php` (welcome screen; terms checkbox when terms are on; button "Let me see") and `auth/invite-expired.php`. App template: an Invite button and modal on the Users screen (`users/management-dashboard.php`), `UserAdminController@sendInvite` with route `POST /tenant/{tenant_id}/users/invite` (owner sends `join_tenant`, platform sends `new_tenant`), results in the standard banner.

### Changed

- `BaseModel::save()` now writes `updated_at` on update, like any other property; only `id`, `created_at` and `tenant_id` are excluded from the UPDATE clause. `BaseModel` never sets `updated_at`: the Service is responsible for setting it with `Clock::nowUtcString()` before `save()` when a change counts as an update. A property the Service did not change is written back as fetched. **Apps:** a model that declares `updated_at` on a table using `ON UPDATE CURRENT_TIMESTAMP` will now have the fetched value written back, so MySQL no longer updates it; the Service must set it.
- `AccountSettingsController@save` and `TenantSettingsController@save` now check the CSRF token (`Session::csrfValid()`, the same mechanism as the sign-in forms). A post without a valid `csrf_token` field is refused and redirected back with `?error=invalid_request`. **Apps must add the `csrf_token` hidden field to their account and tenant settings forms** (the template uses `Views/partials/csrf-field.php`), or those forms stop saving.
- `/login` is the one sign-in and sign-up screen. `AuthController` is rewritten and no longer has any password handling or `$_SESSION` lockout counters; the per-code `attempts` column replaces them. Every POST form in the flow carries the CSRF token.
- CSRF is made and checked in one place. `AuthController`'s own `csrfToken()` / `validateCsrfToken()` and the private `validCsrf()` copies in `TenantSettingsController`, `AccountSettingsController` and the template's `UserAdminController` are removed in favour of `Session::csrfToken()` / `Session::csrfValid()`. The sign-in views (`login`, `login-verify`, `login-terms`, `invite-welcome`) now include `Views/partials/csrf-field.php` like every other form, and `AuthController` no longer passes `$csrfToken` to them. Same session key, token and comparison as before. **Apps with their own copies of these views must replace the `$csrfToken` hidden input with the partial.**
- `AuthController`: every change of signed-in person (each sign-in, support access start and stop) now goes through one private helper, `switchSessionUser()` (new session id, in-flight sign-in keys cleared, `support` set or cleared). Sign-in behaviour is unchanged, except that a normal sign-in also ends support access.
- `AuthController`'s constructor gains `GoogleSignInService` and `$config` (wired in `framework/bootstrap.php`); every render of the sign-in screen goes through one helper, `loginView()`, which passes `$googleEnabled` and `$microsoftEnabled`.
- `users.email` is globally unique (`uq_users_email` replaces `uq_users_tenant_email` in `schema.core.sql`; the migration adds the new key and drops the old one, so a migrated database is identical to a fresh install).
- Account creation moved from a private method in `LoginCodeService` to `AccountService::create()`, used by both sign-up and invites; behaviour is unchanged. `LoginCodeService`'s constructor gains a last argument `accountService` (existing positional calls still work). `LoginCodeService::normaliseEmail()`, `isValidEmail()` and `deriveNameFromEmail()` (private) are removed in favour of `EmailAddress` and `AccountService`.
- `EmailService`'s send methods build their `EmailMessage` through one private helper, `sendTemplated()`. `EmailMessage::isValid()` uses `EmailAddress::isValid()` (adds the 255-character limit). `TenantNameGenerator` uses `EmailAddress::normalise()`.
- New users are created with the methods `User` inherits from `BaseModel`. `AccountService::create()` (account creation) builds a `User`, calls `fill()` and `save()`, then reads the user back with `User::where(tenantId, 'email', email)` to get the new id and confirm the save. `save()` still returns true/false only.
- `UserService::saveSettings()` now uses the inherited `find()`, `fill()` and `save()`, and sets `updated_at` itself with `Clock::nowUtcString()` when there is something to save. Differences from v2: a user not found in that tenant now returns false (v2 returned true while writing nothing), and a timezone posted as `-1` is stored as NULL (`fill()` rule).
- `UserManagementController` and `UserManagementService` moved from the framework to the app template (`App\Controllers\UserManagementController`, `App\Services\UserManagementService`), with the `GET /tenant/{tenant_id}/users` route and both container bindings now in `app/bootstrap.php`, so an app can change who sees the Users screen and what it shows. The service now lists each tenant's users with the inherited `User::all()` and takes only the `Tenant` model. **Apps that use the Users screen must copy both files, the route and the two bindings into their own `app/`.**
- `User::$terms_accepted_at` and `User::$terms_version` are now public properties. `find()` loads them and `save()` writes them back as fetched, so recorded consent only changes if a Service sets them.
- The terms step moved. With `signup.require_terms` on, an unknown email that has verified its code sees the terms step (`/login/terms`) before the tenant and user are created. Acceptance time and `terms_version` are written on the new `users` row. Existing users are never shown it. The `signup` config keys are unchanged.
- The "email verified, awaiting terms" state lives in the session and expires after 15 minutes.
- The platform-owner signup alert is unchanged from v2: sent when an address with no account requests a code, and again when the account is created.
- The resend form on the verify screen is no longer nested inside the verify form (fixes the broken Resend button).
- `AuthMiddleware` and `app/public/index.php` use `Session::start()` instead of `session_start()`.
- `schema.core.sql`: no seed rows. The first-boot comment in `Core/Database.php` is updated.
- `LoginCodeService`'s container factory verifies the v2.1.0 terms columns on `users` (was `users` and `signup_tokens`) when `signup.require_terms` is on.
- `codebase.md` §2, §3, §5, §7, §8, §9, §10, §11, §12, §13, §14, §15, §16 describe v3 only.
- App template (`app/`, not shipped in the framework zip): `auth/login.php` rewritten; `auth/terms.php`, `bootstrap.php`, `Config/config.php`, `MYAPP.md` no longer mention passwords or a separate sign-up.

### Removed

- `EmailService::getBaseUrl()`: replaced by `Frank\Core\Url::baseUrl()`, which also honours a proxy's `X-Forwarded-Proto` header (the old method did not, so behind a proxy it built `http://` links). **Apps that call `getBaseUrl()` must switch to `Url::baseUrl()`.**
- The `admin` role. Tenant Settings is now `owner` only (`TenantSettingsController::requireAdmin()` renamed `requireOwner()`), and the Users screen and its nav links are `platform` and `owner` only. `.role-badge--admin` is removed from `app-pages-users.css`. The `role` column is unchanged; **existing `admin` users now get no more access than `user`** (the template's "Delete my account" is shown to role `user` only, so they do not see it).
- `User::insertUser()` and its private helper `buildInsert()`, `User::saveSettings()`, `User::updateLastAccessed()` and `User::allByTenant()`: replaced by the methods `User` inherits from `BaseModel`. **Apps that call any of these directly must switch to `find()` / `fill()` / `save()`.**
- Passwords: `users.password_hash`, the `User::$password_hash` property, `User::updatePasswordHash()`, password login.
- The forgot/reset-password flow: routes `/forgot-password` and `/reset-password`, the `AuthController` actions, `PasswordResetService`, `PasswordResetEmailTemplate`, `EmailService::sendPasswordReset()`, the `password_reset` template key, and the `password_reset_tokens` table.
- The two-step sign-up: every `/signup` route (`GET /signup`, `POST /signup`, `/signup/verify`, `/signup/resend`) — `/signup` now returns not-found, so links to it must point at `/login`; `SignupController`, `SignupService`, `SignupVerificationEmailTemplate`, `EmailService::sendSignupVerification()`, the `signup_verification` template key, the `signup_tokens` table, and the signup token methods on `User`.
- The seeded tenant and the two seeded users (`owner@tenant1.com`, `user@tenant1.com`).
- App template views `auth/signup.php`, `auth/signup-verify.php`, `auth/forgot-password.php`, `auth/forgot-password-sent.php`, `auth/reset-password.php`, `auth/reset-password-error.php`.

### Upgrade notes

1. Back up the database.
2. Find duplicate emails and resolve them by hand, because one email can now exist only once: `SELECT email, COUNT(*) FROM users GROUP BY email HAVING COUNT(*) > 1;`. The migration stops at its first step if any exist.
3. Replace `framework/` and deploy.
4. Run `framework/sql/migrations/v3.0.0_passwordless.sql` against the app database. It adds the unique key, creates `login_codes`, then drops `password_hash`, `password_reset_tokens` and `signup_tokens`. Nobody can sign in with a password after this.
5. Copy the new `app/Views/auth/login.php`, `login-verify.php` and `login-terms.php` into your `app/Views/`, and delete the old password and sign-up views. Remove any link or text in your own views about passwords, "forgot password" or `/signup`.
6. In `app/public/index.php`, replace the `session_start()` block with `\Frank\Core\Session::start();`.
7. In `app/Config/config.php`, rename any `mail.templates` overrides: `signup_verification` becomes `login_code` (same method signatures), and `password_reset` is no longer used.
8. Make sure the web server user can create `app/private/sessions` (mode 0700). Everyone is signed out once, because sessions move to the new folder.
9. To use invites, copy `app/Views/auth/invite-welcome.php` and `invite-expired.php` into your `app/Views/auth/`. The `invites` table comes with step 6 of the migration. Sending invites is up to your app: the template's Users screen, `UserAdminController@sendInvite` and its route are a worked example.
10. Continue with Google (optional): add the four `GOOGLE_*` / `MICROSOFT_*` keys from `app/env.example` to your `app/.env` (empty is fine; the Microsoft ones are stubs for a future release), add the `oauth` section to your `app/Config/config.php`, and copy the new `app/Views/auth/login.php` (it has the Google button). To turn Google on, register the app with Google, add `{your site}/login/google/callback` as an authorised redirect URI (exactly), and put the client ID and secret in `app/.env`.
11. Replace any call to `EmailService::getBaseUrl()` with `\Frank\Core\Url::baseUrl()`, and in your own copies of the sign-in views replace the `$csrfToken` hidden input with `<?php include APP_VIEWS_DIR . '/partials/csrf-field.php'; ?>`.
12. Support access (optional): the framework routes are there for every app; the screens are yours. To use the template's, copy the Capture Tenant form from `app/Views/users/tenant-edit.php`, the `Session::supportAccess()` block from `app/Views/partials/app-header.php`, the `topbar--support` class on the `<header>` in `app/Views/layouts/app-main.php`, and the `.topbar--support` rules from `app/public/assets/css/app-header.css`.

## [2.2.0] - 2026-10-19

### Human-readable summary

FrankPHP 2.2.0 lets the platform operator see every user on the site. On the Users dashboard, a `platform` user now sees users from all tenants, with a Tenant column. `owner` and `admin` still see only their own tenant. The app template now hides the Users links from the `user` role, which could previously see them but was refused on click.

Tenant isolation is unchanged. The all-tenants view is decided only by the logged-in user's role, and it is built from the existing single-tenant queries, so the framework has no query across the whole users table. There are no schema or route changes. `codebase.md` also gains the foundational principle "Reuse Before You Add".

### Added

- `Versions/FrankPHP_v2.2.0_upgrade_notes.md`.
- Users dashboard (`GET /tenant/{tenant_id}/users`): a `platform` user now sees users from **every** tenant, with a Tenant column. `admin` and `owner` still see their own tenant only. `UserManagementService` takes the existing `Tenant` model and reuses `Tenant::findAll()` and `User::allByTenant()`, so no new model method and no unscoped User query were added. The result carries `crossTenant` (bool), and each row carries `tenantName`.

### Changed

- `UserManagementController`: the docblock now states the real access rule (`platform`, `admin`, `owner`) and the per-role scope. The controller passes `crossTenant` to the view.
- `bootstrap.php`: the `UserManagementService` binding injects `tenantModel: new \Frank\Models\Tenant()`. Apps that construct the service themselves must pass it.
- `codebase.md` §2, §13 and §16 (service table) describe the platform cross-tenant scope.
- App template (`app/Views/`, not shipped in the framework zip): `users/management-dashboard.php` shows the Tenant column and an "All tenants" subtitle when `crossTenant` is true. `partials/app-nav.php` and `partials/app-header.php` hide the Users link from role `user`. Before this change, users saw the link and were redirected with `?error=forbidden`.
- `codebase.md` §1 adds the foundational principle "Reuse Before You Add". It applies to every layer of framework and application code: reuse existing methods before adding new ones, write new methods as general operations, state which existing methods a change reuses, justify every new method, and remove unused or duplicate methods immediately.

### Upgrade notes

1. Replace `framework/` as usual. No database migration is needed.
2. Copy the app view changes (the Tenant column and the role check on the Users links) into your `app/Views/`. See `Versions/FrankPHP_v2.2.0_upgrade_notes.md`. If you skip this, the dashboard still works, without the Tenant column.
3. Only if your app constructs `UserManagementService` itself: also pass `tenantModel: new \Frank\Models\Tenant()`.

## [2.1.1] - 2026-09-30

### Human-readable summary

FrankPHP 2.1.1 is a small hardening release. **v2.1.0 did not change how the framework finds the app.** Since v2.0.0, `APP_BASE_DIR` has been the project root, the folder that contains both `framework/` and `app/`. An install whose `app/public/index.php` still used the pre-2.0 form, `define('APP_BASE_DIR', dirname(__DIR__, 1))`, usually kept running only because of local edits to its `framework/` copy. Replacing `framework/` on upgrade removed those edits. Boot then failed with a misleading `.env file not found at: <project>/app/app/.env`.

`framework/bootstrap.php` now checks the layout before loading `.env`. If `APP_BASE_DIR` points at `app/`, it stops with a message that quotes the two correct `index.php` lines. The stale doc comments that showed the pre-2.0 form have been corrected. A new pre-release test covers both layouts. There are no schema or behaviour changes for correctly configured installs.

### Added

- `bootstrap.php` section 1b, the layout guard. It throws a `RuntimeException` when `APP_BASE_DIR/app/bootstrap.php` is missing. It gives an actionable message when `APP_BASE_DIR` is the `app/` folder and a generic one otherwise.
- `tests/boot_layout_test.php`, a plain PHP CLI check that boots throwaway project trees in both layouts. Run it before every release. It is excluded from release zips.
- `Versions/FrankPHP_v2.1.1_upgrade_notes.md`.

### Changed

- `bootstrap.php`: the header comment now states the `APP_BASE_DIR` contract. No paths changed.
- `Core/Env.php` and `Services/Email/EmailService.php`: the usage doc comments now show `APP_BASE_DIR . '/app/...'` instead of the pre-2.0 form.
- `codebase.md` §2 lists `tests/`. §3 states the `APP_BASE_DIR` contract and the layout guard.

### Fixed

- A misconfigured `APP_BASE_DIR` failed with the misleading `.env file not found at .../app/app/.env`. It now fails with an actionable message.

### Upgrade notes

1. Check that `app/public/index.php` uses `define('APP_BASE_DIR', dirname(__DIR__, 2));` and `require_once APP_BASE_DIR . '/framework/bootstrap.php';`.
2. Replace `framework/` as usual. If you are coming from 2.0.x, also run the 2.1.0 migration (`Versions/FrankPHP_v2.1.0_migration_notes.md`).
3. See `Versions/FrankPHP_v2.1.1_upgrade_notes.md` if the site fails to boot.

## [2.1.0] - 2026-09-30

### Human-readable summary

FrankPHP 2.1.0 changes what a new signup means. **Every verified signup now creates its own tenant, and the person signing up becomes that tenant's `owner`.** Before this release every signup was dropped into tenant 1 as a plain `user`, which blocked real self-service signups on live apps. The tenant is named automatically from the signup email, with no extra form field: a business address like `jane@acme-corp.com` becomes "Acme Corp", and a free-mail address like `jane@gmail.com` becomes "Jane's Workspace". The owner can rename it in Tenant Settings. Tenant, user and token are written in one database transaction, so a failure never leaves an orphan tenant. The rule is a swappable policy point (`SignupTenantResolver`), so apps with a different business model (for example invite-into-existing-tenant) can replace it in `app/bootstrap.php`.

It also adds **opt-in Terms & Conditions acceptance at signup**. When an app sets `$config['signup']['require_terms']`, the framework rejects signups that haven't accepted the terms (server-side, not just a disabled button) and records the UTC time of acceptance and the terms version on the user. With the flag absent, behaviour is exactly as v2.0. This release adds four columns, so **existing installs must run a one-off, idempotent migration script before enabling the flag** (see Upgrade notes).

Smaller fixes: the auto-login after signup now records the login (`accessed_at` was left NULL before), and the starter verify page no longer auto-submits on the 6th digit, which could fire a second request that logged the new user straight back out.

### Added

- `Services/SignupTenantResolver.php` — interface and policy point: `resolve(email, name): array{tenant_id, role, tenant_name?}`, called inside the signup transaction. Container singleton; replace with `$container->override()`.
- `Services/CreateTenantForSignup.php` — default resolver: new tenant per signup, role `owner`.
- `Services/TenantNameGenerator.php` — pure helper: default tenant name + slug from an email (business domain → organisation name, two-part suffixes like `co.uk` handled; free-mail → "<Name>'s Workspace"; ASCII-transliterated slugs).
- `TenantService::create(name, baseSlug, companyEmail): int` — owns slug uniqueness (`-2`, `-3`… suffixes; UNIQUE index as final guard with retry on collision).
- `Tenant::slugExists(slug)`, `Tenant::insertTenant(name, slug, companyEmail, createdAt)`.
- `Database::transaction(callable)` — commit on return, rollback and rethrow on any Throwable.
- Opt-in config `$config['signup']['require_terms']` (bool, missing = off) and `$config['signup']['terms_version']` (string, optional).
- Columns `terms_accepted_at DATETIME NULL` and `terms_version VARCHAR(50) NULL` on `users` and `signup_tokens`.
- `sql/migrations/v2.1.0_signup_terms.sql` — idempotent migration for existing installs (each `ALTER` guarded by an `information_schema` check).
- `Versions/FrankPHP_v2.1.0_migration_notes.md`.
- `ServiceResult` failure type `terms_required` from `SignupService::initiateSignup()`.
- Signup-route check: with `require_terms` on and the columns missing, `SignupService`'s container factory throws a `LogicException` naming the migration script. It runs only on signup routes and only when the flag is on.
- `codebase.md` §16.9 "Signup: Tenant Creation and Terms Acceptance".

### Changed

- `SignupService`:
  - The constructor adds trailing `tenantResolver`, `requireTerms` (default false) and `termsVersion`.
  - `initiateSignup()` adds a trailing `$termsAccepted`. It enforces acceptance when the flag is on and stamps it with `Clock::nowUtcString()` at step 1.
  - `completeSignup()` runs resolver, user insert and token update in `Database::transaction()`, copies terms acceptance from the token to the user, and puts the tenant name and role in the platform-owner alert. The hardcoded `$defaultTenantId = 1` / role `user` is gone.
  - `resendCode()` carries terms acceptance onto the replacement token.
- `SignupController`:
  - Now injects `UserService`, and `completeSignup()` calls `recordLogin()` after auto-login. A failure there is logged, not fatal.
  - `initiateSignup()` passes `terms_accepted` to the service, and passes it back to the view on error so the box stays ticked.
- `User::insertUser()` and `User::insertSignupToken()` take optional trailing `termsAcceptedAt, termsVersion`. The columns are only written when `termsAcceptedAt` is non-null, so un-migrated installs keep working while the flag is off. They are deliberately not public properties (`BaseModel::save()` would otherwise be able to overwrite consent).
- `bootstrap.php`:
  - `SignupTenantResolver` binding.
  - `SignupService` factory reads `$config['signup'] ?? []`.
  - `SignupController` receives `UserService`.
- `sql/schema.core.sql` — new columns for fresh installs.
- `tools/build_release.php` — `Versions` added to `required_files`, so migration notes ship in the release zip alongside `sql/migrations/`.
- `codebase.md` — §2, §7, §8.2, §9, §11, §13, §16.1–16.7 updated for all of the above. Header version brought up to date (it still said 2.0.0).

### Upgrade notes

1. Replace `framework/` as usual.
2. **Signup behaviour change:** new signups now create their own tenant as `owner`. If your app needs signups to join an existing tenant, override `SignupTenantResolver` in `app/bootstrap.php` before deploying. `codebase.md` §16.9 has a pre-2.1 behaviour example.
3. Run `framework/sql/migrations/v2.1.0_signup_terms.sql` against each environment's database. It is safe to run more than once, and existing users keep NULL (do not backfill).
4. Only then, optionally, add `'signup' => ['require_terms' => true, 'terms_version' => '…']` to `app/Config/config.php`. Make sure your signup view posts `terms_accepted=1`, renders `$error`, and re-ticks the box from `$terms_accepted`.
5. Upgraded apps don't receive new starter views. Copy `app/Views/auth/terms.php`, `App\Controllers\LegalController` and the `/terms` route from the starter if wanted, and **replace the placeholder terms text**.

### Note on this release's scope

This entry covers `framework/` only, per §15.3. The starter `app/` also changed, as application-owned content:

- `Config/config.php` has a `signup` section (enabled).
- `Views/auth/signup.php` has the Terms checkbox.
- `Views/auth/signup-verify.php` no longer auto-submits and has a submit-once guard.
- New `Views/auth/terms.php` placeholder, `Controllers/LegalController.php` and `GET /terms` route.
- The broken, unused `Views/layouts/legal.php` (a leftover from another site, referencing non-existent includes) was removed.

## [2.0.1] - 2026-09-29

### Human-readable summary

Update to User Privilages to introduce the idea of Platform as being a user tagged in the User Table as Platform and will be able to work cross tenant. This is a super user above a Tenant Owner and sets the foundation for building the New Tenant Sign up process in the next release

### Added

- None in `framework/`. (Project-root `README.md` and `LICENSE` were added alongside this release.)

### Changed

- `Controllers/UserManagementController.php` — the role check now admits `platform` as well as `admin` and `owner`.

### Removed

- None.

### Note on `platform`

`platform` is not yet cross-tenant: `AuthMiddleware` still returns 403 when the user's `tenant_id` differs from the route's, and `TenantSettingsController` still checks only `admin`/`owner`.

## [2.0.0] - 2026-08-06

### Human-readable summary

FrankPHP 2.0.0 is the **framework/application split**: the single project folder is now two independent sibling folders, `framework/` and `app/`, each with its own PSR-4 namespace root (`Frank\` and `App\`, no searching or fallback between them). `framework/` contains nothing but framework-owned code and is meant to be replaced wholesale on every future update. `app/` — routes, business logic, and now also `Views/`, `public/`, `Config/config.php`, `.env`, and `MYAPP.md`, all of which used to live inside the framework folder — is never touched by an update once a developer has customized it. This is the precursor to publishing FrankPHP as a public GitHub repository rather than a Gumroad zip.

Every framework class was renamed from `App\` to `Frank\`. `HomeController` — the starter dashboard controller — moved to `app/Controllers/` as app-owned demo content, since every real application replaces it. Several real bugs were found and fixed along the way, not just moved: a schema-path resolution bug, a double database-seeding bug, an infinite-redirect-loop bug in `TenantSettingsController`'s forbidden-access check, and hardcoded BitFitter branding sitting in framework defaults (`EmailMessage`'s sender fallback). The `Container` and `Router` both gained an explicit `override()` method — `singleton()`/`bind()`/`add()` now throw on a duplicate id/route instead of silently allowing one framework component to shadow another, and `override()` is the one deliberate way to replace one on purpose. `EmailService`'s three framework-required email flows (signup verification, password reset, platform-owner alert) are now overridable per-application via `config('mail.templates')`, without ever editing the framework's own template files.

A broken, unused feature (`cron_task_reminders.php` — referenced a non-existent `Task` model and was hardcoded to a different project's domain) was removed outright rather than migrated. `codebase.md` itself received a full accuracy pass — the directory structure, route tables, and numerous `App\Core\...` references throughout the document were still describing the pre-split, single-folder layout and have been corrected.

### Added

- **`app/` as a sibling of `framework/`** — the application half of the split: `Controllers/`, `Models/`, `Services/`, `Presenters/` (empty, ready for application code), plus `Views/`, `public/`, `Config/config.php`, `.env`/`env.example`, `MYAPP.md`, and `Scaffold/examples/` (cookbook-style reference implementations — organization, media, form-presenter, video-library — moved out of live framework code, not deleted).
- `Controllers/AccountSettingsController.php` — per-user account settings, no role restriction (distinct from `TenantSettingsController`, which is admin/owner-only).
- `Container::override(id, factory, shared = true)` and `Router::override(method, pattern, handler, middleware)` — the one supported way to deliberately replace a framework-registered binding or route from application code.
- `Database::runSchemaFileIfMissingTable()` promoted to a general-purpose primitive — applications may now call it a second time for their own `app/sql/schema.app.sql`, guarded by an application-chosen sentinel table. Wired into `app/bootstrap.php` behind a `file_exists()` guard, so it's a no-op until an application actually creates that file.
- `config('mail.templates')` — optional per-application overrides for the three framework-required email templates (signup verification, password reset, platform-owner alert). Framework ships working defaults; nothing needs configuring for a fresh install to send correct email.
- `codebase.md` §16.7 "Extending Framework-Owned Tables" — documents the supported pattern (a satellite table with a foreign key, never editing `tenants`/`users` directly) for applications that need to attach their own data to a tenant or user.
- `codebase.md` §16.8 "Overriding Framework Email Templates" — documents the `mail.templates` mechanism above, including the exact static method signature each override must implement.
- `FRANK_VERSION` constant, read once from `framework/VERSION`, shown in the starter app's sidebar footer.
- `Services/Email/Templates/PlatformOwnerSignupAlertTemplate.php` — replaces `TenantOwnerAdvisoryTemplate.php` (renamed; see Changed).
- `sql/schema.core.sql` — replaces `sql/schema.sql` (renamed; see Changed).

### Changed

- Every framework class renamed from `App\` to `Frank\` — `Core/`, `Controllers/`, `Middleware/`, `Models/`, `Services/`. Two independent, single-path PSR-4 mappings (`Frank\` → `framework/`, `App\` → `app/`); a class's namespace alone determines where it's found, no searching.
- All framework routes now consistently use fully-qualified `Frank\Controllers\...` handler strings and `Frank\Middleware\...` middleware strings. Previously an inconsistent mix of bare shorthand and `App\`-prefixed strings, some of which were already wrong before this release.
- `framework/bootstrap.php` now hard-requires `app/bootstrap.php` as its final step, passing `$container`/`$router`/`$config` already in scope. A missing `app/bootstrap.php` is a fatal boot error by design.
- `Core/Database.php` — fixed a schema-path resolution bug (was resolving one directory too high); removed a redundant hardcoded seed-data `INSERT` that ran alongside `schema.core.sql`'s own seed data, which caused double-seeding. `schema.core.sql`'s seed data (one tenant, two users, password `password`) is now the sole source.
- `Core/BaseController::view()` simplified — no more namespace branching; always resolves against `APP_VIEWS_DIR`, a constant defined once in `framework/bootstrap.php`.
- `Controllers/TenantSettingsController.php` — fixed a real bug: the forbidden-access check redirected a rejected user back to the exact same gated route, causing an infinite redirect loop for any non-admin/owner user who hit it (browsers reported this as a connection failure, not a permissions error). Now redirects to the tenant dashboard, matching the pattern already used correctly in `UserManagementController`.
- `Services/Email/EmailMessage.php` — removed hardcoded `noreply@bitfitter.me` / `BitFitter` / `hello@bitfitter.me` constructor defaults. `from` and `fromName` are now required arguments; every call site already supplied them explicitly, so this is a dead-code removal, not a behavior change — but it closes off a landmine for any future caller that forgot to.
- `Services/Email/EmailService.php` — the three framework-required send methods now resolve their template class through `config('mail.templates')` before falling back to the framework default (see Added). `sendPlatformOwnerSignupAlert()` renamed from `sendTenantOwnerAdvisory()` — it alerts a single platform-wide operator address (`MAIL_SITE_ADMIN`), not a per-tenant owner, which the old name implied incorrectly.
- `tools/build_release.php` — `required_files`/`exclude_paths` updated to match the post-split `framework/` structure. Previously still expected `Config/config.php`, `Views/`, `public/`, `private/`, and `Helpers/` to exist inside `framework/` — none of them do anymore.
- `codebase.md` — full accuracy pass. The directory structure (§2) was completely rewritten for the split; numerous `App\Core\...` references throughout the document (Clock, Container, BaseController, BaseModel, Database) corrected to `Frank\Core\...`; removed two phantom references to a `UserController.php`/`GET /me` route that don't exist in the real codebase; corrected the dashboard route's ownership (app-owned, not framework-owned) in three places; documented `Container::override()`/`Router::override()`, which had never been written up.

### Removed

- `cron_task_reminders.php` and `Services/Email/Templates/TaskReminderEmailTemplate.php` — a broken, unused feature. Referenced a `Task` model that doesn't exist and was hardcoded to an unrelated project's domain. Deleted outright rather than migrated.
- `POST /api/v1/tenant/{tenant_id}/organizations` (`Api\V1\OrganizationController`) is no longer a live framework route — the controller moved to `app/Scaffold/examples/organization/` as a reference implementation. An application that wants this endpoint now copies the example in rather than getting it by default.

### Note on this release's scope

This entry covers `framework/` only, per §15.3 — that's what `CHANGELOG.md` tracks. The starter content shipped in `app/` (branding genericized, several broken image paths and a dead-title bug fixed, a forbidden-access flash-message convention established) changed too, but as application-owned content it isn't itemized here.

## [1.4.0] - 2026-06-09

### Human-readable summary
FrankPHP 1.4.0 introduces the framework's first built-in admin view: the **User Management Dashboard**, available to any user with role `owner` or `admin` at `GET /tenant/{tenant_id}/users`.

The dashboard provides a tenant-scoped view of all users with four KPI stat cards and a full sortable user table. All data preparation follows the existing Service → Controller → View contract — the view receives flat, named scalars and performs no computation.

A new framework service (`UserManagementService`) and controller (`UserManagementController`) are added as framework-owned components. The `User` model gains one new query method. A new CSS file (`app-pages-users.css`) introduces reusable stat card and user table classes. The sidebar nav gains a Users entry, visible to all authenticated users but the dashboard redirects non-admin/owner roles to the dashboard with an error.

This release also corrects long-standing inaccuracies in `CODEBASE.md`: the directory structure, framework table schemas, design token values, and container bindings table are all brought up to date. The mandatory documentation rule (§15.3) is extended to cover framework changes (CODEBASE.md + CHANGELOG.md) as a first-class obligation alongside application changes (MYAPP.md).

### Added

- `Services/UserManagementService.php` — new framework-owned service singleton.
  Public method: `getUserDashboard(int $tenantId, array $user, array $tenant, array $config): ServiceResult`
  - Fetches all users for the tenant via `User::allByTenant()` in a single query.
  - Computes four KPI stats from that result set with no additional DB round-trips:
    - `totalUsers` — total user count for the tenant
    - `activePercent` — percentage of users who have logged in at least once (accessed_at IS NOT NULL)
    - `neverLoggedIn` — count of users where accessed_at IS NULL
    - `inactiveThirtyDays` — count of users who have logged in before but not in the last 30 days (Clock::utcOffsetString('-30 days') cutoff)
  - Resolves display timezone via `Clock::resolveTimezone()`.
  - Formats `created_at` and `accessed_at` for each user row into display-ready strings via `Clock::formatUtcForTimezone()`. Sets `lastLoginLabel` to `'Never logged in'` and `hasLoggedIn` to `false` for null `accessed_at`.
  - Returns `ServiceResult` with `users` (display-ready rows), `totalUsers`, `activePercent`, `neverLoggedIn`, `inactiveThirtyDays`.
  - Registered as a singleton in `bootstrap.php`.

- `Controllers/UserManagementController.php` — new framework-owned controller.
  Method: `index(Request $request, array $params)`
  - Role-gates to `admin` and `owner` — non-privileged users are redirected to dashboard with `?error=forbidden`.
  - Delegates entirely to `UserManagementService::getUserDashboard()`.
  - Passes five flat variables to the view: `users`, `totalUsers`, `activePercent`, `neverLoggedIn`, `inactiveThirtyDays`.
  - Injects `UserManagementService` and `$config` via constructor.
  - Registered as a `bind()` (per-request) in `bootstrap.php`.

- `Views/users/management-dashboard.php` — new framework view.
  - Four stat cards in a responsive 2×2 (mobile) / 4-across (desktop) grid using `.stat-card`.
  - Full user table using `.users-table` with columns: Email, Name, Role (`.role-badge`), Joined, Last Login.
  - Empty-state message when tenant has no users.
  - Uses `app-main.php` layout. Sets `$pageTag = 'Users'` to activate the nav entry.
  - All displayed values are pre-computed scalars — no computation, no Clock calls, no business logic.

- `public/assets/css/app-pages-users.css` — new framework CSS file.
  Reusable classes introduced:
  - `.stat-card` — KPI summary tile (white card, border, hover shadow)
  - `.stat-card-icon` — square icon container within a stat card
  - `.stat-card-icon--primary` — brand-primary glass background variant
  - `.stat-card-icon--success` — green background variant
  - `.stat-card-icon--warning` — amber background variant
  - `.stat-card-icon--danger` — red background variant
  - `.stat-card-body` — text container within a stat card
  - `.stat-card-value` — large numeric value display
  - `.stat-card-label` — small descriptive label below value
  - `.users-table` — full-width tenant user list table
  - `.users-table .col-email` — bold email cell
  - `.users-table .col-date` — muted date cell
  - `.users-table .col-never` — italic muted cell for "Never logged in"
  - `.role-badge` — pill label for user role display
  - `.role-badge--owner` — brand-primary glass variant
  - `.role-badge--admin` — green variant
  - `.role-badge--user` — neutral grey variant

- `User::allByTenant(int $tenantId): array` — new model method.
  Returns all user rows for a tenant (`id`, `tenant_id`, `email`, `name`, `role`, `created_at`, `accessed_at`) ordered by `created_at DESC`. Sensitive columns (`password_hash`, `api_key_hash`) are excluded. Used exclusively by `UserManagementService`.

- Route `GET /tenant/{tenant_id}/users` → `UserManagementController@index` with `[$tm, $auth]` middleware.

- Sidebar nav entry `Users` added as the last item in `Views/partials/app-nav.php`.
  Uses Bootstrap Icon `bi-person`. Active state triggered by `$pageTag == 'Users'`.

- `app-main.php` `<head>` now includes `app-pages-users.css`.

### Changed

- `bootstrap.php` — two new registrations:
  - `UserManagementService::class` registered as singleton (depends on `new User()`).
  - `UserManagementController::class` registered as bind (injects `UserManagementService` + `$config`).
  - Route `GET /tenant/{tenant_id}/users` registered.
  - Version comment updated to v1.4.0.

- `sql/schema.sql` — version comment updated to v1.4.0. No schema changes.

- `CODEBASE.md` — comprehensive documentation corrections:
  - §2 Directory Structure: fully updated to reflect actual filesystem (public/ tree, all controllers, Helpers/, Views/users/, Views/home/, Views/modals/, Views/partials/ with gtm files, js/ files, vendor/ directory).
  - §8.2 Container table: `UserManagementService` singleton and `UserManagementController` bind added.
  - §12 CSS file table: `app-pages-users.css` added.
  - §12 Design tokens: corrected to actual values (`--brand-primary: #2B3A67`, `--brand-primary-dark: #2CB7B1`, `--brand-primary-light: #F7C700`); semantic UI mapping tokens added (`--app-bg`, `--text-main`, `--text-heading`, `--border-default`); danger variants added.
  - §15.2 Framework-owned list: `UserManagementController` and `UserManagementService` added.
  - §15.3 Mandatory Documentation Rule: extended with a second table covering framework change obligations (CODEBASE.md + CHANGELOG.md), making framework documentation a first-class requirement alongside application documentation.
  - §16.1 `tenants` table: schema corrected — `company_email`, `timezone`, `date_format` columns added; incorrect `settings` column removed.
  - §16.1 `users` table: schema corrected — `api_key_hash` column added; incorrect `date_format` and `settings` columns removed; precise types and constraints added.
  - §16.1 `signup_tokens` table: added in full — was entirely absent from previous documentation.
  - §16.2 Framework Models: `User` model method list updated — `findApiKeyHash()`, `findAllWithTaskRemindersEnabled()`, `allByTenant()` added.
  - §16.4 Framework Default Routes: `/tenant/{tenant_id}/users` added.
  - §16.5 Framework Services: `UserManagementService` added.
  - Framework version updated to `1.4.0`.

### Build rules introduced / clarified
- Framework changes (controllers, services, routes, CSS, schema) require CODEBASE.md and CHANGELOG.md updates in the same deliverable — not as a follow-up step.
- Documentation completeness is verified against the actual filesystem, not inferred from memory. When CODEBASE.md diverges from the codebase, correct it immediately.
- The `signup_tokens.tenant_id` column is NULL for the full lifetime of an unverified token. Do not attempt per-tenant scoping of signup token queries — it is structurally impossible before signup completes.

---

## [1.3.2] - 2026-06-09

### Human-readable summary
FrankPHP 1.3.2 enforces a strict Model/Service separation of concerns (SoC) across
the entire framework. The headline change is that **models are now pure DB access
layers** — they never call `App\Core\Clock` and they contain no business logic.

Prior to this release, `User.php` and `Tenant.php` called `Clock::nowUtcString()` and
`Clock::utcOffsetString()` internally to generate timestamps for INSERT and UPDATE
statements. `SignupService` duplicated all signup token DB access using raw PDO rather
than delegating to `User` model methods, and those queries used SQL `NOW()` — a
framework rule violation. Several model methods also contained business logic
(hash verification, rate-limit decisions, name derivation) that belongs in Services.

This release corrects all of the above and introduces `UserService` as a new
framework-owned service to own business logic that concerns the user record.

### Added
- `Services/UserService.php` — new framework-owned service. Introduced to own
  business logic for the user record that does not belong in a model or controller.
  Public methods:
  - `recordLogin(int $userId, int $tenantId): bool` — computes UTC timestamp via
    Clock, passes it to `User::updateLastAccessed()`. Called by `AuthController`
    after a successful login.
  - `saveSettings(int $userId, int $tenantId, array $data): bool` — owns the
    writable column allowlist and empty-string-to-null coercion rules for user
    preferences. Computes UTC timestamp via Clock, passes clean column map and
    timestamp to `User::saveSettings()`.
  Registered as a singleton in `bootstrap.php`.

- `Services/TenantService.php` — new framework-owned service. Parallel to
  `UserService`. Owns business logic for the tenant record.
  Public methods:
  - `saveSettings(int $tenantId, array $data): bool` — owns the writable column
    allowlist and empty-string-to-null coercion rules for tenant settings.
    Computes UTC timestamp via Clock, passes clean column map and timestamp to
    `Tenant::saveSettings()`.
  Registered as a singleton in `bootstrap.php`.

- `User::insertUser(tenantId, email, name, passwordHash, role, createdAt)` — new
  model method replacing the private `createUser()` helper that previously lived
  inside `SignupService`. The `$name` and `$createdAt` parameters are computed by
  `SignupService` (business logic and Clock stay in the service).

- `User::findPendingSignupTokens(email, now)` — replaces `findValidSignupToken()`.
  Returns raw candidate rows; hash verification (`password_verify`) is done in
  `SignupService::findAndVerifyToken()`, not in the model.

- `User::countRecentSignupTokensByIp(ipAddress, threshold)` — replaces
  `isSignupIpRateLimited()`. Returns a count; the rate-limit decision (`>= max`)
  is made in `SignupService`, not in the model.

### Changed

**`Models/User.php`**
- All `Clock::nowUtcString()` and `Clock::utcOffsetString()` calls removed.
- All methods that previously generated timestamps internally now accept a
  pre-computed UTC string parameter from the calling Service:
  - `updateLastAccessed(userId, tenantId, accessedAt)` — `$accessedAt` passed in
  - `saveSettings(userId, tenantId, data, updatedAt)` — `$updatedAt` passed in
  - `updatePasswordHash(userId, passwordHash, updatedAt)` — `$updatedAt` passed in
  - `insertPasswordResetToken(userId, tenantId, tokenHash, expiresAt, createdAt)` — both timestamps passed in
  - `findValidPasswordResetTokens(now)` — `$now` passed in (was computed internally)
  - `markPasswordResetTokenAsUsed(tokenId, usedAt)` — `$usedAt` passed in
  - `invalidateAllUserPasswordResetTokens(userId, usedAt)` — `$usedAt` passed in
  - `countRecentPasswordResetTokens(userId, threshold)` — `$threshold` passed in (was computed internally)
  - `deleteExpiredPasswordResetTokens(cutoff)` — `$cutoff` passed in (was computed internally)
  - `insertSignupToken(email, codeHash, passwordHash, expiresAt, createdAt, ipAddress, userAgent)` — both timestamps passed in
  - `invalidatePendingSignupTokens(email, usedAt)` — `$usedAt` passed in
  - `markSignupTokenUsed(tokenId, usedAt)` — `$usedAt` passed in
  - `findMostRecentPendingSignupToken(email, now)` — `$now` passed in
  - `deleteExpiredSignupTokens(cutoff)` — `$cutoff` passed in
- `findValidSignupToken()` removed — replaced by `findPendingSignupTokens(email, now)`;
  hash verification moved to `SignupService`.
- `isSignupIpRateLimited()` removed — replaced by `countRecentSignupTokensByIp(ip, threshold)`;
  the rate-limit decision moved to `SignupService`.
- `createSignupUser()` removed — replaced by `insertUser(...)`; name derivation moved
  to `SignupService::deriveNameFromEmail()`.

**`Models/Tenant.php`**
- `saveSettings(tenantId, data)` signature changed to
  `saveSettings(tenantId, data, updatedAt)`. `$updatedAt` is now computed by the
  calling Service and passed in. `Tenant` no longer calls Clock.

**`Services/SignupService.php`**
- Constructor changed: accepts `?User $userModel` instead of `?PDO $pdo`.
  All DB access now goes through `User` model methods.
- All private raw-PDO helpers removed (`insertToken`, `invalidatePendingTokens`,
  `markTokenUsed`, `findValidToken`, `findMostRecentPendingToken`,
  `isIpRateLimited`, `createUser`). These were duplicating model functionality.
- SQL `NOW()` and `DATE_SUB(NOW(), ...)` removed from all queries. All temporal
  boundaries are now PHP strings produced by Clock in this service.
- `password_verify()` hash check extracted into private `findAndVerifyToken()` —
  correctly lives in the service, not the model.
- `deriveNameFromEmail()` extracted as a private method — name derivation is
  business logic and lives in the service, not the model.
- `cleanupExpiredTokens()` now delegates to `User::deleteExpiredSignupTokens(cutoff)`.
- Unused `sendCoachAdvisory()` private method (duplicate of EmailService method)
  removed.

**`Services/PasswordResetService.php`**
- `generateToken()` updated: now passes both `$expiresAt` and `$createdAt` to
  `User::insertPasswordResetToken()` (previously only `$expiresAt` was passed,
  `created_at` was generated by Clock inside the model).
- `findValidToken()` updated: computes `$now` via Clock here and passes it to
  `User::findValidPasswordResetTokens($now)`.
- `isRateLimited()` updated: computes `$threshold` via Clock here and passes it to
  `User::countRecentPasswordResetTokens($userId, $threshold)`.
- `resetPassword()` updated: computes `$now` once via Clock and passes it to
  both `markPasswordResetTokenAsUsed` and `invalidateAllUserPasswordResetTokens`.
- `cleanupExpiredTokens()` updated: computes `$cutoff` via Clock here and passes
  it to `User::deleteExpiredPasswordResetTokens($cutoff)`.

**`Controllers/AuthController.php`**
- Now injects `UserService` via constructor (alongside existing `PasswordResetService`).
- `login()` method: replaced direct `$userModel->updateLastAccessed()` call with
  `$this->userService->recordLogin()`. The controller no longer touches the User
  model directly for post-login tracking.

**`bootstrap.php`**
- `UserService` registered as a singleton.
- `SignupService` singleton updated: passes `new User()` instead of `Database::getPdo()`.
- `AuthController` binding updated: now injects `UserService` as second argument.

**`CODEBASE.md`**
- Section 1: Key characteristics updated — models described as DB-access-only with
  no Clock calls; Services described as owning all Clock calls.
- Section 2: Directory listing updated — User.php, Tenant.php, UserService.php descriptions revised.
- Section 7: Model SoC Contract subsection added, defining the hard rule that models
  never call Clock and never contain business logic decisions. Tenant saveSettings
  signature updated.
- Section 8: Services intro updated — explicitly states Services own all Clock calls.
- Section 8.2: Container table updated — UserService added; SignupService dependency
  updated; AuthController injection updated.
- Section 10.3 and 10.8: Clock usage rules tightened — explicitly state Clock is
  called from Services only, never from Models.
- Section 11: Login flow description updated to reference UserService::recordLogin().
- Section 13: Security notes updated — timestamp generation described as Service-layer
  responsibility passed down to models as strings.
- Section 15.2: UserService added to framework-owned file list.
- Section 16.2: Framework Models table updated with full revised method signatures.
- Section 16.3: Clock utility notes updated — "Called from Services only".
- Section 16.5: Framework Services table updated — UserService added; SignupService
  and PasswordResetService notes updated.
- Framework version updated to `1.3.2`. Last updated changed to `2026/06/09`.

### Fixed
- `User` model was calling `Clock::nowUtcString()` and `Clock::utcOffsetString()`
  in 17 locations — violating the Model SoC contract. All removed.
- `Tenant` model was calling `Clock::nowUtcString()` in `saveSettings()`. Removed.
- `SignupService` duplicated all signup token DB access in private raw-PDO methods,
  bypassing the User model entirely. All duplicates removed; service now delegates
  to User model methods.
- `SignupService` private helpers used SQL `NOW()` and `DATE_SUB(NOW(), ...)` for
  temporal comparisons — violating the framework no-SQL-NOW() rule. Replaced with
  Clock-computed UTC boundary strings.
- `SignupService::findValidToken()` performed `password_verify()` inside what was
  effectively a model-level query — business logic in the wrong layer. Moved to
  service-level `findAndVerifyToken()`.
- `SignupService::isIpRateLimited()` made the rate-limit decision (`>= maxAttempts`)
  inside what was a model-level operation. Decision moved to service; model now
  returns a count.
- `SignupService::createUser()` derived the display name from the email local-part —
  business logic in what was a model method. Moved to `deriveNameFromEmail()` in
  the service.
- `User::saveSettings()` contained an allowlist (`$allowed`), `array_intersect_key`
  filtering, and empty-string-to-null coercion — all business-logic decisions in
  the wrong layer. All three moved to `UserService::saveSettings()`. The model
  now receives a pre-validated column map and executes the query.
- `Tenant::saveSettings()` had the same three violations. All three moved to
  `TenantService::saveSettings()`. The model now receives a pre-validated column
  map and executes the query.
- `AuthController::login()` called `$userModel->updateLastAccessed()` directly — a
  controller bypassing the service layer for a business operation. Replaced with
  `$this->userService->recordLogin()`.

### Build rules introduced / clarified
- Models must never call `App\Core\Clock`. This is a hard framework rule.
- All Clock calls live in Services. Timestamp strings are passed down to model
  methods as explicit `string` parameters.
- Models must not contain business-logic decisions: allowlists, field filtering,
  null-coercion rules, rate-limit comparisons, hash verification, name derivation,
  or field priority resolution. These belong in Services.
- SQL `NOW()` and `DATE_SUB(NOW(), ...)` must not appear in any model or service
  query. All temporal boundaries are PHP strings produced by Clock.
- Controllers must not call model methods for operations that carry business logic.
  Route through a Service instead.

---

## [1.3.1] - 2026-06-08

### Human-readable summary
FrankPHP 1.3.1 contains a minor fix to Bootstrap. A routing line was ommited that mean URL requests to the public route (index.php) were not being resolved.

This release also enhances the `users` table to record when a user last logged in successfully, in preparation for the User Management View, and rationalises a handful of fields that had been added to the core schema in error.

### Added
- `User::updateLastAccessed()` — new model method to store the time and date of a user's last successful login.
- `schema.sql` — `users` table gains an `accessed_at` field.

### Changed
- Framework version updated from `1.3.0` to `1.3.1`.
- Bootstrap.php routing line added to Public to resolve calls to \
- `AuthController.php` updated to call `User::updateLastAccessed()`.

### Fixed
- `schema.sql` — removed extraneous fields that had been added to core system tables in error.

## [1.3.0] - 2026-06-06

### Human-readable summary
FrankPHP 1.3.0 introduces the framework's first formal date/time handling standard.

The headline change is `App\Core\Clock`, a small framework-owned utility that makes FrankPHP explicit about a rule that every application needs: persisted timestamps are stored in UTC, while user, tenant, and application timezones are used at the input, output, and query-boundary edges.

This release is primarily a framework hygiene and portability release. It reduces the risk of timezone drift between applications, servers, databases, and users.

### Added
- `Core/Clock.php` — stateless static framework utility for date/time handling.
- UTC timestamp generation through:
  - `Clock::nowUtc()`
  - `Clock::nowUtcString()`
  - `Clock::utcOffset()`
  - `Clock::utcOffsetString()`
- UTC normalisation helpers:
  - `Clock::toUtc()`
  - `Clock::toUtcString()`
  - `Clock::parseUtc()`
- Timezone validation and resolution helpers:
  - `Clock::isValidTimezone()`
  - `Clock::timezone()`
  - `Clock::resolveTimezone()`
- Local input conversion helpers:
  - `Clock::localInputToUtc()`
  - `Clock::localInputToUtcString()`
- UTC-to-local output helpers:
  - `Clock::utcToTimezone()`
  - `Clock::formatUtcForTimezone()`
  - `Clock::localDateFromUtc()`
- Local date query-boundary helpers:
  - `Clock::utcStartOfLocalDate()`
  - `Clock::utcEndOfLocalDate()`
  - `Clock::utcRangeForLocalDate()`
  - `Clock::utcRangeForLocalDates()`
- Local "now" helpers for display/input defaults only:
  - `Clock::todayForTimezone()`
  - `Clock::nowForTimezone()`
  - `Clock::nowForTimezoneString()`
- CODEBASE.md Section 10: Date and Time Handling.
- CODEBASE.md Section 16.3: Framework Core Utilities.
- Framework rule: "UTC at rest. Local at the edges."
- Formal timezone resolution order:
  1. `user.timezone`
  2. `tenant.timezone`
  3. `config['timezone']`
  4. `UTC`
- Migration guidance for existing MySQL `TIMESTAMP` columns.

### Changed
- Framework version updated from `1.2.1` to `1.3.0`.
- CODEBASE.md `Last updated` changed to `2026/06/06`.
- Directory structure in CODEBASE.md now includes `Core/Clock.php`.
- `Config/config.php` description now documents the application timezone fallback role.
- Database section now states that persisted application timestamps should be generated by application code using `App\Core\Clock`.
- Database section now warns against SQL `NOW()` / `CURRENT_TIMESTAMP` for framework-managed and application-managed timestamps.
- Security notes now include the UTC timestamp storage rule.
- AI build rules now classify `Core/Clock.php` as framework-owned.
- Dependency Injection documentation now clarifies that `Clock` does not require a container binding while it remains a stateless static utility.
- Deliberate omissions now clarify that FrankPHP does not depend on an external date/time library.
- Framework table documentation now marks timestamp columns as UTC where applicable.
- Framework model documentation now notes that `User` framework timestamp writes should use `App\Core\Clock`.
- Framework default route and service sections renumbered because Date and Time Handling is now a first-class CODEBASE section.

### Build rules introduced
- Use `App\Core\Clock` for persisted timestamp generation.
- Store exact instants as UTC `DATETIME`.
- Use `DATE` for date-only values with no time-of-day meaning.
- Do not use SQL `NOW()` / `CURRENT_TIMESTAMP` for application-managed timestamps.
- Do not calculate local date windows directly in SQL.
- Convert local user/tenant/app input into UTC before storage.
- Convert UTC values into the resolved local timezone before display.
- Resolve timezone explicitly using `Clock::resolveTimezone($user, $tenant, $config)`.
- Do not let `Clock` read from `$_SESSION`, request globals, middleware state, controller globals, or the database.
- Do not call `Clock` from views.
- Services must prepare display-ready date labels for views.
- Views must not perform timezone conversion, timestamp comparison, date fallback logic, or relative date labelling.
- Document intentional application-level deviations in `MYAPP.md`.

### Migration notes
- Existing applications should add `Core/Clock.php` before refactoring date/time code.
- Existing private helpers such as `utcNow()` may temporarily delegate to `Clock::nowUtcString()` during migration.
- Search existing code for:
  - `date(`
  - `time(`
  - `strtotime(`
  - `new DateTime(`
  - `new DateTimeImmutable(`
  - SQL `NOW()`
  - SQL `CURRENT_TIMESTAMP`
- Replace persisted timestamp generation with `Clock`.
- Replace relative SQL date filters with UTC boundary values calculated in PHP through `Clock`.
- Existing MySQL `TIMESTAMP` columns should be reviewed and classified before conversion.
- For application-managed timestamps, FrankPHP prefers UTC `DATETIME`.
- When converting MySQL `TIMESTAMP` to `DATETIME`, run the migration session in UTC:

```sql
SET time_zone = '+00:00';
```

- Do not blindly convert date-only values; use `DATE` for values such as birthdays and local calendar-only due dates.
- If historical values were stored in local wall-clock time by mistake, perform a deliberate data correction instead of assuming they are already UTC.

### Fixed
- No runtime bug fix is included in this documentation release by itself.
- This release prevents future timezone and server portability bugs by defining a single framework-wide date/time contract.


## [1.2.1] - 2026-05-14
### Added
- No Added

### Changed
- 'config.php' admin_email added to SMTP mail array from MAIL_SITE_ADMIN
- '.env' MAIL_SITE_ADMIN=admin@yourdomain.com 

### Fixed
- 'SignupService::initiateSignup' to call utilise EMailService and Admin Email correctly

## [1.2.0] - 2026-05-13
### Added
- `Core/Container.php` — minimal explicit DI container (`singleton()`, `bind()`, `make()`, `has()`)
- `SignupController` added to framework-owned controller list (was already present but undocumented)
- `SignupService` and `PasswordResetService` registered as container singletons in `bootstrap.php`
- `AuthController` and `SignupController` registered as container bindings in `bootstrap.php`
- `EmailService::sendSignupVerification()` — sends verification code during signup flow
- `EmailService::sendCoachAdvisory()` — sends tenant-owner advisory on signup events; reads `MAIL_ADVISORY_TO` from `.env`
- `.env.example` key: `MAIL_ADVISORY_TO`
- Section 8.2 (DI Container) added to CODEBASE.md
- Section 15.4 (Framework Services) added to CODEBASE.md
- Signup routes added to Section 15.3 route table in CODEBASE.md

### Changed
- `Core/Router.php` — constructor now accepts optional `Container`; `resolveHandler()` checks container before falling back to `new $controller()`
- `bootstrap.php` — container created and populated after config load; `Router` receives container
- `Controllers/AuthController.php` — `PasswordResetService` injected via constructor; removed 4× inline `new PasswordResetService()`
- `Controllers/SignupController.php` — `SignupService` injected via constructor; removed 3× inline `new SignupService()`
- `Services/PasswordResetService.php` — removed broken zero-argument `new EmailService()` fallback; missing `EmailService` now throws `LogicException`
- `Services/SignupService.php` — removed broken zero-argument `new EmailService()` fallback; removed hardcoded SMTP credentials from `sendVerificationEmail()` and `sendCoachAdvisory()`; both methods now delegate to injected `EmailService`
- Section 3 (Request Lifecycle) updated to include container creation step
- Section 5 (Controllers) updated with constructor injection pattern
- Section 8 (Services) expanded with full `ServiceResult` interface, `EmailService` reference table, and DI container documentation
- Section 12 (Security Notes) updated — SMTP credentials flow documented
- Section 13 (Deliberate Omissions) — DI container entry removed (now implemented)
- Section 14.2 updated — `SignupController` added to framework-owned list; application container bindings noted as application-owned
- Section 14.3 updated — container bindings and email send methods added to mandatory documentation table
- Section 14.5 updated — framework email methods excluded from MYAPP.md scope

### Fixed
- `EmailService` construction failure: `PasswordResetService` and `SignupService` previously fell back to `new EmailService()` with no arguments, which broke after `EmailService` constructor was made to require SMTP configuration. Container singletons eliminate the fallback entirely.
- Hardcoded SMTP credentials removed from `SignupService` — credentials now flow exclusively from `.env` via `config['mail']` → `EmailService::fromConfig()` → container singleton

## [1.1.1] - 2026-05-08
### Added
- MYAPP.md created as a template and added to distribution

### Changed
- CODEBASE.md made section 14 into AI instructions for creating MYAPP
- CODEBASE.md section 15 documenting framework tables around User / tenant management

### Fixed
- No Fixes

## [1.1.0] - 2026-05-06
### Added
- Framework Config Management for FrankPHP Core and App using .env
- Incorporated EMAIL credentials into single .env
- Incorporated SynchFusion License Key into main .env

### Changed
- No Changed

### Fixed
- No Fixes
