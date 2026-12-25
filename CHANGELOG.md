# Changelog

## [0.3.2](https://github.com/digorgonzola/disk-cleaner/compare/v0.3.1...v0.3.2) (2026-12-25)


### Bug Fixes

* **core:** keep command output that arrives as the process exits ([#23](https://github.com/digorgonzola/disk-cleaner/issues/23)) ([8bcceac](https://github.com/digorgonzola/disk-cleaner/commit/8bcceac4aaa62f4adff0c5468d65d8cf1df95261))

## [0.3.1](https://github.com/digorgonzola/disk-cleaner/compare/v0.3.0...v0.3.1) (2026-11-17)


### Bug Fixes

* **rules:** pnpm store size is unknown, and prune the pnpm 10 store ([#19](https://github.com/digorgonzola/disk-cleaner/issues/19)) ([395df53](https://github.com/digorgonzola/disk-cleaner/commit/395df535829e497af0537aa94123a6f826098749))

## [0.3.0](https://github.com/digorgonzola/disk-cleaner/compare/v0.2.1...v0.3.0) (2026-11-16)


### Features

* **rules:** shrink the Podman VM journal and show the removed size ([#17](https://github.com/digorgonzola/disk-cleaner/issues/17)) ([70d59c0](https://github.com/digorgonzola/disk-cleaner/commit/70d59c078897c9aa3147a0eb7d2382a27fb34a51))

## [0.2.1](https://github.com/digorgonzola/disk-cleaner/compare/v0.2.0...v0.2.1) (2026-11-16)


### Bug Fixes

* **rules:** empty the Trash directly instead of through Finder ([#14](https://github.com/digorgonzola/disk-cleaner/issues/14)) ([ea63118](https://github.com/digorgonzola/disk-cleaner/commit/ea63118635e584b266f6b025a92e54e7248ee76b))
* **rules:** show what a VM prune can free, not the disk image size ([#15](https://github.com/digorgonzola/disk-cleaner/issues/15)) ([ec58fd0](https://github.com/digorgonzola/disk-cleaner/commit/ec58fd0da4d4904cde13261f72b0aacc83c28108))

## [0.2.0](https://github.com/digorgonzola/disk-cleaner/compare/v0.1.1...v0.2.0) (2026-11-16)


### Features

* **updates:** notify when a newer release is available ([#11](https://github.com/digorgonzola/disk-cleaner/issues/11)) ([1b7907b](https://github.com/digorgonzola/disk-cleaner/commit/1b7907b5c633147f0b06af880f5983da8a32af51))

## [0.1.1](https://github.com/digorgonzola/disk-cleaner/compare/v0.1.0...v0.1.1) (2026-11-16)


### Performance Improvements

* **cleaner:** clean items in parallel through a purge area ([#8](https://github.com/digorgonzola/disk-cleaner/issues/8)) ([5a1e97e](https://github.com/digorgonzola/disk-cleaner/commit/5a1e97e388d4a3634316da5042e8f0d909f5f974))

## 0.1.0 (2026-11-16)


### Features

* add Disk Cleaner app for developer caches ([6ba6bb6](https://github.com/digorgonzola/disk-cleaner/commit/6ba6bb64cc2144cca80962afc1be1c96c4e705f6))
* **app:** add an app icon and build a universal release zip ([8b822d1](https://github.com/digorgonzola/disk-cleaner/commit/8b822d16450a96d0f996d7fe2d7fa646221b0652))
* **ui:** refresh layout from screenshot review ([7e7f561](https://github.com/digorgonzola/disk-cleaner/commit/7e7f561ee62c6c05f3005cac193ff31347a78991))
* **ui:** show free space in the menu bar ([b3abc17](https://github.com/digorgonzola/disk-cleaner/commit/b3abc17cec5fa15077385cc466609c35b53f0df0))
* **worktrees:** remove Claude Code worktrees that contain submodules ([95e9399](https://github.com/digorgonzola/disk-cleaner/commit/95e9399dcec43d3e1714f23732ed3fcbc5c68654))
