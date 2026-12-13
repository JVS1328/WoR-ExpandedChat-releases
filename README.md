# WoR-ExpandedChat-releases

Public release files for **Expanded Chat**, a War of Rights mod with chat and voice controls: filter text chat by
company and rank, unit tags on names, voice volume by group and per player, and your own mic volume. Read by the
[WoR Mod Manager](https://github.com/JVS1328/WoR-ModManager-releases). The mod's source lives in a private repo; this
repo only holds what players download.

Expanded Chat is a client-side DLL (`ExpandedChat.dll`) that installs into `War of Rights\bin\win_x64\mods`, loaded by the WoR Mod Loader (`winmm.dll`, which the Mod Manager installs). It only changes what the player sees and hears (and their own mic volume).

## What the manager reads

| File | Where | What it's for |
|---|---|---|
| `thumbnail.png` | this repo | Picture on the mod's card (16:9). |
| `description.txt` | this repo | Card text. |
| `manifest.txt` | this repo | The current version: `ExpandedChat.dll` with its checksum and the release that holds it. Written by `release.ps1`. |
| Releases | Releases tab | Tag = version (`v1.0.0`). Each holds `ExpandedChat.dll` + `changelog.txt` + `gamebuild.txt`. |

## Releasing a new version

1. Build `ExpandedChat.dll` in the source repo (`.\build.bat`).
2. Write this version's notes in `changelog.txt`.
3. `.\release.ps1 1.0.1 -DryRun` to check, then `.\release.ps1 1.0.1` to publish.

`gamebuild.txt` records the Steam build the mod was last checked against; the manager warns players whose game is a
different build. The mod finds the game code it hooks by pattern at startup, so it usually keeps working after an
update; on a build where a pattern no longer matches it does nothing until updated.
