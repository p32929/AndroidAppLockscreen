# Changelog

What changed in each version of AndroidAppLockscreen (EasyLock), newest first. Versions come from the git tags; 1.0, 1.1 and 1.2 also have GitHub releases.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Changed

- Docs: README rewritten in plain English, with a new share and support footer and a "You might also like" row of other apps. The hire and sponsor text was removed.

## [2.0.0] - 2026-11-16

### Added

- A new Material 3 lock screen that follows light and dark mode, with animated dots and haptics.
- Optional fingerprint (biometric) unlock.
- Docs: light and dark screenshots, a Sponsor button (Buy Me a Coffee) and a support section in the README.

### Changed

- Rebuilt in Kotlin on Gradle 8.12.1 and AGP 8.9.2; builds on JitPack with JDK 17. The 1.x Java API still compiles.
- Passcodes are saved as a salted hash. Passcodes from 1.x still unlock and are re-saved hashed.
- Moved to AndroidX and Gradle 7.5 (2023), with German, Spanish, French, Italian, Polish, Portuguese and Russian translations.

### Fixed

- Status bar icons and padding in the sample app.
- Docs: dead payment and contact links in the README.

## [1.2] - 2019-08-07

### Fixed

- Forgot password bug.

## [1.1] - 2019-07-07

### Added

- An option to change the lock screen's background color (`setBackgroundColor`).

### Removed

- Extra dependencies the library did not need.

## [1.0] - 2018-07-18

### Added

- Initial release: a passcode lock screen for Android apps.
- Docs: a README with images.
