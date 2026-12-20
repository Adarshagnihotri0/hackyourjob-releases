# Hack Your Job for Mac

Downloads for **Hack Your Job**, a local job-application assistant for Naukri and Indeed.

**[Download the latest DMG](https://github.com/Adarshagnihotri0/hackyourjob-releases/releases/latest/download/HackYourJob.dmg)** · [All releases](https://github.com/Adarshagnihotri0/hackyourjob-releases/releases)

Universal build for Apple silicon and Intel, macOS 11 or later. No Python install needed.

## Install

1. Open `HackYourJob.dmg` and drag **Hack Your Job** into **Applications**.
2. The first time, right-click the app and choose **Open**, then **Open** again (the app isn't notarized yet, so macOS asks once).
3. A Terminal window sets things up (needs internet the first time), then your browser opens the local control panel.
4. Install [Google Chrome](https://www.google.com/chrome/) if you don't have it.

Settings live in `~/Library/Application Support/HackYourJob` and survive updates.

## About this repo

This repository only holds release binaries and the download page (`index.html`, deployed on Vercel).
Releases are published automatically by the build workflow in the app's source repository.
