# Changelog

All notable changes to `laravelui5/auth` are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Entries for `0.1.0`–`0.1.5` predate this file; they were reconstructed from the host
monorepo's git history (tags `auth/v0.1.0`–`auth/v0.1.5`) and summarize the source/i18n
changes per release rather than every commit. `0.2.5` and `0.2.6` were tagged without an entry and
reconstructed the same way on 2026-10-22.

## [0.6.0] - 2026-11-03

Auth moves to **Core 7** and leaves Core 6 behind. Core 7 gives the version to the module: no artifact declares one, and
the registry refuses one that does. Auth's only artifact is its app, so `VERSION` moves from `AuthApp` to `AuthModule` —
and it now follows the package: `0.6.0`. Validated against Core 7.0.0 in the Core-only host (suite green, `ui5:doctor`
clean; the app's entry `no-cache`, Core's library `immutable` under its version and revalidated under any other, a
namespace under the wrong prefix a 404, every response stamped with `X-LaravelUi5-Build`).

No frontend change. The address moves from `@1.0.0` to `@0.6.0`, so every browser fetches the app's files once more.

### Changed

- **Requires `laravelui5/core ^7.0`** (was `^6.0`), and with it `laravelui5/odata ^5.0`.
- **`VERSION` moves from `AuthApp` to `AuthModule`, and is `0.6.0`** (was `1.0.0` on the app). It follows the package
  from now on. A host that extends `AuthApp` and declared `VERSION` there removes it; a dev vhost that proxies the app
  under `@1.0.0` matches any version instead (`ProxyPassMatch ^/ui5/app/com/laravelui5/auth@[^/]+/…`).

## [0.5.0] - 2026-10-27

Auth moves to **Core 6** and leaves Core 5 behind. Core 6 moves `#[Parameter]` from an action's handler to the action;
Auth carries no `#[Parameter]` anywhere, so nothing in it moves. Requiring the one major keeps Auth in step with the
SDK 2.0 it ships beside.

No frontend change. The `@1.0.0` artifact-version coordinate is unchanged.

### Changed

- **Requires `laravelui5/core ^6.0`** (was `^5.0`).

## [0.4.0] - 2026-10-26

Auth moves to **Core 5** and leaves Core 4 behind. Nothing in Auth touches what Core 5 removes or changes — it has no
actions, no card providers and no help or Weave control — but requiring the one major keeps Auth in step with the
stack: the SDK 2.0 it ships beside requires Core 5 too. Validated against Core 5 in this host (suite green, browser
smoke green: sign in, sign out, password reset) and in `sdk-host`.

No frontend change. The `@1.0.0` artifact-version coordinate is unchanged.

### Changed

- **Requires `laravelui5/core ^5.0`** (was `^4.0`).

## [0.3.0] - 2026-10-22

Auth moves to **Core 4** and leaves Core 2 and 3 behind. Core 4 replaces the module's nine getters with one declared
list (`meta/specs/core/module-artifacts-v1.0.md` D10), so a module can no longer satisfy both majors without carrying
two declarations of the same content; Auth carries one.

No frontend change. The `@1.0.0` artifact-version coordinate is unchanged.

### Changed

- **Requires `laravelui5/core ^4.0`** (was `^2.0||^3.0`).
- **`AuthModule` declares `ARTIFACT_ROOT = AuthApp::class`** instead of `getApp()` and the empty `getCards()`,
  `getKpis()`, `getTiles()`, `getActions()`, `getResources()`, `getDashboards()`, `getReports()`, `getDialogs()`.

## [0.2.7] - 2026-10-22

The package stops leaning on the host in places it does not say so. `LogoutController` extended
`App\Http\Controllers\Controller`, a class of the host's skeleton, so logout died with *class not
found* in a host that had removed it. And it signed out through `Auth::guard('web')` while
`LoginRequest` signs in through `Auth::attempt()` on the **default** guard: in a host whose default
guard is not `web`, logout left the session signed in. Both are fixed.

The two named routes the package redirects to, `home` after logout and `dashboard` as the default
post-login landing, stay host-provided. That is the documented contract (`docs/core/auth.md`), not a
leak.

No frontend change. The `@1.0.0` artifact-version coordinate is unchanged.

### Fixed

