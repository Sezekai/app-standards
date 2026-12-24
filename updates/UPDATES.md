# Updates from inside the app, and from Tether (kit 1.2)

Every app updates itself: when there's a newer version, **Update** downloads it, checks it, swaps it in and reopens the app. The owner never unzips anything. **Tether** can do the same from the phone for any app that follows this file, with no per-app work in Tether.

Docket (Flutter, PC and Android) and Tether (C# helper and Flutter app) were the first to do this. Media Toolbox (PySide6) had an earlier updater, and its fixes are built into this kit.

## What the owner gets

- A message at start-up when there's a new version, plus an **Update** button in Settings → About (and a status-bar chip on the PC).
- **Update** shows the version, its size and what's new, then downloads with the full progress display: a bar, percentage, MB done of MB total, speed, time elapsed and time left, and **Stop**.
- The download is checked: the size must match exactly, the SHA-256 must match GitHub's fingerprint, every file must unzip, and the new `app-info.json` must say the version that was asked for.
- **PC:** "Restart now" or "When I quit". The app closes, the new version goes in place of the `App` folder, and the app opens again. Settings and data aren't touched, because they live outside `App`. If anything goes wrong, the old version is put back, and the app says why the next time it opens.
- **Phone:** the APK downloads, then Android's installer opens. The first time, Android asks to allow installing from this app.
- After an update: "Updated to X".
- **Tether:** each app's tile on the phone shows "Update: X". Tether downloads the update on the PC, closes the app properly, swaps it, and reopens it if it was open.
- No "Windows protected your PC" warning, because the app downloads the file itself. Only browser downloads get that mark.

## The contract

An app follows the kit when all six of these are true.

### 1. Releases on GitHub, readable without signing in

- The repo must be **public**, because the app asks GitHub without a token. A private repo's releases answer 404. Media Toolbox, Docket and Tether are public; make the others public before adding this.
- Tag `vX.Y.Z`. Assets:
  - **Windows:** `<Name>-vX.Y.Z-windows.zip`. It holds `<Name>\App\…` (the whole program folder).
  - **Android** (apps with a phone version): `<Name>-vX.Y.Z-android.apk`. Always signed with the same key, or it won't install over the old one. The Android `versionCode` (the `+N` in pubspec) must go up with every release.
- GitHub adds a SHA-256 `digest` to every asset by itself. The updater checks it.
- A single-file program (PyInstaller one-file, Electron portable) still ships as this zip, with the `.exe` inside `App\`. Media Toolbox already does this.

### 2. `app-info.json` in the App folder

The release workflow writes it. Tether finds it beside the program it launches, and the updater refuses a download without one. Tether (1.2+) also finds new apps by it: an app folder `<Name>\App\` with an `app-info.json`, beside Tether or your other apps, shows up in Tether's **Found on this PC** list, so a new app only needs to be put in place; it doesn't need adding by hand. `name` is the name it gets.

```json
{
  "schema": 1,
  "id": "docket",
  "name": "Docket",
  "version": "1.4.7",
  "repo": "Sezekai/docket",
  "exe": "Docket.exe",
  "quitArg": "--quit",
  "windowsAsset": "-windows.zip",
  "androidAsset": "-android.apk",
  "androidPackage": "com.sezekai.docket",
  "processNames": []
}
```

| Field | Meaning |
| --- | --- |
| `version` | The version of the files in this folder. It must match the release tag. |
| `repo` | Where releases come from. |
| `exe` | The program inside `App\` (to reopen it, and to send it `quitArg`). |
| `quitArg` | What asks a running copy to close properly (rule 4). Leave it `""` only if the app can't do that yet. Tether then closes its windows, and only ends it if the owner chooses Force update. |
| `windowsAsset` | The end of the Windows asset's name. |
| `processNames` | Only for apps whose processes don't run from `App\`: Electron portable builds run from `%TEMP%`. List the program names (for example `["Image Seek"]`) so Tether and the script can tell when the app is open. |

### 3. `apply-update.ps1` in the App folder

- Copy [apply-update.ps1](apply-update.ps1) into the repo as `tools/updates/apply-update.ps1`, unchanged, and have the workflow put it in `App\`.
- The app (or Tether) runs the copy from the **new** version. A fix to the swap then works the first time, instead of one update late, which is what happened with Media Toolbox's restart bug.
- What it does:
  1. Waits until every process running from `App\` (or named in `processNames`) has closed. Nothing changes if they don't close within 90 seconds.
  2. Renames `App` to `App.old`, then `.update\App` to `App`. These are instant renames on the same drive. If the second rename fails, `App.old` is renamed back.
  3. Starts the new version (`-Start`). If it quits with an error within 15 seconds, the old version is put back and started instead.
  4. Removes `App.old` and writes `result.json` (with no byte-order mark) and `update.log`.
- Plain ASCII, Windows PowerShell 5.1 (`powershell.exe`, which every Windows has). Don't use `??`, ternaries or other PowerShell 7 features.

### 4. `<exe> --quit`

- It asks the copy that's running to close **properly**, the same as Quit in the tray menu: it saves, finishes or stops its jobs, and doesn't just hide to the tray.
- It never opens a window. If nothing is running, it exits straight away.
- Use the app's one-window-only channel, which every app already has (STANDARDS.md "One window only"). Where a second start normally sends "show", send "quit" instead.
  - **Flutter:** the loopback socket (Docket `main.dart`).
  - **PySide6:** the `QLocalServer`.
  - **WPF:** the named pipe or mutex plus a message.
  - **Electron:** `app.requestSingleInstanceLock()`; the `second-instance` event gets the arguments.

### 5. The in-app updater

- Copy the file for the app's stack (below) unchanged. The UI is the app's own, and it must give the owner the experience listed above.
- **Check:** a few seconds after start-up, then twice a day while it runs. A newer release counts only once it has this device's file, so an update that can't be downloaded yet is never offered (the kit's `available` / `newer` already says so).
- **Ask before downloading:** show the version, size and the first lines of the release notes (STANDARDS.md "Nothing downloaded without asking").
- **Progress:** the full display, run as a job in the app's queue so the status bar shows it too. There's always a Stop.
- **Before quitting to install,** let running jobs finish or stop them the normal way, then quit normally so everything is saved.
- **Quit only if the install started.** If it fails (the kit throws, or returns false in Dart), show its message and keep the app open, with the update still ready to try again. Never quit first and install afterwards. For "When I quit", install on the way out, and log the error if it fails.
- **Report on the next start:**
  - "Updated to X" when this version is newer than the last one that ran (store `lastVersion` in settings).
  - The script's message if `.update\result.json` says it failed.
- **About a minute after start-up**, tidy up: remove `App.old*`, `App.failed` and `.update` (keep `update.log`). Waiting a minute matters, because the script may still need `App.old` to put the old version back. The kit leaves `.update` alone while an update is downloading or waiting to be installed, and tidies it next time.
- These old program folders are the app's own replaced files, not the owner's, so they're deleted rather than sent to the Recycle Bin.

### 6. Test hooks and the CI test

These hooks are only for the CI test:

- `<exe> --selftest-update`: pretend to be `<PREFIX>_PRETEND_VERSION` (default 0.0.1), use `<PREFIX>_UPDATE_API` as GitHub, download, check, install with restart args `--selftest-update-done`, then exit 0. Exit 2, 3 or 4 when a step fails.
- `<exe> --selftest-update-done`: write `UPDATED <version>` to `<data>\logs\update-selftest.txt`, then exit 0.

The workflow runs [ci/test-update.ps1](ci/test-update.ps1) after packaging and before publishing. It checks:

- the old copy really becomes the new version in the same folder;
- `--quit` closes a running copy;
- `--quit` opens nothing when no copy is running.

If any check fails, nothing is published.

## How one update runs

```
App (or Tether)                                          apply-update.ps1 (from the NEW release)
---------------                                          -------------------------------------
GET api.github.com/repos/<repo>/releases/latest
download <Name>-vX.Y.Z-windows.zip -> <AppParent>\.update\   (Tether: .update-tether\)
check size + sha256, unzip safely, check app-info.json
move the folder holding app-info.json to .update\App
copy .update\App\apply-update.ps1 -> .update\
start powershell.exe -File .update\apply-update.ps1      waits for the app's processes to close
  -Target <AppParent>\App -Staged .update\App            App -> App.old, .update\App -> App
  -WaitPid <pid> -Start <exe> -Result .update\result.json   starts <exe>; if it dies within 15 s, puts App.old back
quit normally                                            removes App.old, writes result.json
next start: "Updated to X"; a minute later, tidy up
```

## Lessons: don't repeat these

| What went wrong | Where | What the kit does |
| --- | --- | --- |
| "Windows protected your PC" on every downloaded update | Media Toolbox 2.2 | The app downloads the file itself. Its own downloads have no internet mark, so SmartScreen never sees them. |
| "certificate has expired" in the app, though the site was fine in a browser (Python only trusted certificates Windows had already saved) | Media Toolbox 2.4.2 | Python: `truststore` (Windows checks the certificate), then `certifi`, then Python's own list. .NET and Electron use Windows' check. Dart: if the handshake fails, it downloads with Windows' `curl.exe`. Checking is never turned off. |
| After "Restart now", the new copy reused the old copy's PyInstaller `_MEI` folder, which the old copy then deleted ("Failed to remove temporary directory", then "base_library.zip" missing) | Media Toolbox 2.4.3 | The script removes `_PYI*`/`_MEI*` variables and sets `PYINSTALLER_RESET_ENVIRONMENT=1` before starting anything. The Python updater does the same for the script. |
| A fix to the restart only worked one update late, because the old copy ran the old code | Media Toolbox 2.4.3 | The swap is done by the **new** release's script. |
| PowerShell started with no console at all silently does nothing (Dart `ProcessStartMode.detached`, Win32 `DETACHED_PROCESS`) | Docket 1.4.7 CI | Dart: `ProcessStartMode.normal`. Python: `CREATE_NO_WINDOW`. .NET: `CreateNoWindow = true`. Node: `detached: true` (which gives it a new hidden console). Always `-WindowStyle Hidden`. |
| PowerShell's `-File` can't pass an array (`-WaitPid 1,2` arrives as one string) | Tether | `-WaitPid "1,2"` is one string, which the script splits. |
| Windows PowerShell 5.1's JSON writer adds a byte-order mark that some readers reject | — | The script writes JSON with `[IO.File]::WriteAllText` (no BOM). Readers strip a BOM anyway. |
| Closing an app's window only hid it in the tray, so the swap would wait forever | Docket and Tether | `--quit` (rule 4). The script waits at most 90 seconds, then changes nothing. Tether ends an app only with Force update. |
| Running the script from inside the folder it moves (the working directory or the script file locks it) | — | Run a copy from `.update\`, with the working directory set to the App folder's parent. |
| Tidying up at start-up deleted `App.old` while the script still needed it to roll back | — | Tidy up a minute after start-up, not straight away. |
| Tidying up a minute after start-up also emptied `.update`, so an update started in that first minute lost its download | Found in Vesper 1.8.0, before release | `finishOnStart` skips `.update` while an update is downloading or ready (kit 1.1). |
| The phone was offered a release whose APK wasn't on it yet (its build had failed and was run again), and pressing Update then failed | Found in Vesper (its 1.7.5 release) | A release without this device's file isn't "newer" yet (kit 1.1). |
| The new version was put back because the app crashed while exiting: Dart's `exit()` runs the shutdown code of the libraries it loaded | Vesper 1.8.0 CI | The app's own job: in a Flutter app on Windows, end every path (`--quit`, a second start, the test hooks) with `TerminateProcess`, not `exit()` (`WinScreen.terminate` in Vesper). |
| Electron portable apps run from `%TEMP%`, so "nothing runs from App" looked true while the app was open | — | `processNames` in app-info.json. |
| Electron's update said "the download has no app-info.json": started from PowerShell 7 (CI's test, or a pwsh window), the app passed on PowerShell 7's module path, so Windows PowerShell's `Expand-Archive` loaded the wrong Archive module, unpacked nothing and still exited 0 | Waifu2x Batch 0.6.0 CI | Electron: the unzip starts Windows PowerShell without `PSModulePath`, with `$ErrorActionPreference = 'Stop'`, and fails on any error output (kit 1.2). |
| Electron's install never ran the swap script: Node's `detached: true` starts PowerShell with no console (the same silent failure as Dart's detached mode), and a child that isn't detached is killed with the app by libuv's job object | Waifu2x Batch 0.6.0 CI | Electron: a short PowerShell, started normally with a hidden console, launches the script with `Start-Process`, which outlives the app (kit 1.2). |
| A failed install would still have closed the app, so the owner lost their place and got no update, and the reason was only in the log | Batch Image Merger 1.5.0 (review) | Every stack: quit only after the install started. On a failure, show the message and stay open (kit 1.2, guidance only). |
| Zip entries with `..` could write outside the folder | — | Every updater refuses entries outside its folder, and checks CRCs or the SHA-256. |

## Kit versions

An app on an older kit moves up by copying its stack's updater file again. Nothing else in the app has to change.

- **1.2** (24 December 2026): Electron only. The swap script now actually starts (kit 1 and 1.1 started it with no console, so nothing was ever installed). The unzip works when the app was started from PowerShell 7 (CI's test, or a pwsh window), and a failed unzip or launch shows its real error. Only `electron/app-updater.js` changed. This file now also says, for every stack, to quit only once the install has started, and to show the error otherwise. That's app code, so an app that already quits on a failed install should change.
- **1.1** (24 December 2026): the tidy-up leaves a download in progress alone, and a release without this device's file isn't offered. Only the updater files changed; `apply-update.ps1` and `test-update.ps1` are still kit 1.
- **1** (December 2026): the first version.

## Per stack

### Flutter (Docket, Tether, Shiori, Sable, Vesper)

- Copy [flutter/app_updater.dart](flutter/app_updater.dart) to `lib/core/app_updater.dart`. It needs `archive`, `crypto`, `path` and `path_provider`.
- Set it up in `main()`:

  ```dart
  AppUpdater.setUp(UpdateConfig(appName: 'Shiori', repo: 'Sezekai/shiori', current: appVersion,
      log: (m, {warn = false}) => warn ? AppLog.I.warn(m) : AppLog.I.info(m)));
  ```

  `appVersion` comes from `--dart-define=<APP>_VERSION` in CI.
- **UI:** [flutter/update_ui_example.dart](flutter/update_ui_example.dart) is Docket's. Copy the flow, built with the app's own widgets: `check()`, `download(onProgress:)` inside a job, `install(restart: true)` then quit only if it returned true, or Android `install()`.
- **Android:** copy [flutter/MainActivity.kt](flutter/MainActivity.kt) (the comments at the top list the manifest permission, the FileProvider, `res/xml/update_files.xml` and the Gradle line).
- **`--quit`:** see Docket's `main.dart`. A second start sends `quit` instead of `show` over the loopback socket. With nothing running, it closes its own server and exits.
- **Test hooks:** see Docket's `main.dart` (`_runUpdateSelftest`).

### Python, PySide6 + PyInstaller (Media Toolbox, Gekko, others)

- Copy [python/app_updater.py](python/app_updater.py). Add `truststore` and `certifi` to requirements. Media Toolbox's `net.py` can then go, because this file includes the same certificate fallback.
- Run `check()` and `download()` as jobs. Then `install(restart=True)` and quit normally. If it raises `UpdateError`, show the message and stay open. Run `finish_on_start()` a minute after start-up.
- **Media Toolbox already updates itself** by swapping its single `MediaToolbox.exe`. Moving it to the kit means:
  - the release zip gets `app-info.json` and `apply-update.ps1`;
  - `updater.py` / `update_ui.py` call `app_updater` instead;
  - it gets `--quit` over its `QLocalServer`.

  Its old updater only replaces `MediaToolbox.exe`, so the first kit release has to go in by hand once (replace `App`). The release notes should say so.

### .NET / WPF (Ginkgo, Kestrel)

- Copy [csharp/AppUpdater.cs](csharp/AppUpdater.cs). It's plain .NET 8+ with no packages, and safe for trimming and AOT (it uses `JsonDocument`).
- `CheckAsync`, then `DownloadAsync(release, progress, token)`, then `Install(restart: true)` and `Application.Current.Shutdown()`. If it throws, show the message and stay open. Run `FinishOnStart()` a minute after start-up.
- **`--quit`:** the app's single-instance pipe sends "quit", and the running copy calls its normal shutdown.

### Electron (Waifu2x Batch, Image Seek, Lens Library)

- Copy [electron/app-updater.js](electron/app-updater.js) into the main process. It has no npm dependencies: Node's `https`, plus Windows' own `Expand-Archive` to unzip.
- Send `status()` to the window over IPC for the progress display.
- `install({ restart: true, processNames: ['Image Seek'] })`, then `app.quit()`. If it throws, send the message to the window and don't quit.
- Put `"processNames": ["<Product Name>"]` in app-info.json: a portable build runs from `%TEMP%`.
- Or ship electron-builder's unpacked folder (`--win dir`, `dist/win-unpacked`) as `App\`, as Waifu2x Batch does: it runs from `App\`, starts faster, and needs no `processNames`.
- **`--quit`:** in the `second-instance` handler, if the arguments include `--quit`, call `app.quit()`. The second instance itself exits because it didn't get the lock.

## CI steps (GitHub Actions, windows-latest)

After the self-test, in the Package step:

```powershell
$pkg = "package\<Name>\App"
# ... copy the build into $pkg ...
Copy-Item "tools\updates\apply-update.ps1" $pkg
$info = [ordered]@{ schema = 1; id = "<id>"; name = "<Name>"; version = $v; repo = "Sezekai/<repo>"; exe = "<Exe>.exe";
  quitArg = "--quit"; windowsAsset = "-windows.zip"; androidAsset = "-android.apk"; androidPackage = "com.sezekai.<id>"; processNames = @() }
[IO.File]::WriteAllText((Join-Path $pkg "app-info.json"), ($info | ConvertTo-Json))
Compress-Archive -Path "package\<Name>" -DestinationPath "<Name>-v$v-windows.zip"
```

Then, before uploading or publishing:

```yaml
      - name: Test updating from inside the app, and --quit
        shell: pwsh
        run: ./tools/updates/test-update.ps1 -Package "package\<Name>" -Zip "<Name>-v${{ steps.ver.outputs.version }}-windows.zip" -Version "${{ steps.ver.outputs.version }}" -Exe "<Exe>.exe" -Prefix "<PREFIX>"
```

## Tether

Nothing to do in Tether for a new app. When an app in Tether's list has an `app-info.json` beside its program, Tether:

1. checks its repo every 6 hours, or when the owner asks;
2. shows "Update: X" on its tile and in the Home card;
3. downloads to `<AppParent>\.update-tether` and checks the download the same way;
4. runs `<exe> <quitArg>`, then closes its windows, and ends it only with Force update;
5. runs the new release's `apply-update.ps1`, and reopens the app if it was open.

An app without `app-info.json` shows "can't be updated from Tether yet" on its sheet. Tether also updates itself this way: on the PC it restarts, and on the phone it uses the APK installer.

## Checklist for an app

1. The repo is public. Releases are `v<version>`, with `<Name>-v<version>-windows.zip` (holding `<Name>\App\`), plus the signed `-android.apk` for phone apps.
2. `tools/updates/apply-update.ps1` and `tools/updates/test-update.ps1` are copied in unchanged. The workflow puts the script and `app-info.json` in `App\`.
3. The stack's updater file is copied in unchanged, with the config set.
4. Settings → About has the version, **Check for updates** and **Update to X**. There's a message at start-up, and a status-bar chip on the PC. The full progress display runs with Stop, then "Restart now" / "When I quit", or "Install" on Android.
5. "Updated to X" shows after an update. A failed `result.json` is reported. Tidy-up runs a minute after start-up.
6. `<exe> --quit` closes a running copy properly and opens nothing.
7. `--selftest-update` / `--selftest-update-done` work. The CI test passes before publishing.
8. README "Install and update" says: press Update. By hand: replace `App`.
9. Release notes for the first kit version say: "This is the last version you need to install by hand."

## Prompt to paste into an app's chat

> Add in-app updates and Tether updates to this app, following `updates/UPDATES.md` in the repo `Sezekai/app-standards` (attach it and read it first, including the Lessons table). Copy the kit files for this app's stack unchanged, follow the contract and the checklist, add the CI update test, and release it. Make sure the repo is public. Tell me if anything in this app doesn't fit the kit before changing the kit.
