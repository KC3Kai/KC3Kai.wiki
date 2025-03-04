KC3改 may stop working in Chrome, become unable to receive webstore updates and/or become removed from the webstore in the near future, due to changes in [Chrome's extension policy](https://blog.chromium.org/2024/05/manifest-v2-phase-out-begins.html). Updates will be posted here in the case that webstore publishing becomes no longer possible.

KC3改 is still usable in Chrome as of version 131 (2024-12-20), but Chrome may start automatically turning off manifest V2 extensions with the message <code>These extensions are no longer supported. Chrome recommends that you remove them.</code>, currently they may be manually turned back on with the grey sliders in <code>Manage extensions</code>. **It is strongly recommended to make Data Backups in Strategy Room regularly at this time, as it is unknown when KC3改 may become permanently turned off.**

There are reports that as of Chrome version 133 (2025-02), manifest V2 extensions have started being permanently disabled with no way to turn them back on. In this case, a replacement for webstore KC3改 is required:

## Option 1: damecon-browser
damecon-browser, a standalone KC3改 browser, is under development, and an alpha build is available for use.

[Download here](https://github.com/planetarian/damecon-browser/releases) (Expand the Assets section, select `damecon-browser-*.*.*-win.zip`)

Please see [instructions on its front page](https://github.com/planetarian/damecon-browser#-damecon-browser).

Recommended for most users. Note however that the current version is still alpha: core features work (including KCCP support and Data Backup restoring), but some side panel and Strategy Room features (such as screenshots and Showcase export) may not work and some browser QOL features may be missing. ([currently known missing features](https://github.com/planetarian/damecon-browser/issues/3))

## Option 2: Old Chromium
Install KC3改 in an old version of Chromium which still supports V2 extensions, and use that old version for nothing but playing KanColle.

Recommended for users who wish to keep all features of webstore KC3改 until damecon-browser catches up in development, and do not mind either installing Python or updating KC3改 manually.

**Note: For security reasons, not recommended to use old versions of Chromium for anything other than playing KanColle.**

### Automatic Installation + Update (Windows only)
* Install [Python](https://www.python.org/downloads/) if it is not already installed.
* Download [chromium-standalone-updater](https://github.com/KC3Kai/KC3Kai/releases/download/35.6.34/kc3kai-chromium-standalone-updater-win64.zip). The updater will download Chromium version 121 and the latest KC3改 release, which is ~450MB of files, so make sure it is in a location with enough disk space, then run `start-chrome-win` (do not run `chrome.exe` directly).
  * Alternatively, can download [chromium-standalone-updater with Chromium 121 already included](https://github.com/KC3Kai/KC3Kai/releases/download/35.6.34/kc3kai-chromium-standalone-updater-chromium-included-win64.zip) (126MB zip), if the above link has trouble downloading Chromium by itself.
* On subsequent runs of `start-chrome-win`, it will check for KC3改 updates and automatically download them if available.

### Manual Setup
* Download a version of Chromium which supports V2 extensions (versions before 124 recommended): [Official Site/Instructions](https://www.chromium.org/getting-involved/download-chromium/#downloading-old-builds-of-chrome-chromium), [Unofficial Listing](https://vikyd.github.io/download-chromium-history-version/#/)
* Follow ["Setup development build"](https://github.com/KC3Kai/KC3Kai/wiki/Setup-development-build) guide to choose a way to download KC3改 and install it into Chromium.
* Note: Unlike with webstore or damecon-browser or the above Automatic Installation, **KC3改 updates are not automatic, and must be done manually** by downloading the new zip release and overwriting the loaded files, or git pulling.

## Option 3: Edit registry flag (temporary solution)
[Edit registry flag](https://www.reddit.com/r/chrome/comments/1d799pa/tutorial_on_how_to_enable_manifest_v2_extensions/) to extend V2 support in Chrome temporarily until around June 2025.

**Note that improperly editing the registry may cause system instability, please do so at your own risk.**

