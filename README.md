# Hack Your Job for Mac

Downloads for **Hack Your Job**, a local job-application assistant for Naukri and Indeed.

🌐 **Website: [hackyourjob.vercel.app](https://hackyourjob.vercel.app)**

**[Download the latest DMG](https://github.com/Adarshagnihotri0/hackyourjob-releases/releases/latest/download/HackYourJob.dmg)** · [All releases](https://github.com/Adarshagnihotri0/hackyourjob-releases/releases)

Universal build for Apple silicon and Intel, macOS 11 or later. No Python install needed.

## Install

1. Open `HackYourJob.dmg` and drag **Hack Your Job** into **Applications**.
2. Open the app. The first time, macOS says it "could not verify" the app is free of malware, because it isn't notarized by Apple yet. Click **Done**.
3. Open **System Settings → Privacy & Security**, scroll to **Security**, and click **Open Anyway** next to the Hack Your Job message. Confirm with **Open Anyway** and your password. You only do this once.
   Or in Terminal: `xattr -dr com.apple.quarantine "/Applications/Hack Your Job.app"`
4. If macOS asks whether Hack Your Job may control **Terminal**, click **Allow**.
5. A Terminal window sets things up (needs internet the first time), then your browser opens the local control panel.
6. Install [Google Chrome](https://www.google.com/chrome/) if you don't have it.

Settings live in `~/Library/Application Support/HackYourJob` and survive updates.

## About this repo

This repository only holds release binaries and the download page (`index.html`, deployed on Vercel).
Releases are published automatically by the build workflow in the app's source repository.
