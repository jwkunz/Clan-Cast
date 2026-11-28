# Changelog

## 1.0.3 - 2026-11-28

- Releases now ship a signed release APK instead of a debug build. Uninstall an older debug build before installing.

## 1.0.2 - 2026-11-24

- Modernized the build (Gradle 9.5, AGP 9.3, Kotlin 2.2) with a single `VERSION` file.
- Added GitHub Actions CI that runs the unit tests and publishes a debug APK release on each version tag.

## 1.0.1 - 2026-04-29

- Added a branded launch splash screen using the Clan Cast logo.
- Added a responsible-use notice before entering the app.
- Refined the home screen copy to match the release experience.

## 1.0.0 - 2026-04-29

- Initial Clan Cast release.
- Create and manage distribution lists from device contacts.
- Author reusable templates with supported personalization tokens.
- Compose, validate, and preview broadcasts before launch.
- Save broadcast snapshots and review detailed recipient history.
- Send broadcasts through a foreground SMS service with pause, resume, and cancel controls.
- Recover interrupted sends safely and provide clearer progress, completion, and deletion confirmations.
