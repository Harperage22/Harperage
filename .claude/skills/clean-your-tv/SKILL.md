---
name: clean-your-tv
description: Clean an Android TV or Google TV (ads, tracking, preloaded apps) over Wi-Fi and give it an Apple TV-style home screen, using the CleanYourTV project. Runs only when the user calls /clean-your-tv.
argument-hint: "[TV model]"
disable-model-invocation: true
---

# Clean Your TV

Wrapper for [CleanYourTV](https://github.com/Gathin23/cleanyourtv) (MIT). `PROMPT.md` beside this file is
the project's own procedure, unmodified. This file only covers setup and how to work with the user.

## 1. Check where you are running

This needs a shell on a computer on the same Wi-Fi as the TV. In a cloud session, stop: say so and
tell the user to open this repository in Claude Code on their own computer, then run `/clean-your-tv` there.

## 2. Get the tools

Reviewed version: `bd19f087e7cad689bceea9c2f1d95c7c92c11d82`. Keep the clone outside this repository,
because it will hold backups, screenshots and an ADB key that must never be committed.

```bash
git clone https://github.com/Gathin23/cleanyourtv ~/cleanyourtv
git -C ~/cleanyourtv checkout bd19f087e7cad689bceea9c2f1d95c7c92c11d82
cd ~/cleanyourtv
python3 -m venv tools/venv && tools/venv/bin/pip install -r tools/requirements.txt
```

If `~/cleanyourtv` already exists, look at it first and do not overwrite it. Ask before using a newer version.

The launcher also needs JDK 17 to 22 and Android SDK platform 34 with build-tools 34. On macOS, ask first, then:

```bash
brew install openjdk@17 android-commandlinetools
sdkmanager "platforms;android-34" "build-tools;34.0.0"
```

## 3. Follow PROMPT.md

Read `PROMPT.md` in full, and `AGENTS.md` in the clone, then follow them on the real TV. Their safety
rules always apply. Use the clone's `tools/` and `launcher/` scripts; do not write replacements.

Match the TV by its exact model code (`tools/tv.py --probe`), never by brand or screen size. For Xiaomi
and Mi sets, look for the code under `examples/xiaomi-*` and `examples/redmi-*`. With no exact match, do
not apply another model's list: find the bloat on this TV as `PROMPT.md` describes.

## 4. Working with the user

Assume they have not done this before. Explain each step in one plain sentence.

- Get a clear yes before each stage that changes the TV: disabling apps, installing the launcher, rebooting.
- Show the list of apps to be disabled, with what each one does, before disabling anything.
- Do the clean-up first and check the TV works after a reboot. Offer the new home screen after that.
- Tell them where the backup and the restore command are before the first change.
- Finish by closing ADB and checking it is closed, as `PROMPT.md` describes.
