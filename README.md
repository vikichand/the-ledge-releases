# The Ledge

**Your AI usage limits, on the edge of your screen.**

A thin strip on the edge of your screen, on Windows or a Mac. Move the mouse to it and a panel slides out with a ring for each AI coding tool you use (Claude Code, Codex, Antigravity, Cursor and more), and a card with your limits and when they reset.

<img src="assets/ledge.gif" alt="The Ledge on the right edge of the screen: the strip slides out into a panel of rings, and each ring's card slides out as it is hovered." width="100%">

## Download

<p>
  <a href="https://github.com/vikichand/the-ledge-releases/releases/latest/download/TheLedge-setup-x64.exe"><img src="assets/download-windows.png" alt="Download The Ledge for Windows" width="240"></a>
  &nbsp;
  <a href="https://github.com/vikichand/the-ledge-releases/releases/latest/download/TheLedge-macOS-beta.dmg"><img src="assets/download-mac.png" alt="Download The Ledge for Mac" width="240"></a>
</p>

- **Windows 10 (1809 or later) or 11, x64:** run `TheLedge-setup-x64.exe`. It installs for your account only and needs no administrator rights. It isn't code-signed yet, so SmartScreen may warn: choose **More info**, then **Run anyway**. To use it without installing, download `TheLedge-portable-x64.exe` from the [latest release](https://github.com/vikichand/the-ledge-releases/releases/latest).
- **Mac (beta), macOS 14 or later, Apple silicon or Intel:** open `TheLedge-macOS-beta.dmg` and drag The Ledge to Applications. The first time you open it, confirm it in **System Settings**, **Privacy & Security**, **Open Anyway**.

Once it's installed, The Ledge tells you when a new version is out and installs it when you choose. Each release lists its files and a `SHA256SUMS` file to check them against. What changed in each version is in [CHANGELOG.md](CHANGELOG.md).

## Privacy

The Ledge has no account, no server of its own and no telemetry. It reads the login each tool already keeps on your computer and asks that vendor's own usage service, the same one the tool uses for its usage screen. A key you paste is kept in Windows Credential Manager, or the Keychain on a Mac.

## Problems and ideas

[Open an issue](https://github.com/vikichand/the-ledge-releases/issues/new). Report a security problem privately instead: the **Security** tab, then **Report a vulnerability**. Never put a token, key or cookie in an issue or a screenshot.

## Licence

The Ledge is free to download and use, © 2026 Vikash Chand. It can't be sold, shared or changed; the terms are in [LICENSE](LICENSE).

Claude, Codex, Antigravity, Cursor and the other tools' names belong to their owners and are used only to identify each tool. The Ledge isn't affiliated with, endorsed by or sponsored by any of them.
