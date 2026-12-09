# FrankPHP v3.0.1 Upgrade Notes

## Who needs this

Any install upgrading from 3.0.0. There are no database changes, no route changes and nothing that breaks existing code.

## What changed

`users.accessed_at` now shows when a person last used the app, not only when they last signed in.

| When | Is `accessed_at` written? |
|---|---|
| Sign-in | Yes, always (unchanged) |
| A logged-in page or request (`AuthMiddleware`) | Yes, but at most once an hour |
| A platform user acting as a tenant owner (support access) | No, for either person |
| An API-key request (`ApiAuthMiddleware`) | No |

Because of the hourly limit, `accessed_at` can be up to an hour behind the person's real last use. Writing it does not change `updated_at`.

`UserService::recordLogin()` gains an optional third argument, `?string $lastAccessedAt = null`. When it is given and less than an hour old, nothing is written. Existing calls without it behave exactly as before.

## Steps

1. **Replace `framework/`** with the clean 3.0.1 copy. No database migration is needed.

2. **Existing data.** Current `accessed_at` values hold each person's last sign-in. Each one becomes "last use" the next time that person uses the app. Nothing needs to be run.

3. **Your app's wording (optional).** These files belong to your app, so replacing `framework/` doesn't change them. The starter app's User Screen (`app/Views/users/management-dashboard.php`, fed by `app/Services/UserManagementService.php`) labels `accessed_at` as "last login", and its "Inactive 30+ Days" count is built from it. Both keep working and now reflect last use. Change the wording in your views if you want it to match.
