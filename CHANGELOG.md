# Changelog

All notable changes to The Eternal Clock. The format follows [Keep a Changelog](https://keepachangelog.com), and versions follow [Semantic Versioning](https://semver.org).

## [Unreleased]

## [1.0.0] - 2026-12-01

### Added
- Link parameters `start`, `label` and `name` to customize the counter without editing code
- Sound toggle that remembers your choice
- Desk mode: fullscreen with the screen kept awake
- Hourly chime that strikes once per hour, with a deeper bell at noon and midnight
- Installable PWA with offline support
- Screen reader label for the clock, and support for reduced motion
- Open Graph tags and a social preview image

### Changed
- The dial is drawn once and cached, and the clock only redraws while the second hand moves
- The second hand ticks with a small bounce instead of sweeping
- The clock resizes to fit short screens and switches to a side-by-side layout in landscape
- Night is slightly lighter so the dial stays readable

### Fixed
- The chime no longer disappears when the tab is in the background
- The days counter now changes at midnight instead of an hour after the page loaded
- The counter was cut off on short landscape screens
- Hand shadows now point consistently away from the light
- The script font on the dial is loaded before drawing

## [0.1.0] - 2026-08-21

### Added
- First release: analog clock, days counter, ambient light, ticking and chime sounds