- **`LogoutController` no longer extends a host class.** It stands alone and is `final`, like the
  other controllers; it used nothing of `Controller`.
- **Logout signs out through the default guard** (`Auth::logout()`), the same guard login signs in
  through and the route's `auth` middleware checks. Hosts on `web`, the Laravel default, see no change.
  Sealed by `tests/Feature/Auth/LogoutTest.php` (host), which runs a host with a second default guard.

### Changed

- **The flow classes are `final`:** `LoginRedirectController`, `ResetPasswordRedirectController`,
  `LoginRequest`, `ForgotPasswordRequest`, `ResetPasswordRequest`. None of them is an extension point;
  what a host customizes sits behind `IntentDispenserInterface` and `OrgSetupHandlerInterface`. A host
  that subclassed one of them breaks. `OrgSetupRequest` stays open, since it is part of
  `OrgSetupHandlerInterface`'s signature and a host may extend its rules.
- `IntentResult`'s three `STATUS_*` constants are typed (`string`).
- `OrgSetupHandlerInterface`'s docblock points at the spec's current home,
  `meta/specs/ui5/auth-intents.md`.

## [0.2.6] - 2026-10-08

Constraint-only release: Auth accepts Core 3. `composer.json` requires `laravelui5/core: ^2.0||^3.0`
(was `^2.0`), so a host can move to Core 3 without leaving Auth behind. No source change, no behaviour
change.

### Changed

- `composer.json` requires `laravelui5/core ^2.0||^3.0` (was `^2.0`).

## [0.2.5] - 2026-10-08

No change to the package. The release commit touched only the host (`auth-host/composer.json` to
`laravelui5/core: ^2.0 || ^3.0`, its lock file, and a ROADMAP entry); nothing under `ui5/Auth/` moved, so
the split behind this tag carries the same content as `0.2.4`. The package's own Core constraint followed
three minutes later in `0.2.6`.

## [0.2.4] - 2026-09-22

The sign-in screens finally show the consuming application's logo. `AuthManifest` has published
`routes.logo` since `0.1.x` and `LaravelUi5.init` has turned it into the `routes` model all along —
but **no view ever bound it**, so every screen rendered a bare card and the documented branding
seat was a promise no code kept. A new `BrandLogo` fragment sits above the card on all four screens
(login, forgot password, set password, org setup).

The fallback goes the other way: the package **no longer ships a logo of its own**. The bundled
`resources/assets/ci/logo-full.svg` was a byte-for-byte copy of the maintainer's brand, so the
fallback path would have put a foreign logo on a customer's sign-in screen — and it could not even
do that, since no `publishes()` rule ever put the file under `public/vendor/`, leaving the fallback
URL a 404. Both are gone. With no host logo, `routes.logo` is `null` and the Image hides itself.

**What a consuming application does:** put an SVG at `public/assets/ci/logo-full.svg`. Nothing else
— no config key, no publish step. Hosts without that file see the screens unchanged.

Frontend bundle `com.laravelui5.auth` 0.2.2. The `@1.0.0` artifact-version coordinate is unchanged.

### Fixed

- **The host logo is rendered.** New `view/BrandLogo.fragment.xml`, bound to `{routes>/logo}` and
  included above the card in `Login`, `ForgotPassword`, `SetPassword` and `OrgSetup`. It carries
  `visible="{= !!${routes>/logo} }"`, so a host without a logo gets the previous layout rather than
  a broken image, and `decorative="true"` — the screen's own heading already names the page.

### Removed

- **The package-shipped fallback logo.** `resources/assets/ci/logo-full.svg` is deleted and
  `AuthManifest` no longer points at `vendor/laravelui5/auth/logo-full.svg`. `routes.logo` is the
  host's asset URL or `null`. Sealed by `tests/Feature/Auth/AuthManifestTest.php` (host), which
  asserts both branches against the served manifest.

## [0.2.3] - 2026-08-27

Constraint-only release. `composer.json` declared `"php": ">=8.2"` — the last unbounded `>=`
constraint left in the stack, and two minors below the decided floor. It is now `^8.4`, matching
`laravelui5/core` and `laravelui5/odata`; since Auth requires Core, which requires odata's `^8.4`,
no Auth installation has ever resolved below 8.4 either. Part of the coordinated floor alignment
described in `meta/specs/workspace/php-compatibility.md`.

