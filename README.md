# ASE-MutationChanceBooster

Gives bred baby dinos an extra, independent per-side chance to roll one bonus mutation point, capped at your server's mutation limit.

For ARK: Survival Evolved (ArkApi 3.56). Private backup of the confirmed-working build.

- [`release`](release): the DLL and configs as running on the servers (webhooks, passwords and tokens blanked).

## How it works
**Main settings** (all in `config.json`, explained in `config-commented.jsonc`)
- `StartUp`: Loaded once on Plugin_Init (/restart). No in-game commands - edit this file and reload the plugin (plugins.unload / plugins.load) to apply changes.
- `ChanceMultiplier`: 1.0 = vanilla ARK, unchanged - the plugin becomes a no-op. 2.0 = roughly double vanilla's mutation chance. 3.0 = roughly triple. There is no SDK-exposed function for the native mutation roll to hook directly (it...
- `MaxAllowedRandomMutations`: A bonus point is never granted if the side's mutation count (after the game's own roll) is already at or above this cap - keeps this plugin from ever pushing a dino over your server's real mutation limit. Match this...
- `ExcludedDinoBPs`: Case-insensitive substring match against the baby's full blueprint path. Any dino whose path contains one of these strings never receives a bonus mutation - e.g. "Titanosaur_Character_BP" excludes Titanosaurs (which...

## Install
Copy the files in [`release`](release) into `ShooterGame/Binaries/Win64/ArkApi/Plugins/MutationChanceBooster/` and run `plugins.load MutationChanceBooster` (or restart the server).

## Source code

The source code is kept private. This repo holds the release only.
