<div align="center">

<img src="docs/mark.svg" width="88" alt="">

# Forge

**Build interactive teaching widgets with a model that runs on your own computer.**

Describe a widget in plain words. Forge writes it, checks it twice and shows it
to you. Nothing about your students leaves the machine.

[![Latest release](https://img.shields.io/github/v/release/RU-EducationalPlatform/forge-desktop?style=for-the-badge&label=latest&color=e2622b)](../../releases/latest)
[![macOS](https://img.shields.io/badge/macOS-13%2B%20Apple%20silicon-1f1d2e?style=for-the-badge)](../../releases/latest)
[![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011-1f1d2e?style=for-the-badge)](../../releases/latest)
[![Linux](https://img.shields.io/badge/Linux-x86__64-1f1d2e?style=for-the-badge)](../../releases/latest)
[![Downloads](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2FRU-EducationalPlatform%2Fforge-desktop%2Fmain%2Fstats%2Fdownloads.json&cb=1&style=for-the-badge)](#downloads)

[Download](#download) · [What it does on your computer](#what-it-does-on-your-computer) · [First run](#first-run) · [Models](#models) · [Updates](#updates) · [Feedback](#feedback)

</div>

<br>

<img src="docs/app.png" alt="Forge with a finished Ohm's law widget: the plan and the request on the left, the code in the middle, the working widget on the right, and the badge 'Both checks passed' at the top.">

<div align="center"><sub>A widget built from one sentence. The plan, the code and the result sit side by side, and the badge says both checks passed.</sub></div>

<br>

This is where the **installed app** is published: the downloads and the feed the
app checks for updates. The source is in a private repository.

---

## Download

Take the newest build from **[Releases](../../releases/latest)**.

| Your computer | The file to take | About |
|---|---|---|
| **macOS** 13 or later, Apple silicon | `Forge-<version>-arm64.dmg` | Size on the release page. Drag to Applications. |
| **Windows** 10 (22H2) / 11, 64-bit | `Forge-Setup-<version>.exe` | Size on the release page. Needs WebView2, which Windows 11 includes. |
| **Linux**, x86_64 | `Forge-<version>-x86_64.AppImage` | Size on the release page. One file, no install. [See below](#opening-it-on-linux). |

`.deb` and `.rpm` packages may also be attached to a release.

> [!IMPORTANT]
> **These builds are not signed yet.** macOS will say the app is from an
> unidentified developer: open it once with right-click, then **Open**. Windows
> SmartScreen will warn: **More info**, then **Run anyway**. Signing is being
> arranged; until it is done, this notice is the honest state of it.

<!-- stats:start -->
### Downloads

| Platform | latest | All releases |
|---|---:|---:|
| macOS | 0 | 0 |
| Windows | 0 | 0 |
| Linux | 0 | 0 |
| **Total** | **0** | **0** |

<sub>Counted from GitHub's own release counters: the installers only, not models or other files. The early testers are counted once, as a group; after that only real downloads count, each release from the moment we finished checking it. A count is a download, not a person.</sub>
<!-- stats:end -->

### Opening it on Linux

An AppImage is the whole app in one file: nothing to install, nothing to
uninstall. Keep it wherever you like and delete it when you are done. Two steps,
and a third only if your machine needs it.

**1. Let it run.** A downloaded file is not executable. In Files, right-click,
**Properties**, **Permissions**, then tick **Allow executing file as program**.
Or in a terminal:

```bash
chmod +x Forge-*-x86_64.AppImage
```

Skip this step and the only thing you get is `Permission denied`.

**2. Open it.** Double-click it, or run `./Forge-*-x86_64.AppImage`.

**3. Only if it refuses, naming `fusermount`:**

```
fuse: failed to exec fusermount: No such file or directory
open dir error: No such file or directory
```

Nothing is wrong with the app or the download. An AppImage mounts itself using
FUSE, and many machines no longer ship it. Either run it without mounting:

```bash
./Forge-*-x86_64.AppImage --appimage-extract-and-run
```

or install FUSE once, after which double-clicking works: `sudo apt install fuse`
on Debian, `libfuse2` on Ubuntu 22.04, `libfuse2t64` on Ubuntu 24.04,
`sudo dnf install fuse` on Fedora.

Forge also needs a glibc of 2.31 or newer and WebKitGTK 4.1 (the
`libwebkit2gtk-4.1` package on Debian and Ubuntu, `webkit2gtk4.1` on Fedora).
Ubuntu 22.04 and later have both.

A good place to keep the file is `~/Applications`, so an update is one file
replaced.

---

## What it does on your computer

**It works offline.**
The model runs on your own machine. After the one-time model download, nothing
is sent anywhere to build a widget.

**Every widget is checked twice.**
First, a checker reads the code: it must follow the widget contract, follow the
privacy rules and follow the craft rules. The privacy rules are written for
student data (FERPA): a widget may not use the network, may not store anything,
and may not reach for the camera, microphone or any other device. Second, the
widget is rendered in a headless Chromium that ships inside the app, to confirm
that it actually draws. The badge at the top of a build says whether both
checks passed.

**Your files are yours.**
What you build is files in a folder you choose. Nothing about your students
leaves the machine.

---

## First run

<img src="docs/first-run.png" alt="The Forge welcome dialog offering three models, with one marked as recommended for this Mac.">

Forge looks at your computer's memory and recommends the largest model that
fits. Then:

- It shows the size of the download before it starts, and you can choose a
  different model or choose not now.
- The download resumes if it is interrupted.
- When it finishes, the file is checked against a SHA-256 fingerprint. A file
  that does not match is refused.
- The model is kept on your computer, so this happens once per model.

---

## Models

Forge uses our own fine-tuned Qwen2.5-Coder models, published at
[huggingface.co/sg2231/forge-models](https://huggingface.co/sg2231/forge-models). The app shows
the exact size before it downloads.

| Model | For computers with |
|---|---|
| **Forge 3B** | 8 GB of memory |
| **Forge 7B** | 16 GB of memory |
| **Forge 14B** | 24 GB of memory or more |

Larger models write better widgets and need more memory. You can change models
later from the picker next to the prompt box.

---

## Updates

`latest.json` on the newest release is what the app reads to notice a new
version. It tells you, with the note for that version, and waits. **Nothing is
ever installed behind your back**, and an update never touches your widgets or
the models you have downloaded.

---

## Feedback

Use **Send feedback** in the app, which opens an email you can read and edit
before sending. Or write to prosaidon@gmail.com. You can also
[open an issue](../../issues/new). Please say what you asked for, which build
you have, and what happened instead.

<div align="center">
<br>
<sub>Forge is part of <b>Knowsy</b>, built at Rutgers.<br>
Copyright © 2026. All rights reserved. The app is distributed here as a
binary; no licence to its code is granted.<br>
Bundled with the app: llama.cpp (MIT) · Node.js (MIT) · Chromium (BSD-3-Clause) ·
three.js (MIT) · webview (MIT). Models: Qwen2.5-Coder (Apache 2.0).</sub>
</div>
