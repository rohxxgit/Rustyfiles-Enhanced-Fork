# RustyFiles Enhanced

An unofficial fork of [RustyFiles](https://github.com/gelenmedya/rustyfiles) 1.3.4 by Özer Güzel (gelenmedya), a file
manager for Windows that also provides a dock in place of the taskbar. This fork adds more control over that dock.
RustyFiles and nearly all of its code are the original author's work. Please report problems with these changes here,
not to the original project.

> **Every RustyFiles update needs patching again.** An update replaces the patched program, so run
> `patch-rustyfiles.cmd` after each one. If a new version has changed too much, the script stops without installing
> anything, and the patch has to be updated first.

## What has been added

The additions are built into RustyFiles itself, not a separate tool or overlay. The two new options sit with the other
dock options in Settings, apply while RustyFiles is running, and are saved in its normal settings file.

| Change | Why |
| --- | --- |
| **Icon spacing** (Settings > Dock): 4 to 32 px between the middle icons | The original has a fixed 10 px gap. The only way to change it was to resize the whole dock. |
| **Taskbar icon sizing** (Settings > Dock): 60% to 130% | Makes icons bigger or smaller without changing the dock's height. |
| The sound panel's **Edit panel**, **Screen snip** and **Settings** buttons can be hidden | They could not be turned off before. |
| The sound panel shrinks when its bottom button row is empty | Otherwise a blank gap is left under the volume control. |

The two options are in the app's settings. To hide the three buttons, add `"edit"`, `"snip"` and `"gear"` to the
`dock_cc_hidden` list in `%APPDATA%\rustyfiles\settings.toml`, then restart RustyFiles.

## Files

| File | What it does | Why you would need it |
| --- | --- | --- |
| `rustyfiles-patched.exe` (under [Releases](../../releases)) | The ready-built program | The quickest way to get the changes. No build tools needed. |
| `patch-rustyfiles.cmd` | One script that downloads the matching source, applies the changes, builds, and installs over your copy | To build it yourself, or to get the changes back after RustyFiles updates. |
| `optional/settings-optional-backup.toml` | **Optional.** A backup of one set of look and dock preferences | Only if you want the same look. Back up your own `settings.toml` first. The changes work without it. |
| `enhanced.patch` | Only the changes, as a standard git patch | To read exactly what was changed, or apply it by hand. The script carries its own copy. |
| `README-original.md` | The original project's description | Features of RustyFiles itself. |
| `crates/` and the other folders | The full source with the changes applied | So you can inspect or build it directly. |
| `LICENSE` | The original MIT license | It must travel with the program. |

## Get the same setup

1. Install the program (either way below) on RustyFiles 1.3.4.
2. In Settings > Dock, turn the dock on, then set **Icon spacing** to 24 px and **Taskbar icon sizing** to 90%.
3. To match the rest of the look, including the three hidden buttons, close RustyFiles, back up
   `%APPDATA%\rustyfiles\settings.toml`, and put `optional/settings-optional-backup.toml` there as `settings.toml`.
   This replaces your own settings.

Add-ons, wallpaper and other Windows settings are not part of this repository.

## Use the ready-built program

Only for RustyFiles **1.3.4**, 64-bit Windows.

1. Install RustyFiles 1.3.4 from the original project.
2. Download `rustyfiles-patched.exe` from [Releases](../../releases).
3. Close RustyFiles (including from the tray).
4. In `%LOCALAPPDATA%\rustyfiles\current`, keep a copy of `rustyfiles.exe`, then replace it with the download, named
   `rustyfiles.exe`.

To undo, put your copy back.

## Build it yourself

You need [Git](https://git-scm.com), [Rust](https://rustup.rs) and the Visual Studio C++ Build Tools ("Desktop
development with C++"). Download `patch-rustyfiles.cmd` and double-click it. The first build takes around ten minutes
and several gigabytes of disk space. Run `patch-rustyfiles.cmd /build` to build without installing anything.

The script saves your original program in an `original` folder next to the source.

## Things to know

- The program is **unsigned**, so Windows may warn you. Only run it if you trust it, or build it yourself.
- RustyFiles' **auto-update replaces** the patched program. Turn auto-update off, or run the script again afterwards.
- On a newer RustyFiles version the patch may no longer fit. The script then stops without installing anything.
- On one Windows 11 PC, the script built 1.3.4 and the result was installed and checked. The script's own install step
  was last run in full with 1.3.3.

## License

MIT, the same as RustyFiles. Copyright (c) 2026 Özer Güzel for the original work.
