<h1 align="center">U He Runciter - Plain-Text Reader and Index on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2b8a3e?style=flat&labelColor=161b22" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-166534?style=flat&labelColor=161b22" alt="Release 2026"></p>

<p align="center"><i>U He Runciter - plain-text reader, searchable index, half-life theme, Windows desktop app</i></p>

<p align="center"><img src="./assets/cover.png" alt="U He Runciter on Windows, reference page banner" width="100%"></p>

<h2 align="center">🔧 Deploy on Windows 10/11</h2>

<p align="center">
  <a href="https://dorothy-smith75.github.io/u-he-runciter/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a rebuildable index store so editing a text file no longer requires reopening the reader to refresh search results.
* Fixed a crash when opening files larger than 40 MB from the File > Open Recent menu.
* Improved incremental indexing speed by roughly 30 percent on libraries with more than 500 documents.
* Removed the legacy `index.db` sidecar format in favor of the single `runciter.idx` file stored beside the library root.
* Updated the bundled text decoding library to handle UTF-16 and Shift-JIS files without manual encoding selection.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-02-09 | Rebuildable index store, faster incremental indexing, UTF-16 decoding |
| 2026.1 | 2026-01-14 | Open Recent menu, encoding picker, index size display |
| 2025.4.1 | 2025-11-27 | Crash fix on empty libraries, scroll position restore |
| 2025.4 | 2025-11-05 | New index file layout, saved searches, per-library bookmarks |
| 2025.3 | 2025-09-18 | Plain-text import, search term highlighting, dark reading pane |

## Core features

* Reads plain-text files in .txt, .md, and .text extensions with adjustable font and line spacing.
* Builds a searchable index over a folder library, with substring and whole-word search modes.
* Keeps saved searches and per-library bookmarks between sessions.
* Highlights every match in the reading pane as you move through search results.
* Restores the last open document and scroll position on launch.
* Detects file encodings on open, with a manual override from the status bar.
* Exports the current index as a plain-text term list for verification or backup.
* Ships with the half-life reading theme as the default, with a light theme available from Preferences.
​
## Migration from previous versions

Version 2026.2 replaces the `index.db` sidecar files used since 2025.3 with a single `runciter.idx` file in each library root. Existing libraries open without conversion, but the old sidecar files are ignored and left on disk until you delete them. Preferences moved from `%APPDATA%\UHeRunciter\settings.ini` to `%APPDATA%\UHeRunciter\settings.json`, and the first launch of 2026.2 reads the old INI file once and writes the JSON equivalent.

Before upgrading, close any open U He Runciter window, then copy your library roots and the `settings.ini` file to a backup folder. After installing 2026.2, open Preferences once to confirm your font, theme, and library paths carried over, then delete the old `index.db` files and the backup folder if everything looks correct.

## FAQ

### What happens to my saved searches after the 2026.2 upgrade?

Saved searches live in `settings.json` now and are carried over automatically from the old INI file. If a search was created while a library was closed, it will reappear once that library is reopened.

### Can I keep the index on a different drive from my text files?

Yes. Preferences > Index lets you set an explicit index path per library, and the index file is written there instead of the library root. Moving the text files does not require rebuilding the index as long as the library path is updated in Preferences.

### Why does the match count differ between substring and whole-word search?
​
Substring search counts every occurrence inside longer words, while whole-word search counts only matches surrounded by whitespace or punctuation. Switching modes re-runs the query against the index and updates the count in the status bar.

### Does the reader modify the text files it opens?

No. U He Runciter opens files read-only and never writes to your library, apart from the index file when you run a rebuild. Line endings and trailing whitespace are preserved exactly as stored.
​
## Notes
​
U He Runciter is an independent reader application and is not affiliated with the estate of Philip K. Dick or any publisher. Windows is a trademark of Microsoft Corporation. The half-life reading theme borrows its name from the Runciter premise in Ubik, used here as an informal reference only.

<!-- m:a2bf139850 -->
