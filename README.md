# ALR Bridge releases

Install files and updates for **ALR Bridge**, a small private app that shows an Android phone's notifications on a
Windows PC over the home Wi-Fi.

**Get the newest version:** [Releases → Latest](https://github.com/r1zaac/alr-bridge-releases/releases/latest)

| File | For |
|---|---|
| `ALR-Bridge-<version>.apk` | the Android phone |
| `ALR-Bridge-PC-<version>.zip` | the Windows PC |
| `update.json` | the apps themselves: it tells them a new version is out |

From version 0.9.0 on, both apps update themselves: they read `update.json`, which is signed, and check each file
before installing it. Installing by hand is needed only once (see each release's notes).

This repository holds only the release files and their notes.