No source change, no behaviour change.

### Changed

- `composer.json` requires `php ^8.4` (was `>=8.2`).

## [0.2.2] - 2026-07-22

Completes the session-expiry **resume** path. When an expired session bounces the client to
`/login?redirect=<path>` (the `ui5-core-lib` `SessionGuard` re-auth path — a client-initiated
`window.location` bounce, so Laravel never set `url.intended` the way `redirect()->guest()`
would), `LoginRedirectController` now stashes that target as Laravel's `url.intended`. The existing
`DefaultIntentDispenser` (`url.intended` → terminal `RedirectIntent`) then resumes there after
login — the same seat a browser-nav bounce already used. **No change to the login submit, the
dispenser, the intent catalog, or the UI5 client.** Requires the paired `SessionGuard` that sends a
navigable `pathname + search + hash` target (`@laravelui5/core` 6.0.3, bundled into Core) — a bare
route hash would resume wrong; ship that bundle with or before this release.

### Fixed

- **`LoginRedirectController` honours a same-origin `?redirect=` target**, stashing it as
  `url.intended`. Open-redirect guarded: only a rooted path (`/…`) with no host and no
  protocol-relative (`//`, `/\`) or backslash form is accepted — a query-supplied
  `https://evil.example` or `//evil.example` is ignored, never followed. Sealed by
  `tests/Feature/Auth/LoginRedirectTest.php` (host).

## [0.2.1] - 2026-07-12

A packaging fix. `0.2.0` shipped **without its compiled frontend** — the runtime `manifest.json`
and most of the `resources/ui5/` bundle were dropped while slimming the package to its runtime
essentials, leaving a UI5 app with no descriptor. Any consumer that loads the Auth app (the
`laravel.ui5` manifest injection, the SDK's ability extraction) failed with *"Manifest not
found."* **No code, contract, route, or namespace change** — this release only restores the
shipped assets. Skip `0.2.0`; adopt `0.2.1`.

### Fixed

- **Restore the shipped frontend, as the runtime set.** `ui5/Auth/resources/ui5/` ships
  `manifest.json`, `Component-preload.js` (+ source map), and the `i18n/*.properties` bundles.
  The sources (controllers, views, `Component.js`, `*-dbg.*`, `*.map`) are intentionally **not**
  shipped — they are concatenated into the preload and never fetched in production (Core's
  `IndexController` boots the app with preload enabled); `index.html` is generated server-side.
  This is leaner than the `0.1.x` line, which over-shipped the sources.
- **Guardrail against recurrence.** Publishing is now deterministic: `npm run publish:host` (in
  the `ui5-auth` source repo) copies exactly the essential set and **aborts if `manifest.json`
  or the preload is missing**, replacing the error-prone "copy the build, then delete the
  sources" step that dropped the manifest.

## [0.2.0] - 2026-07-12

Requires `laravelui5/core` **2.0.0** — the class-string declaration major. Two breaking
changes ride this release: Auth adopts Core 2.0's class-string artifact contract, and the
app's namespace is renamed for brand consistency. The `/login`, `/logout`, and
`/password/reset/{token}` **routes are unchanged** — only the UI5 app-asset URLs move — and
the `@1.0.0` artifact-version coordinate is unchanged.

### Changed

- **Requires `laravelui5/core` `^2.0`** (was `^1.0`). `AuthApp::getLaravelUiManifest()` now
  returns a **class-string** (`return AuthManifest::class;`, return type `: string`) per Core
  2.0's declaration contract — the runtime owns resolution (`app(...)`). This is Auth's whole
  surface under the Core 2.0 break: the module registers only `AuthApp` (every other artifact
  list is empty), so nothing else was touched.
- **App namespace `io.pragmatiqu.auth` → `com.laravelui5.auth`.** Brings the app identity in
  line with the `laravelui5/*` package / `com.laravelui5.*` namespace convention (Core is
  `com.laravelui5.core`); the vendor-flavoured `io.pragmatiqu.*` was the outlier. The compiled
  frontend (`manifest.json` `sap.app.id`, every module path, the i18n bundle name) and the PHP
  side (`AuthApp::NAMESPACE`, both redirect controllers) move together. The app's UI5 assets
  now serve at `/ui5/app/com/laravelui5/auth@1.0.0/…`; the old `/ui5/app/io/pragmatiqu/auth@…`
  URLs 404.
- **`AuthApp::DESCRIPTION`** is now a real sentence ("Email and password sign-in for
  LaravelUi5 apps, with self-service password reset.") instead of the placeholder namespace
  string. `TITLE` remains `Login`.

### Migration

- Bump `laravelui5/auth` to `^0.2` **and** `laravelui5/core` to `^2.0` — the two are coupled.
  `^0.1` will not resolve `0.2.0` (by design: the break is opt-in, so a `composer update`
  won't pull it silently).
- If the consuming app uses the SDK's DB-backed registry, run `php artisan ui5:sync` so the
  `sdk_artifacts` row picks up the new namespace. Auth declares no `#[Access]` abilities, so
  no ability grants are affected.
- No route, controller, or request changes — `/login`, `/logout`, `/password/reset/{token}`
  are stable.

## [0.1.9] - 2026-06-03

Requires `laravelui5/core` **1.0.0** — Auth adopts the Core 1.0 line the day the artifact
surface froze (the `0.9.x` "SemVer credit spent" convention ended at 1.0.0). **No change to
Auth's own contract** — the manifest, routes, and the app's `@1.0.0` artifact-version
coordinate are all unchanged.

### Changed

- **Requires `laravelui5/core` `^1.0`** (was `^0.9.28`).
- **The redirect controllers adopt Core's `resolveIndexUrl()` helper.** `LoginRedirectController`
  and `ResetPasswordRedirectController` replace the hand-built
  `$registry->resolve(…) . '/index.html#/…'` string with
  `$registry->resolveIndexUrl('io.pragmatiqu.auth', $segment)` (Core 1.0), centralizing the
  index-URL + hash-fragment shape. Same destinations, no behavioural change.

## [0.1.8] - 2026-05-27

Requires `laravelui5/core` **0.9.28+** — the release that single-sources the module
namespace (`Ui5ModuleInterface::getName()` → `getNamespace()`), moves the assets
trait to `Ui5\Concerns`, and relocates the UI5 control enums. This release adapts
Auth to those breaking changes. **No change to Auth's own contract** — the
`infra.auth.logout` node (0.1.7), the manifest, the routes, and the app's `@1.0.0`
artifact-version coordinate are all unchanged.

### Changed

- **`AuthApp` adopts Core's const-backed identity.** The four identity getters are
  replaced by `NAMESPACE` / `VERSION` / `TITLE` / `DESCRIPTION` class constants;
  the getters are inherited from Core's `HasArtifactIdentity` (Core 0.9.26). The
  redundant `HasAssetsTrait` use and the `getType()` override are dropped — the
  base `AbstractUi5App` now supplies `HasAssets` (the trait moved to
  `LaravelUi5\Core\Ui5\Concerns\HasAssets` in 0.9.28) and the `Application` type.
  The app title is now `Login` (was the namespace string); the `@1.0.0` version is
  unchanged.
- **`AuthModule` no longer declares its namespace.** `getName()` is removed; the
  module's namespace now derives from its root artifact (`AuthApp::NAMESPACE`)
  via Core's single-source model (0.9.28), so the module and app namespaces can
  never drift.

## [0.1.7] - 2026-05-26

Requires `laravelui5/core` **0.9.21+** — the release that adds
`Ui5InfrastructureContributorInterface` and the `laravel.ui5/infra` manifest node.

### Added

- **The logout route is published as a cross-cutting infrastructure fact.** `AuthModule` now
  implements Core's `Ui5InfrastructureContributorInterface` (infrastructure key `auth`) and
  contributes `laravel.ui5.infra.auth.logout`. Unlike a per-app `routes` entry — which appears
  only in the auth app's own manifest — this node is injected into **every** module's manifest,
  so a consuming shell (e.g. a portal ShellBar) reads the platform logout URL the same way from
  any app, without each module re-declaring it. The contribution is static and user-invariant,
  per Core's `infra` contract.

### Changed (breaking — manifest contract)

- **Logout URL moved from `laravel.ui5.routes.logout` to `laravel.ui5.infra.auth.logout`.**
  `AuthManifest` no longer publishes `logout` under its `routes` fragment. Consumers reading
  `routes.logout` (e.g. a ShellBar logout control) must switch to `infra.auth.logout`. The
  remaining `routes` entries (`logo`/`terms`/`privacy`/`cookies`) are unchanged — those are
  genuinely app-specific and stay on the per-app `routes` fragment.

## [0.1.6] - 2026-05-26

### Fixed

- **Login redirect no longer inherits the client app's hash route.** `LoginRedirectController`
  now sends guests to `…/io.pragmatiqu.auth/index.html#/` with an **explicit** `#/` fragment.

  The bug: a top-level navigation from a hash route in another UI5 app (e.g.
  `…/portal@1.0.0/index.html#/tokens`) landed on the auth app at
  `…/auth@1.0.0/index.html#/tokens` — a route the auth router has no pattern for, so nothing
  rendered. This was **browser fragment inheritance**, not our code copying the hash: the
  fragment is never sent to the server, and per RFC 7231 §7.1.2 + the WHATWG URL/fetch
  standard, when a `302 Location` carries no fragment of its own the browser re-attaches the
  fragment from the page being left. Giving the redirect target its own `#/` fragment
  overrides the inheritance, so the auth app always opens on its default route.

### Note

- **Belt-and-suspenders (not yet implemented):** the auth UI5 router could also self-heal any
  stray/unmatched hash by attaching a `bypassed` handler (or a not-found target) that
  `navTo`s the home route. The redirect-side fix above is the root cause and is sufficient on
  its own; the router catch would make the app robust to *any* inherited hash from a future
  consumer. Revisit if another entry path reintroduces the symptom.

## [0.1.5] - 2026-05-13

### Added

- `billing_email` on the Org Setup flow — new field on `OrgSetupRequest` validation, the
  `OrgSetup` view + controller, and the i18n triplet (default/en/de).

## [0.1.4] - 2026-05-09

### Added

- **Org Setup post-login flow.** New `OrgSetup` UI5 view + controller and an `IntentCatalog`
  model, with the i18n triplet for the flow. First consumer of the intent system shipped in
  0.1.3.

### Changed

- Dropdowns now use string keys instead of indices (`Login` + `OrgSetup` controllers).

## [0.1.3] - 2026-05-09

### Changed

- **Auth intent system replaces the `Ui5Action` dispatch.** Removed the action/handler pairs
  (`LoginAction`/`LogoutAction`/`ForgotPasswordAction`/`ResetPasswordAction` and their
  `Handler/*`) in favor of plain controllers plus an intent layer: `Intent`, `IntentKind`,
  `RedirectIntent`, `OrgSetupIntent`, `IntentResult`, `IntentDispenserInterface` +
  `DefaultIntentDispenser`, `OrgSetupIntentController`, and `OrgSetupRequest`.
- Dropped `LoginSuccessProviderInterface` / `LoginSuccessProvider` (superseded by the intent
  dispenser).

### Added

- `LoginRedirectController` and `ResetPasswordRedirectController` — the server-side entry
  points that bounce guests to the auth app. (`LoginRedirectController` is the file fixed in
  0.1.6.)

## [0.1.2] - 2026-05-05

### Added

- **Password-reset frontend** completing the M-Auth-1 "forgot → email → set password" flow on
  the UI5 side: `ForgotPassword` and `SetPassword` views + controllers (TypeScript), and a
  `LegalFooter` fragment.

### Changed

- Reworked the `Login` view layout.

## [0.1.1] - 2026-04-29

### Added

- **Password-reset MVP (backend, M-Auth-1).** `ResetPasswordAction` + `ResetPasswordHandler`,
  `ForgotPasswordRequest` + `ResetPasswordRequest`, and `ResetPasswordController` with GET-time
  token pre-validation against `Password::broker()`. Forgot/reset routes wired; i18n triplet
  added. Enumeration-safe forgot responses, throttled.

## [0.1.0] - 2026-04-28

### Added

- **Initial release — login + logout foundation (M-Auth-0).** Email+password sign-in over
  Laravel's `Auth::attempt` (rate-limited, session regenerated on success) and logout that
  drops the session, fronted by a UI5 Login mini-app driven through the Core action dispatcher.
- First split-and-tag publish as `laravelui5/auth` (MIT, `laravelui5/core: ^0.9`,
  auto-discovered via `extra.laravel.providers`).
