# MacUpdateX

MacUpdateX is a native macOS app for checking and updating the apps installed in `/Applications`.
It shows one table with every installed app, its installed version, the newest version found, and where that version came from.

![MacUpdateX main window (interface prototype with sample data)](screenshot-main.png)

## What it does

- Reads the installed apps locally (bundle ID, version, architectures, Team ID from the code signature).
- Looks for newer versions in public sources: the app's own update feed (Sparkle), Electron update files,
  the Homebrew Cask index, the Mac App Store lookup, GitHub releases linked from the app, and a curated index of known download sources.
- Shows the version history of an app when you ask for it: versions from the Homebrew Cask history, with dates,
  and the download address template published by the vendor. Addresses are shown as text; they are not downloaded automatically.
- Marks every result with its source and a trust level. A version from an unverified source is only a suggestion and cannot be installed.
- Installs only from a vendor's own update feed, and only when the downloaded app has the same Team ID as the installed one.
  Otherwise the installation is cancelled. Nothing is installed without your confirmation.
- Keeps a log of errors and events you can open inside the app.

## Status

Early version, `0.1.0`. Installation is off by default and has to be enabled in the settings.
The release has been checked on one Mac only (Apple Silicon, macOS 14 or later). It is not notarized by Apple yet.

## Download

See the [Releases](../../releases) page. The DMG contains the app; drag it to `/Applications`.
Because the build is not notarized, macOS may ask you to confirm opening it the first time.

## Requirements

- macOS 14.0 or later
- Apple Silicon (arm64) for this release

## Source code

The source code is kept in a private repository and is not published here.
This repository contains only this description and the release files.

## Feedback and issues

Please open an [issue](../../issues) for bugs, missing sources or questions.

## Contact

Use the issues of this repository.
