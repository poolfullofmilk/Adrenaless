# Adrenaless

## Features
- Turns off AMD's in-game overlay, hotkeys and metrics overlay, so nothing from AMD draws or triggers inside your games
- Stops AMD's `StartDVR` task, so its recording server no longer starts with Windows
- Backs up your original values first, and Restore everything puts them back
- Open Adrenalin opens it, and when it is stuck, closes its background parts with one admin prompt and opens it again

## Quick start
1. Download the `.cmd` file from the [latest release](https://github.com/poolfullofmilk/Adrenaless/releases/latest)
2. Double click it, it saves itself to `%AppData%\Adrenaless` and adds itself to the Start menu, so the download can go
3. Pick Apply settings, accept the admin prompt and restart when it asks

## ⚠️ Important
- Adrenalin still starts with Windows, so GPU tuning like an undervolt keeps applying at boot
- Switch Record & Stream inside Adrenalin itself, since AMD resets its registry copy at every boot
- AMD's drivers and services stay untouched, and nothing keeps running in the background
- To remove it, pick Restore everything, then delete `%AppData%\Adrenaless` and its Start menu entry

## Technical details
- One batch file, a newer download replaces the saved copy, your original values sit in `%AppData%\Adrenaless\backup.json`
- MIT, see [LICENSE.txt](LICENSE.txt)
