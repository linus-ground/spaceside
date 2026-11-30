# SpaceSide

SpaceSide turns the key next to your space bar into a Korean/English input switch key on macOS.

This repository is used for distribution only. It contains no source code. Installers (DMG) are published under [Releases](https://github.com/linus-ground/spaceside/releases), and the website and update feed are served from [GitHub Pages](https://linus-ground.github.io/spaceside/).

## How it works

SpaceSide remaps one key you choose (for example, the right Command key or the Korean/English (Han/Yeong) key on a Korean keyboard) to Caps Lock on the keyboard you choose, using the macOS HID key mapping (`hidutil`). The macOS setting **Use the Caps Lock key to switch to and from ABC** then switches between ABC and your Korean input source.

- No Accessibility, Input Monitoring, or system extension permissions are required. SpaceSide never sees what you type.
- The mapping applies only to the keyboard you choose and is reapplied after restarts, sleep, and reconnecting the keyboard.
- When you quit SpaceSide, the key returns to its original function.
- The remapped key loses its original function while SpaceSide is running.
- Keyboards that Karabiner-Elements modifies are not affected. In Karabiner-Elements, turn off **Modify events** for that keyboard to use SpaceSide with it.

## Requirements

- A Mac with Apple silicon (M1 or later)
- macOS 26 or later

Intel-based Macs are not supported.

## Installation

1. Download `SpaceSide-x.y.z.dmg` from the [latest release](https://github.com/linus-ground/spaceside/releases/latest).
2. Open the disk image and drag SpaceSide into the Applications folder.
3. Launch SpaceSide from the Applications folder. It appears in the menu bar, not in the Dock.
4. Choose your keyboard, then press the key you want to use. Try switching input sources right away in the same window.
5. In System Settings > Keyboard > Text Input > Input Sources > Edit…, make sure **Use the Caps Lock key to switch to and from ABC** is on. SpaceSide shows a reminder with a button if it is off.

SpaceSide opens at login by default. You can change this in Settings.

## Updates

SpaceSide checks for updates once a day using [Sparkle](https://sparkle-project.org). When a new version is available, SpaceSide shows a prompt; choosing **Install Update** downloads, verifies, and installs it, then relaunches the app. To check manually, choose **Check for Updates…** from the menu bar icon. Automatic checks can be turned off in Settings.

Your key settings are preserved across updates.

## License

SpaceSide is distributed under the [PolyForm Perimeter License 1.0.1](LICENSE.md). You may use and share it for any purpose, including commercial use, except to provide others with a product that competes with SpaceSide.

Third-party components and their licenses are listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## Repository contents

| Path | Description |
|------|-------------|
| `docs/index.html` | Website (GitHub Pages) |
| `docs/appcast.xml` | Update feed read by the app. Each release is signed with an EdDSA key, and the app installs only updates whose signature matches. |
| `LICENSE.md` | License |
| `THIRD-PARTY-NOTICES.md` | Third-party notices |
