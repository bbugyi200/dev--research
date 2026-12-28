# Hide the four circled menu bar icons from their own app settings

> **Research question:** What is the best way to hide many of the menu bar icons on my
> MacBook, or collapse them into a single icon with a dropdown?
>
> *Checked Mon Dec 28, 2026, on the MacBook (macOS 26.5) against the installed apps. I
> changed no settings.*

## Answer

**Turn off each icon in its own app. No new software is needed.** All four circled icons
belong to apps with a built-in setting for this, and the apps keep running without the
icon.

![Menu bar now, with each icon named, and simulated after hiding four](mac_menu_bar_icons__before_after.png)

*Figure 1. Hiding the four circled icons takes the bar from 10 app icons to 6. The lower
strip is an edited copy of the screenshot, not a real capture.*

| # | App | Turn the icon off | Get to settings later |
| - | --- | ----------------- | --------------------- |
| 1 | **Alfred** | Settings → Appearance → Options → check **Hide menu bar icon** | Type `?appearance` in Alfred |
| 2 | **Amethyst** | Settings → General → check **Hide menu bar icon**, then relaunch Amethyst | Open Amethyst again from Spotlight |
| 3 | **Hammerspoon** | Preferences → uncheck **Show menu icon** | Open Hammerspoon from Spotlight, then press ⌘, |
| 4 | **SpaceLauncher** | Settings → uncheck **Show SpaceLauncher in the menu bar** | Probably the same: open it again (not tested) |

**Do not use the macOS switch for Hammerspoon.** System Settings → Menu Bar → **Allow in
the Menu Bar** has one checkbox per app. Hammerspoon also draws your pomodoro timer and
the green ping check, so I expect that checkbox to hide all three. Its own **Show menu
icon** setting removes only the hammer.

## If you want a dropdown instead

![Which way should I hide a menu bar icon?](mac_menu_bar_icons__choice.png)

*Figure 2. A dropdown is worth adding only for icons you still click. (Mermaid CLI
12.0.0; 658 × 562 px, fit 99%.)*

macOS 26 has no built-in dropdown for app icons. My pick is **Thaw 2**, which is free,
open source, and actively maintained:

```bash
brew install thaw-app/tap/thaw@2
```

- **Use that exact name.** Thaw's docs say plain `thaw` now installs Thaw 3, which needs
  macOS 27.
- **It needs the Accessibility permission** to move icons. Screen Recording is optional.
- **Good candidates** are icons you click now and then, such as Tailscale or Amphetamine.

| Option | Cost | Verdict |
| ------ | ---- | ------- |
| App's own setting | Free | **Best for the four circled icons** |
| macOS **Allow in the Menu Bar** | Free | Good for apps with no setting of their own |
| Thaw 2 | Free | Best dropdown on macOS 26 |
| Bartender 7 | Paid, 4-week trial | Works, but more than this needs |
| Ice | Free | Skip: last stable release was October 2024; Thaw is its successor |

## What I checked

| Claim | Evidence |
| ----- | -------- |
| Setting names | Read from the installed copies of all four apps |
| Hammerspoon's setting affects only the hammer | Its source removes one icon; scripts create theirs separately |
| Pomodoro and ping check come from Hammerspoon | The Hammerspoon config on this Mac creates both |
| Amethyst needs a relaunch | Its source reads the setting only at startup |
| Space saved | The four icons' windows measure 151 of the 469 points used by app icons |

**Not tested:** I did not flip any setting or install Thaw. I matched the icons to apps by
their artwork and the apps running; Roost and Bob Capture are the least certain, and
neither is one you circled.

## Sources

- Apple: [Change Menu Bar settings on Mac](https://support.apple.com/guide/mac-help/change-menu-bar-settings-mchlad96d366/mac)
- Alfred: [I've hidden the menu bar icon and now can't find Alfred](https://www.alfredapp.com/help/troubleshooting/hidden-menubar-icon/)
- Hammerspoon source: [`MJMenuIcon.m`](https://github.com/Hammerspoon/hammerspoon/blob/f3928953/Hammerspoon/MJMenuIcon.m)
- Amethyst source: [`AppDelegate.swift`](https://github.com/ianyh/Amethyst/blob/1cf4bea/Amethyst/AppDelegate.swift)
- Thaw: [versions](https://github.com/thaw-app/Thaw/blob/db559a67/docs/VERSIONS.md) and [permissions](https://github.com/thaw-app/Thaw/blob/db559a67/docs/PERMISSIONS.md)
- Ice: [releases](https://github.com/jordanbaird/Ice/releases)
- Bartender: [macbartender.com](https://www.macbartender.com/)
