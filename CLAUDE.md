# CLAUDE.md

Personal rules live in `~/.claude/CLAUDE.md`. This file only covers Adrenaless.

## What This Is

One file, `Adrenaless.cmd`. It turns the in-game overlay, hotkeys and the metrics overlay off, disables AMD's `StartDVR` logon task that starts the recording server, restores everything from a backup on request, and opens Adrenalin. Nothing stays running.

The file is a batch and PowerShell hybrid. `<# :` is a harmless line to cmd and opens a block comment for PowerShell, so cmd runs the short header, which hands the whole file to PowerShell as a script block and exits before reaching the rest. The header puts the file's own path in `AdrenalessPath`, because a script block has no `$PSCommandPath`. The file must keep CRLF line endings and stay ASCII.

Opening the menu installs it: run from anywhere but `%AppData%\Adrenaless\Adrenaless.cmd`, the file copies itself there, overwriting an older copy, and creates `Adrenaless.lnk` in the user's Start menu under `01 Apps` with Adrenalin's icon if it is missing. One folder holds the copy and the backup, so removing it is that folder plus the shortcut. `-Status`, `-Open` and the elevated steps never install.

The menu runs unelevated and only elevates for a single step: it relaunches the file hidden with `-Apply`, `-Restore` or `-Clear` through `Invoke-Elevated`. Viewing the status or opening Adrenalin never raises a prompt.

`StartCN` is deliberately left alone. It starts Adrenalin at logon, and Adrenalin is what applies GPU tuning such as an undervolt; 1.0 disabled it and the tuning silently stopped applying after a restart. Third-party tools cannot replace that on recent Radeons, voltage control goes through AMD's own driver interface.

It replaces Adrenalize, a tray app that restarted AMD after every game launch and kept breaking it by killing the host of a hook still loaded in the running game.

## Opening Adrenalin

Menu option 3, or `-Open`, exists because Adrenalin gets stuck in a way only Task Manager used to fix. Its window process, `RadeonSoftware`, dies on its own, sometimes minutes after boot, while its background parts (`AMDRSServ`, `amdow`, `CPUMetricsServer`) stay alive and run elevated. A new launch then sees Adrenalin as already running, hands the request to those parts and exits in about a tenth of a second without writing a log, and when the background parts are hours old nothing ever shows up. Fresh background parts pass the request on fine, which is why the problem looks random.

`-Open` runs as the user and launches Adrenalin normally. If no window appears within twelve seconds it relaunches itself elevated with `-Clear`, which closes every Adrenalin part but never AMD's driver services, then launches Adrenalin again as the user. The launch must stay unelevated: Adrenalin quits during its splash when it inherits administrator rights.

## Crash While A Game Runs

Opening Adrenalin during a game crashed it when its background parts had been running for hours: `screen is not defined` in `MainDesktopWindow.qml`, exit code 13, then AMD's own `cncmd watch` restarted it hidden in the tray, which looks like nothing happened. Closing every Adrenalin part and opening it again, which is what option 3 does when Adrenalin won't show, fixed it, and it then opened mid-game in Overwatch and again after the game closed.

The crash only shows in Adrenalin's debug output, read through `OutputDebugString` with DebugView or a `DBWIN_BUFFER` listener. Its `RSX_Common` log in `%LocalAppData%\AMD\CN` says nothing, and no Windows crash report is written.

Versions 1.3 to 1.5 turned the in-game overlay on, believing the overlay being off caused the crash. That came from a test whose registry writes never reached the system, see Testing. On the real system the overlay was off the whole time Adrenalin worked in game, so 2.0 turns it off again.

Record And Stream is not managed. AMD rewrites `DvrEnabled` under `HKCU\Software\AMD\DVR` to 1 at every boot from its own store, whatever the switch inside Adrenalin says, so writing it changed nothing. Versions 1.0 to 1.2 wrote it anyway.

## Rules

- Only change what Adrenalin exposes as a setting, or AMD's own scheduled tasks. Never patch, rename or block driver files.
- Write registry values with the type that is already there, Adrenalin ignores the wrong type.
- Back up only on the first run, so a rerun never replaces the originals with values that are already changed.
- Stay one file. No installer, no background task, no config file.
- The README is written in normal sentence case, and no sentence ends with punctuation.

## Known

- `amdihk64.dll` is placed by Adrenalin's host service, `AMDRSServ`, into every process that uses AMD's D3D driver, including ones that were already running. With Adrenalin not running nothing is hooked; measured after a restart with `StartCN` off, then again after opening Adrenalin by hand.
- The hook itself is stock AMD behaviour. What actually broke AMD on this machine was restarting it underneath a running game, and opening it in game once its background parts were hours old.
- Adrenalize 3 kept its backup in `%AppData%\Adrenalize`, the script moves it over on first start so Restore still works.

## Releases

The version is `$Version` in the file, one digit after the dot. A release has one asset, `Adrenaless_v<version>.cmd`, and only the latest release is kept. The file finds itself through `%~f0`, so any name works.

## Checks

Windows PowerShell 5.1. `Adrenaless.cmd -Status` needs no admin and is the smoke test.

## Testing

Shells started from the Claude desktop app run inside its app package, and Windows gives a packaged app a private copy of `HKCU` and of `%AppData%`. Registry writes from those shells, and from elevated processes they start, land in that copy only: they read back fine there but AMD and every other program never see them. Files written under `%AppData%` go to `%LocalAppData%\Packages\Claude_*\LocalCache\Roaming`, and a shortcut created from there points at that folder. The repository and `%Temp%` are shared. To test for real, launch through `explorer.exe`, which starts the process outside the package, and have it write its output to a file under `%Temp%`.

That is also why the installer replaces a Start menu entry whose target is not `$InstallPath` instead of only creating a missing one.

## Every Repository Of The Owner's

The owner's rules of 1 December 2026, the same section in every repository's `CLAUDE.md`:

- The README matches the owner's other repositories: the title, at most one picture (a screenshot or the demo, nothing else), then `Features`, `Quick start`, `⚠️ Important` and `Technical details`, a handful of short bullets each with no end punctuation. Every Features bullet starts with a verb (`Keeps`, `Shows`). The last Technical details bullet is the licence, `MIT, see [LICENSE.txt](LICENSE.txt)`. A downloaded exe gets this Important line word for word: `Windows may warn on the first run since the app is not signed: More info, then Run anyway`.
- The repository's description on GitHub is one or two sentences: what the app is, then what it does best.
- One workflow run stays visible in Actions. After every push, cancel the runs it started and delete them (`gh run cancel <id>`, `gh run delete <id>`); a run that makes a release, such as a tag's, finishes first. Then delete every run but the newest: `gh run list -L 100 --json databaseId -q '.[1:][].databaseId' | xargs -rn1 gh run delete`.
