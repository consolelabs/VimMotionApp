<div align="center">

<img src="img/Icon.png" width="100" alt="VimMotion icon">

# VimMotion

**Click macOS buttons and switch windows from the keyboard, in the style of vim-easymotion.**

![platform](https://img.shields.io/badge/platform-macOS-lightgrey)
[![release](https://img.shields.io/badge/release-1.2.3_(2021)-lightgrey)](https://github.com/consolelabs/VimMotionApp/releases/latest)

</div>

> **No longer maintained.** The last release, 1.2.3, is from March 2021. A [user report](https://github.com/consolelabs/VimMotionApp/issues/37) says it freezes or does not work on macOS 26.

<p align="center"><img src="img/tutorial.gif" alt="VimMotion showing letter tags on screen and triggering one"></p>

## Download

Get the `.dmg` from the [1.2.3 release](https://github.com/consolelabs/VimMotionApp/releases/latest), open it and drag the app to Applications. It needs macOS 10.13 or later, and 1.2.3 added Apple silicon support. The app asks you to grant it permission.

The old Homebrew instructions no longer apply: the cask was left at 1.2.2.

## Use

| Keys | What happens |
|---|---|
| `⌘ ;` | Hint mode: letter tags appear on clickable elements. Type a tag to click it, `Delete` to filter again |
| `Space` | Hide the tags for a moment |
| `Tab` in hint mode | Switch windows of the current workspace (needs Screen Recording permission) |
| `⌘ '` | Scroll mode: `Tab` picks a scroll area, `H J K L` scroll |
| `Esc` or `⌘ W` | Leave the mode |

Preferences let you change the hotkey and tag letters and reverse `J` and `K`. Several monitors are supported.

<p align="center"><img src="img/preferences.png" alt="VimMotion preferences window"></p>

## Known limits

- Some apps built with Electron do not show tags ([issue 4](https://github.com/consolelabs/VimMotionApp/issues/4)).
- Mission Control is not supported ([issue 1](https://github.com/consolelabs/VimMotionApp/issues/1)).
- This repository holds the releases and pictures. It does not hold the source code.

## Other small Mac apps

[Hidden Bar](https://github.com/consolelabs/hidden) hides menu bar icons. [Blurred](https://apps.apple.com/app/id1497527363) dims inactive windows.

The repository carries the [Unlicense](LICENSE). Made by Console Labs, [console.so](https://console.so).
