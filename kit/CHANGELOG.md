# Changelog

## [0.11.0](https://github.com/Ferdinand99/Vigilant-Vole/compare/vole-kit-v0.10.0...vole-kit-v0.11.0) (2026-12-12)


### ⚠ BREAKING CHANGES

* **kit:** vole-kit now uses jiff 1. Every kit function that takes a jiff type takes the jiff 1 type: i18n::fmt_short_datetime(_in) and fmt_datetime(_in) take &jiff::ZonedDateTime (was &jiff::Zoned); fmt_date(_in), fmt_day_month(_in), fmt_day_month_long(_in) and fmt_weekday_day_month_in take jiff 1's civil::Date. Products on vole-kit must depend on jiff 1 (one jiff in the tree) and call to_zoned_datetime where they called to_zoned.

### Features

* **kit:** move vole-kit and Vigilant Vole to jiff 1 ([#124](https://github.com/Ferdinand99/Vigilant-Vole/issues/124)) ([bbded34](https://github.com/Ferdinand99/Vigilant-Vole/commit/bbded341d64ef90fc858389890a6bea956dc339a))
* the Hedgerow side menu and Ferret-style pages ([#126](https://github.com/Ferdinand99/Vigilant-Vole/issues/126)) ([3ad7695](https://github.com/Ferdinand99/Vigilant-Vole/commit/3ad7695fd43d4e8b6f83a22b0c9cdbf13943a1af))


### Bug Fixes

* **kit:** read naturally in eight locales' site name help ([#128](https://github.com/Ferdinand99/Vigilant-Vole/issues/128)) ([11c2b06](https://github.com/Ferdinand99/Vigilant-Vole/commit/11c2b06e4fa4926abf980b2bdb6a77d8e4de3973))

## [0.10.0](https://github.com/Ferdinand99/Vigilant-Vole/compare/vole-kit-v0.9.1...vole-kit-v0.10.0) (2026-11-25)


### Features

* **kit:** opt-in side-menu shell for the signed-in pages ([#120](https://github.com/Ferdinand99/Vigilant-Vole/issues/120)) ([b5027dd](https://github.com/Ferdinand99/Vigilant-Vole/commit/b5027dd079970de2ae0173492144c110dfdcda26))

## [0.9.1](https://github.com/Ferdinand99/Vigilant-Vole/compare/vole-kit-v0.9.0...vole-kit-v0.9.1) (2026-11-20)


### Bug Fixes

* **kit:** stop a stranger from holding back a user's sign-in code ([#114](https://github.com/Ferdinand99/Vigilant-Vole/issues/114)) ([22994c4](https://github.com/Ferdinand99/Vigilant-Vole/commit/22994c454c149faead9e86d1939c1c785f916fe8))

## [0.9.0](https://github.com/Ferdinand99/Vigilant-Vole/compare/vole-kit-v0.8.2...vole-kit-v0.9.0) (2026-11-19)


### Features

* live status boards for Discord and Fluxer ([#107](https://github.com/Ferdinand99/Vigilant-Vole/issues/107)) ([7fa7f26](https://github.com/Ferdinand99/Vigilant-Vole/commit/7fa7f26da64195aecb1b333b13d843a6f7dde941))

## [0.8.2](https://github.com/Ferdinand99/Vigilant-Vole/compare/vole-kit-v0.8.1...vole-kit-v0.8.2) (2026-11-13)


### Bug Fixes

* **kit:** bundle SQLite 3.54.1 by moving to rusqlite 0.41 ([#102](https://github.com/Ferdinand99/Vigilant-Vole/issues/102)) ([85653cf](https://github.com/Ferdinand99/Vigilant-Vole/commit/85653cfa30960601fe56028aabcd547d471be680))
* **kit:** keep the add-channel sheet footer when Notifications is opened from the settings tabs ([#104](https://github.com/Ferdinand99/Vigilant-Vole/issues/104)) ([6b7a13c](https://github.com/Ferdinand99/Vigilant-Vole/commit/6b7a13c67479b3599b9dfb780ab9f5b259da4f50))

## [0.8.1](https://github.com/Ferdinand99/Vigilant-Vole/compare/vole-kit-v0.8.0...vole-kit-v0.8.1) (2026-11-07)


### Bug Fixes

* **kit:** drop signed-in pages from the browser caches on sign-out ([#94](https://github.com/Ferdinand99/Vigilant-Vole/issues/94)) ([8796cad](https://github.com/Ferdinand99/Vigilant-Vole/commit/8796cad7866c09ec333cc5aab74b02d3ad61f6e8))

## [0.8.0](https://github.com/Ferdinand99/Vigilant-Vole/compare/vole-kit-v0.7.0...vole-kit-v0.8.0) (2026-10-29)


### Features

* **kit:** external credential mode for apps that sign in on the client ([#82](https://github.com/Ferdinand99/Vigilant-Vole/issues/82)) ([8c0eb8a](https://github.com/Ferdinand99/Vigilant-Vole/commit/8c0eb8ad10f1ef5a3b72053f71f40e315866fb51))
* **kit:** invitation links (opt-in) ([#83](https://github.com/Ferdinand99/Vigilant-Vole/issues/83)) ([9777c8f](https://github.com/Ferdinand99/Vigilant-Vole/commit/9777c8f2e81d75ba31953510e28edcd5d3bd5ffa))
* **kit:** one-time sign-in codes and instance email (opt-in) ([#85](https://github.com/Ferdinand99/Vigilant-Vole/issues/85)) ([70629dd](https://github.com/Ferdinand99/Vigilant-Vole/commit/70629dd528ce045db5aa9c5a327b6448ff14000e))
* **kit:** per-app feature switches; API tokens and API docs can be turned off ([#81](https://github.com/Ferdinand99/Vigilant-Vole/issues/81)) ([eaf32ce](https://github.com/Ferdinand99/Vigilant-Vole/commit/eaf32ce66ba67436097925995f1799c4156c986b))


### Bug Fixes

* **kit:** bind the re-auth grant to its purpose and session ([#84](https://github.com/Ferdinand99/Vigilant-Vole/issues/84)) ([e0166ab](https://github.com/Ferdinand99/Vigilant-Vole/commit/e0166abe279d6cc18d7e075a780174c130273906))
* **kit:** sign-in code lifecycle, token revocation and re-auth for mail settings ([#86](https://github.com/Ferdinand99/Vigilant-Vole/issues/86)) ([e584971](https://github.com/Ferdinand99/Vigilant-Vole/commit/e584971810dbbe8f12b87d0a5a9e25b71a1304b2))
* security review backlog ([#77](https://github.com/Ferdinand99/Vigilant-Vole/issues/77)) ([912495f](https://github.com/Ferdinand99/Vigilant-Vole/commit/912495fa1fc687d43f435123e1f32ccce6d9ebbe))

## [0.7.0](https://github.com/Ferdinand99/Vigilant-Vole/compare/vole-kit-v0.6.0...vole-kit-v0.7.0) (2026-10-28)


### Features

* push to the Hedgerow app through Postal Pigeon ([#70](https://github.com/Ferdinand99/Vigilant-Vole/issues/70)) ([64f8fca](https://github.com/Ferdinand99/Vigilant-Vole/commit/64f8fcad6596f56efd7da1f8c255150b53a0c0d3))

## [0.6.0](https://github.com/Ferdinand99/Vigilant-Vole/compare/vole-kit-v0.5.1...vole-kit-v0.6.0) (2026-10-27)


### Features

* **kit:** re-authentication for sensitive actions and sealed TOTP secrets ([#65](https://github.com/Ferdinand99/Vigilant-Vole/issues/65)) ([35f8262](https://github.com/Ferdinand99/Vigilant-Vole/commit/35f8262fb1aca6bb66c1437826fb8972ed100196))

## [0.5.1](https://github.com/Ferdinand99/Vigilant-Vole/compare/vole-kit-v0.5.0...vole-kit-v0.5.1) (2026-10-27)


### Bug Fixes

* **kit:** security hardening from the October review ([#62](https://github.com/Ferdinand99/Vigilant-Vole/issues/62)) ([5ef03d4](https://github.com/Ferdinand99/Vigilant-Vole/commit/5ef03d4e29ffdf2403b28b02ddeab335e16d8c6d))

## [0.5.0](https://github.com/Ferdinand99/Vigilant-Vole/compare/vole-kit-v0.4.1...vole-kit-v0.5.0) (2026-10-24)


### Features

* **kit:** seal notification channel secrets at rest ([#47](https://github.com/Ferdinand99/Vigilant-Vole/issues/47)) ([5978952](https://github.com/Ferdinand99/Vigilant-Vole/commit/59789523580ba9d9cf4d3ff60b7f0dbac9f3dfab))

## [0.4.1](https://github.com/Ferdinand99/Vigilant-Vole/compare/vole-kit-v0.4.0...vole-kit-v0.4.1) (2026-10-24)


### Bug Fixes

* **kit:** passkey button after in-app navigation, clearer passkey notes ([#44](https://github.com/Ferdinand99/Vigilant-Vole/issues/44)) ([21e73a3](https://github.com/Ferdinand99/Vigilant-Vole/commit/21e73a39d909f19f2ed8191c6c071024ffef7859))

## [0.4.0](https://github.com/Ferdinand99/Vigilant-Vole/compare/vole-kit-v0.3.0...vole-kit-v0.4.0) (2026-10-23)


### Features

* **kit:** sign in with passkeys (WebAuthn) ([#41](https://github.com/Ferdinand99/Vigilant-Vole/issues/41)) ([a553098](https://github.com/Ferdinand99/Vigilant-Vole/commit/a553098874a25fc232a0f4141f8c74b3fe2d9f60))

## [0.3.0](https://github.com/Ferdinand99/Vigilant-Vole/compare/vole-kit-v0.2.0...vole-kit-v0.3.0) (2026-10-23)


### Features

* **kit:** show the product and version in a footer on signed-in pages ([#38](https://github.com/Ferdinand99/Vigilant-Vole/issues/38)) ([0fa12c8](https://github.com/Ferdinand99/Vigilant-Vole/commit/0fa12c866be2d57b4fe55e1066e42be1b72df0a3))

## [0.2.0](https://github.com/Ferdinand99/Vigilant-Vole/compare/vole-kit-v0.1.1...vole-kit-v0.2.0) (2026-10-23)


### Features

* **kit:** building blocks for second products ([#33](https://github.com/Ferdinand99/Vigilant-Vole/issues/33)) ([9abe758](https://github.com/Ferdinand99/Vigilant-Vole/commit/9abe758779b295d312c7454c0e7d9ab4b27a1cd3))
* **kit:** product token scopes, real token roles, per-instance sign-in limits and a General settings page ([#30](https://github.com/Ferdinand99/Vigilant-Vole/issues/30)) ([7688b59](https://github.com/Ferdinand99/Vigilant-Vole/commit/7688b597dee70460de023f11398afcc2254f2465))

## [0.1.1](https://github.com/Ferdinand99/Vigilant-Vole/compare/vole-kit-v0.1.0...vole-kit-v0.1.1) (2026-10-22)


### Bug Fixes

* **kit:** close pooled SQLite connections one at a time on shutdown ([#25](https://github.com/Ferdinand99/Vigilant-Vole/issues/25)) ([5ac40f9](https://github.com/Ferdinand99/Vigilant-Vole/commit/5ac40f91cb6092f9a806f8ce106e4768774e6726))
* **kit:** let products supply their own texts and API reference details ([#26](https://github.com/Ferdinand99/Vigilant-Vole/issues/26)) ([3e92a17](https://github.com/Ferdinand99/Vigilant-Vole/commit/3e92a1779648d304877886f88a5286b536054aac))

## 0.1.0 (2026-10-22)


### Features

* **kit:** make vole-kit ready for a second product (phase 3b) ([#22](https://github.com/Ferdinand99/Vigilant-Vole/issues/22)) ([b3bd3a9](https://github.com/Ferdinand99/Vigilant-Vole/commit/b3bd3a9d81951c159bd06e8b60bd5d7bf4e756ff))

## Changelog
