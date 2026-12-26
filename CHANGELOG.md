# Changelog

## [0.4.1](https://github.com/y3owk1n/uts/compare/v0.4.0...v0.4.1) (2026-12-26)


### Documentation

* **readme:** add a uts icon ([#94](https://github.com/y3owk1n/uts/issues/94)) ([04aee9c](https://github.com/y3owk1n/uts/commit/04aee9c624eabf98a3583b79fe701c4c4df7edcd))

## [0.4.0](https://github.com/y3owk1n/uts/compare/v0.3.0...v0.4.0) (2026-09-22)


### Features

* **convert:** add animated GIF conversion for videos and images ([#53](https://github.com/y3owk1n/uts/issues/53)) ([642ffbd](https://github.com/y3owk1n/uts/commit/642ffbdcf9ef3f0dec16f769b491c1ddee685aad))

## [0.3.0](https://github.com/y3owk1n/uts/compare/v0.2.3...v0.3.0) (2026-09-06)


### Features

* **cli:** add -j parallel jobs, --skip-existing and --backup ([#48](https://github.com/y3owk1n/uts/issues/48)) ([6ce7dd2](https://github.com/y3owk1n/uts/commit/6ce7dd2ab6dc4ca00b39c963b84e5200e273e496))
* **cli:** expand globs and directories, scope flags per command ([#42](https://github.com/y3owk1n/uts/issues/42)) ([860b36a](https://github.com/y3owk1n/uts/commit/860b36a92b279b994d37a6321e3d3a65fd571ade))
* **compress:** add --max to cap the longest edge of images and video ([#47](https://github.com/y3owk1n/uts/issues/47)) ([77afb26](https://github.com/y3owk1n/uts/commit/77afb260ea9d589eb02633e7a97e7d8cd4bf0372))
* **convert:** lossless video remux and consistent output paths ([#40](https://github.com/y3owk1n/uts/issues/40)) ([edd1535](https://github.com/y3owk1n/uts/commit/edd153537d7e7fdffe8921883dc3300a0f8aa419))
* **ffmpeg:** show percentage and time remaining during encodes ([#46](https://github.com/y3owk1n/uts/issues/46)) ([912606b](https://github.com/y3owk1n/uts/commit/912606b3a369ce67ba414856f28c057f99558b55))
* **info:** add --json output and PDF page count ([#45](https://github.com/y3owk1n/uts/issues/45)) ([efdf516](https://github.com/y3owk1n/uts/commit/efdf516c5c3452cb2eed7cb679bbbe413eaab9ec))
* **info:** show media details via ffprobe, extend doctor ([#43](https://github.com/y3owk1n/uts/issues/43)) ([098f798](https://github.com/y3owk1n/uts/commit/098f7980b95256ba29b32ded07f66d6be1d16c36))


### Bug Fixes

* **archive:** stream compressed tarballs and report failures ([#41](https://github.com/y3owk1n/uts/issues/41)) ([58c1123](https://github.com/y3owk1n/uts/commit/58c1123c54b6bbbb0f99a939630fc75886434e80))
* **cli:** validate quality ranges, add --quiet, keep piped output clean ([#44](https://github.com/y3owk1n/uts/issues/44)) ([d5f437a](https://github.com/y3owk1n/uts/commit/d5f437a6dc129fc3b59444de246d16fe3bad92ca))
* **compress:** rebuild compress on the shared runner ([#38](https://github.com/y3owk1n/uts/issues/38)) ([1dae302](https://github.com/y3owk1n/uts/commit/1dae3022f0435fd1b5fd7a81ff31910b91cb4a5e))
* **image:** treat PNGs pngquant cannot improve as not smaller, not failed ([#49](https://github.com/y3owk1n/uts/issues/49)) ([c5ee798](https://github.com/y3owk1n/uts/commit/c5ee79844c4bd8877b85644d621e4806b2c3ca74))

## [0.2.3](https://github.com/y3owk1n/uts/compare/v0.2.2...v0.2.3) (2026-09-04)


### Bug Fixes

* typo on vendorHash update ([e12deb4](https://github.com/y3owk1n/uts/commit/e12deb4dfc6f0746d55c5fd13ace8a57d26e1bf2))

## [0.2.2](https://github.com/y3owk1n/uts/compare/v0.2.1...v0.2.2) (2026-07-14)


### Bug Fixes

* **audio:** simple video to audio support ([#23](https://github.com/y3owk1n/uts/issues/23)) ([5ad1f6e](https://github.com/y3owk1n/uts/commit/5ad1f6ed76f841d3465fe87ca4ae71dda7178d59))
* **video:** use correct format codecs for video compression ([#21](https://github.com/y3owk1n/uts/issues/21)) ([b85fbd3](https://github.com/y3owk1n/uts/commit/b85fbd3d01c8db160e99951087ee53969477a7cc))

## [0.2.1](https://github.com/y3owk1n/uts/compare/v0.2.0...v0.2.1) (2026-07-06)


### Bug Fixes

* ensure env colors are applied properly ([#19](https://github.com/y3owk1n/uts/issues/19)) ([00eea2a](https://github.com/y3owk1n/uts/commit/00eea2afbd31117fa060e16a64068d61aa6eb51c))

## [0.2.0](https://github.com/y3owk1n/uts/compare/v0.1.3...v0.2.0) (2026-07-06)


### Features

* **cli:** add `doctor` commmand ([#16](https://github.com/y3owk1n/uts/issues/16)) ([2284906](https://github.com/y3owk1n/uts/commit/228490685af1fa2f9d84fc7a10f57706ea4e380d))
* **cli:** add `env` command ([#17](https://github.com/y3owk1n/uts/issues/17)) ([afb9947](https://github.com/y3owk1n/uts/commit/afb99479dc6f6f86e15753da0e9a825f2f542bfa))


### Bug Fixes

* **ui:** remove the additional `v` in banner version ([#18](https://github.com/y3owk1n/uts/issues/18)) ([f95546a](https://github.com/y3owk1n/uts/commit/f95546a60c53b36ea76ef05791a4c47e8b96ebdb))


### Documentation

* add colors customisation documentation ([#13](https://github.com/y3owk1n/uts/issues/13)) ([9745052](https://github.com/y3owk1n/uts/commit/9745052265df100096e8630f88bae9e1f32d0b0e))

## [0.1.3](https://github.com/y3owk1n/uts/compare/v0.1.2...v0.1.3) (2026-07-06)


### Bug Fixes

* **archive:** remove auto and default to zip ([#10](https://github.com/y3owk1n/uts/issues/10)) ([27b39e2](https://github.com/y3owk1n/uts/commit/27b39e21557f2a7485d6bdf60c9bb459f0a4a653))

## [0.1.2](https://github.com/y3owk1n/uts/compare/v0.1.1...v0.1.2) (2026-07-06)


### Bug Fixes

* bug fixes and code quality improvements ([#9](https://github.com/y3owk1n/uts/issues/9)) ([c90e480](https://github.com/y3owk1n/uts/commit/c90e480bf2fe082629561bde768292db2c7f1bde))
* implement -i flag for compress and convert commands ([#7](https://github.com/y3owk1n/uts/issues/7)) ([e69b5a9](https://github.com/y3owk1n/uts/commit/e69b5a95310ece5c43ec86bf5a1a2b73e4f92cf0))

## [0.1.1](https://github.com/y3owk1n/uts/compare/v0.1.0...v0.1.1) (2026-07-06)


### Bug Fixes

* **ci:** `release-ci-*` is missing ([ebee762](https://github.com/y3owk1n/uts/commit/ebee762c5d9d233e11e7034fc2a78da7a5804925))

## [0.1.0](https://github.com/y3owk1n/uts/compare/v0.0.1...v0.1.0) (2026-07-06)


### Features

* add archive commands with extract/list support ([43ea43c](https://github.com/y3owk1n/uts/commit/43ea43ce17412619a76905cf858c68db8cf80938))
* add banner, panel UI components and facade ([b49b9f9](https://github.com/y3owk1n/uts/commit/b49b9f9834b14c47f72c359957f3ccaa36fcb8ec))
* add category-based subcommands with exhaustive help text ([af1acb6](https://github.com/y3owk1n/uts/commit/af1acb6f280ec2bc87982ffed6ca62a5407434b9))
* add info command with panel-styled file info and suggestions ([dd91c68](https://github.com/y3owk1n/uts/commit/dd91c68eef99e2e3c6ae9ebff63c66c5ab6480ed))
* add man page generation ([b797764](https://github.com/y3owk1n/uts/commit/b7977649b83133b071803f275f5ca79d2b0227c6))


### Bug Fixes

* add step message before spinner in PDF image-to-PDF conversion ([a969dc6](https://github.com/y3owk1n/uts/commit/a969dc6fa0e7253a47d5899a9966681411bcd0ee))
* return errors instead of swallowing them in RunE handlers and main.go ([f4ee2a1](https://github.com/y3owk1n/uts/commit/f4ee2a113efd509ee11cc600a38c04495ce03094))
* standardize tool-not-found messages with consistent format and install hints ([7938eb9](https://github.com/y3owk1n/uts/commit/7938eb9b758635297248108395f9678d68d67a07))


### Documentation

* add CLI reference with exhaustive examples ([1222c99](https://github.com/y3owk1n/uts/commit/1222c99922e778907c020ce285f599683c34d9ff))
* add README with install, usage, and development guide ([1c6090e](https://github.com/y3owk1n/uts/commit/1c6090ec58c2679fc70239945a018cb0ab2f8ec7))
* reposition README as QOL improvement CLI with unified API ([64f4e7a](https://github.com/y3owk1n/uts/commit/64f4e7a6d3ec0675d4ade4af96e5dcbc987a9e6e))
* rewrite with more clarity ([#5](https://github.com/y3owk1n/uts/issues/5)) ([f17645a](https://github.com/y3owk1n/uts/commit/f17645a1b57feb8d59477d0bcef470e0c23cba35))
