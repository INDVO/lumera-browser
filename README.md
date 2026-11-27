<div align="center">

<img src="assets/hero.png" alt="Lumera" width="100%" />

<br />

[![Latest release](https://img.shields.io/github/v/release/INDVO/lumera-browser?style=flat-square&label=release&color=7b5cff)](https://github.com/INDVO/lumera-browser/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-2b2b36?style=flat-square)](https://github.com/INDVO/lumera-browser/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/INDVO/lumera-browser/total?style=flat-square&color=1fd9c0)](https://github.com/INDVO/lumera-browser/releases)
[![Status](https://img.shields.io/badge/status-beta-f5a524?style=flat-square)](https://github.com/INDVO/lumera-browser/releases)

### A browser that stays out of the way.

No tab strip, no address bar across the top, no bookmarks toolbar eating your screen.
One quiet capsule at the bottom, one shortcut away from everything.

**[Download Lumera](https://github.com/INDVO/lumera-browser/releases/latest)** · Windows 10/11 · ~265 MB

**Lumera is in beta.** Everything here works, but features still change and rough edges happen — updates land often.

</div>

---

## What it feels like

Lumera is built around a single idea: the page is the interface. Chrome is the canvas, not the frame.

- **Full-screen by default.** The browser opens into the page, not into a toolbar.
- **One capsule instead of a toolbar.** Tabs, search, history and spaces live in one small control at the bottom edge. It appears when you need it and fades when you don't.
- **Spaces.** Separate work, study and personal tabs into named groups that never mix.
- **Tabs that behave.** Search across open tabs, return to recently closed ones, close others or everything below with a right click. `Ctrl+Tab` jumps to the tab you used before, `Ctrl+K` opens tab search.
- **Notifications stay in the browser.** Site notifications appear in the capsule and are cleared from there, so system toasts never cover the page.

## Quiet by default

- **Built-in ad and tracker blocker.** Works across the web, not just on video sites.
- **Pages translated in place.** One click in the capsule turns a foreign page into Russian and brings the original back the same way. Add your own AI key in settings for a livelier translation; the built-in engine takes over automatically when the model is unavailable.
- **No Windows passkey prompts.** Sign in with your password; the system key picker never pops up over a page.
- **Private profiles.** Each profile keeps its own cookies, history and sessions on your machine. Nothing is uploaded.
- **Updates arrive in the browser.** When a new version is ready, Lumera offers it in the capsule — download, then restart. No manual downloads, no update pop-ups in the middle of work.

## Install (beta)

1. Download **LumeraSetup.exe** from the [latest release](https://github.com/INDVO/lumera-browser/releases/latest).
2. Run it. Lumera installs into your user folder — no administrator rights required.
3. Choose whether you want a desktop shortcut. A Start menu entry is always created, so Windows search finds Lumera.
4. Launch and start typing.

The installer is not code-signed yet, so Windows SmartScreen may ask for confirmation the first time. Choose **More info → Run anyway**.

## Updates

Lumera checks for updates in the background. When a new release is published here, the capsule shows a small dot and offers the download. The installer is verified with SHA-256 before it is applied, and your profile, tabs and settings stay untouched.

## Security

This repository contains **release builds only**. The source code is private and is not published here, including the automatic source archives GitHub attaches to releases — the only public artifact is `LumeraSetup.exe` together with the update manifest.

If you find a security issue, please open a private report through GitHub Security Advisories rather than a public issue.

## FAQ

**Is Lumera based on Chromium?** Yes. It uses Electron with a current Chromium engine, so websites and Chrome extensions work as expected.

**Does it work with Google sign-in?** Yes, including accounts that normally demand a passkey. Password and 2FA sign-in work.

**Where are my settings stored?** In `%APPDATA%\Lumera`. Deleting that folder resets the browser; uninstalling keeps your profile unless you remove it explicitly.

**Can I use several profiles?** Yes. Profiles are separate and can be exported and imported from settings.

---

<div align="center">
<sub>Lumera — built for one person who wanted a calmer browser.</sub>
</div>
