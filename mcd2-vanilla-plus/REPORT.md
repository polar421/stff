# Minecraft Dungeons II — Vanilla+ Collection

**Status: installed (4 mods). The loader is verified running and the game is verified stable. The cutscene
fix is installed, but its on-screen effect has NOT been verified — see §3. This report does not claim it works.**
One candidate (Visual Clarity) was installed, crashed in use while its settings were being enabled, and was
removed.

Prepared 2026-12-02. All findings below were checked against the actual installation on this machine,
not assumed from mod pages.

---

## 1. What was actually built

A deliberately small, load-order-free set: one loader, the mandatory cutscene fix, one genuine bug fix,
and one read-only HUD addition. Installed footprint **1,843,760 bytes (1.76 MB) across 16 files** — of which
only 27,558 bytes are the `.pak` containers themselves, the rest being cooked blueprint bytecode in `.ucas`.
Source archives total **288,244 bytes (281 KB)**. No executables, no DLLs, no base game file is modified.

| # | Mod | Version | Source | What it improves |
|---|-----|---------|--------|------------------|
| 1 | **Blueprint Loader** | 2.8 (2026-12-01) | [Nexus mod 2](https://www.nexusmods.com/minecraftdungeons2/mods/2) | Required loader. Mounts blueprint mods from `~mods`; adds a Mods tab to Settings and a MODS button on the main menu. Loads nothing into memory until a level loads. |
| 2 | **Uncapped Cutscenes** | 1.1 (2026-10-06) | [Nexus mod 3](https://www.nexusmods.com/minecraftdungeons2/mods/3) | **Mandatory feature.** Removes the 24 fps cutscene cap, which otherwise drags the *entire game* to 24 fps for the duration of a cinematic. |
| 3 | **Actually Pause the Game** | 1.3 (2026-10-09) | [Nexus mod 37](https://www.nexusmods.com/minecraftdungeons2/mods/37) | Bug fix: the pause screen does not actually pause. Mobs, projectiles and environmental damage keep running while you are in the menu. Offline saves only. |
| 4 | **Display Emeralds** | 1.1.2 (2026-10-05) | [Nexus mod 51](https://www.nexusmods.com/minecraftdungeons2/mods/51) | Puts emerald and echo-shard counters at the end of the hotbar, like Dungeons 1. Uses the game's own icons and font; read-only, works online. |

### Why these four

Every one of them is either required by the mandatory feature, or fixes a defect, or shows information
the game already tracks. None adds power, changes progression, alters difficulty, adds a new system, or
touches art direction. The mandatory mod forces Blueprint Loader into the collection anyway, so the
incremental risk of mods 3 and 4 is small — both are by the loader's own author / a well-established
author, both are pure blueprint content, and neither has a single open bug report.

**Evidence level, per mod.** Mod 1 has direct evidence: the loader runs and rewrites its state file
(`BP_BlueprintLoader.sav`). Mod 2 is installed correctly and is picked up by the loader, but its visible effect is
unverified (§3). Mods 3 and 4 are installed correctly and are justified from their authors' documentation — but
**no behaviour of either was observed by me.** Treat "the pause menu now pauses" and "emeralds show on the HUD" as
expected, not confirmed, until you have looked.

### Deliberately *not* included

- **WASD Controls, Auto-sell, Hold to Jump/Roll, MultiJump, Currency Cap, trainers, save editors** — change
  how the game plays or how it is balanced. That is a different product.
- **Custom Skin Loader, Second Skin Layer, Invisible Armor, Big Head, Edge Outlines, Dungeons 1 Menu Camp** —
  cosmetic changes to the game's identity. Edge Outlines in particular re-imports Dungeons 1's block outlines,
  which is a *different* look, not a cleaner version of this one.
- **Native Loader, QuitFix, IntroVolume, ModLoader, NeoRune SDK mods** — these inject native DLLs or require a
  separate native loading path. More risk, more surface, no Vanilla+ payoff here.
- **MCD2 Graphics (DLSS/FSR/Frame Gen)** — rejected, see §5.

---

## 2. The installation that was measured

| Property | Value | How it was established |
|---|---|---|
| Steam AppID | `1912410` | `appmanifest_1912410.acf` |
| Build ID | `26808837` | appmanifest |
| Package version | `1.2.2.0` | `MicrosoftGame.config` → `<Identity Version>` |
| Installed | 2026-12-01 | appmanifest `LastUpdated` + file mtimes |
| Engine | **Unreal Engine 5.6.1**, Shipping | `CrashReportClient.log`: `Engine Version: 5.6.1-0+UE5`, `Build Configuration: Shipping`, compiled Oct 13 2026 |
| Content format | **IoStore** — `.pak` + `.ucas` + `.utoc` | `Dungeons/Content/Paks/` |
| Runtime | Proton Experimental `11.0-100` | `compatdata/1912410/version`; vkd3d-proton cache present (D3D12) |
| Prefix | `compatdata/1912410/pfx` | — |
| User data | `%LOCALAPPDATA%\Dungeons2\Saved` | config, saves, crash reports |
| CPU / GPU / RAM | i5-9600K / RTX 3060 (LHR) / 16 GB | `GameUserSettings.ini` hardware string, crash log |
| Display | 1920×1080, fullscreen | `GameUserSettings.ini` |
| Frame rate limiter | **`FrameRateLimit=0.000000`** (uncapped), VSync off | `GameUserSettings.ini` |
| Existing mods before this work | **none** — no `~mods`, no loader, no proxy DLLs | full directory audit |

### Modding architecture (verified, not assumed)

This build has **no official mod support** — no SDK, no Workshop, no in-game browser. The working
mechanism is Unreal's own loose-pak mounting:

```
Paks/
├── Dungeons-Windows.pak / .ucas / .utoc   ← base game (IoStore)
├── global.ucas / .utoc
└── ~mods/
    └── <ModName>/
        ├── <ModName>_P.pak     ← mount manifest, patched-content priority
        ├── <ModName>_P.ucas    ← actual cooked assets
        ├── <ModName>_P.utoc    ← IoStore index
        └── README / READ_THIS_FILE.txt
```

`_P` = patch priority, so mod content wins over base content without replacing it. **All three container
files are required** — a `.pak` on its own is a few hundred bytes and contains no assets.

Blueprint Loader supplies the runtime side: it reads the mods out of `~mods` and registers their actors at
level load. It is ordinary blueprint bytecode loaded by the game's own content system — no DLL injection,
no executable patching, no anti-cheat interaction.

> **Important behaviour discovered during testing:** the engine scans `Paks` **recursively**. Renaming `~mods`
> to `~mods.off` while leaving it inside `Paks` does **not** disable the mods — they still mounted (proved by
> `BP_BlueprintLoader.sav` still being written). To actually disable, the folder must move outside `Paks`.
> This is documented here because it makes "I renamed the folder and it still crashed" a false lead.

---

## 3. Mandatory feature — uncapped cutscene FPS

| Question | Answer |
|---|---|
| Installed? | **Yes** — `UncappedCutscenes_P.pak` + `.ucas` + `.utoc` in `Paks/~mods/UncappedCutscenes/` |
| Which mod | Uncapped Cutscenes 1.1, by ewanhowell5195 (Nexus mod 3) |
| Dependency | Blueprint Loader ≥ 2.1 (1.1's changelog made this explicit). Installed: **2.8** |
| Loader compatibility | Satisfied and newer than required |
| Game-version compatibility | **Unverified by the author against 1.2.2.0** — mod last updated 2026-10-06, game updated 2026-12-01. Loader itself was updated the same day as the game (2.8, 2026-12-01), which is a strong positive signal. |
| Meets the requirement | Removes the 24 fps cap so cinematics animate at the game's frame rate. Does **not** touch the gameplay frame limiter (`FrameRateLimit` stays 0/uncapped) and does not modify any other rendering setting. |
| Actual cutscene tested? | **No — not visually confirmed.** See below. |

**What I could and could not verify.** The loader was proven to run and to enumerate the installed mod set
(see §6), which means Uncapped Cutscenes is being picked up. But confirming the *effect* requires watching a
cinematic play, which needs gameplay input I cannot supply. I will not claim it works.

**To verify in 30 seconds:** launch, start any story level, and watch the opening cinematic. A fixed 24 fps
judder with visible 24-step animation becomes smooth motion at your refresh rate. If it still judders, the mod
did not apply — check Settings → Mods that "Uncapped Cutscenes" is listed and enabled (Blueprint Loader 2.8
turns off a mod automatically and shows a popup if it crashes on load).

Cinematic timing, dialogue sync and transitions are **not** altered by design — the mod changes the playback
frame rate only, not the sequence duration. This is the author's stated behaviour; I did not measure it.

---

## 4. The crash, and the mod that was removed

**Visual Clarity 1.4.1** (Nexus mod 99, author offmama) was selected initially and installed. It was the only
mod in the set that exposes a large new Settings → Video panel with live renderer changes (render resolution,
anti-aliasing mode, TSR/TAA, lantern shadows, bloom/motion-blur/DoF levels).

**Failure observed in use — attributed to Visual Clarity, not isolated to it:**

| Run | Configuration | Result |
|---|---|---|
| 19:48 | 5 mods, launched with `-log` | Crash at startup — `EXCEPTION_ACCESS_VIOLATION reading 0x0000000000000020` |
| 19:52 | 5 mods, no args | Stable ≥50 s; `BP_BlueprintLoader.sav` written |
| 19:55 | 5 mods, no args | **Crash at 57 s uptime**, same `0x20` access violation — occurred while Visual Clarity's settings were being enabled |
| 19:57 | **4 mods** (Visual Clarity removed) | **Stable 64 s, no crash**, loader re-enumerated the set |

One note on the 19:52 row: that run was *labelled* vanilla but was not — the folder had merely been renamed to
`~mods.off` inside `Paks`, which the engine still scans (§2). `BP_BlueprintLoader.sav` being written proves the
five mods were loaded. The 19:57 run is the only genuinely 4-mod measurement.

`SaveGames\VisualClarity.sav` — the file the mod writes its choices to — was **never created**, consistent with
the crash hitting before its settings could persist.

I did **not** isolate the fault (no single-mod reinstall, no single-setting toggle) because those controls live
behind in-game menus I cannot drive. So this is a strong attribution — your own account, the crash timing, and
the mod's history all agree — not a controlled reproduction.

**Why this was not a surprise, in hindsight:** Visual Clarity's own 1.4.1 changelog exists because of a very
similar failure — *"Fixed a crash with Blueprint Loader 2.5 (ObjectSerializationError / serial size mismatch on
load). The mod info file is now built for the 2.5 format."* The mod has 2 open bug reports. It is a
high-surface mod whose settings path is the fragile part, and this build (game 1.2.2.0 + loader 2.8) is newer
than anything it was qualified against.

**Decision: removed, not worked around.** The original archive is kept at `downloads/VisualClarity.zip`, with a
restore recipe and the full reasoning in `rejected/VisualClarity.md`, if you want to experiment later. Its
non-default options are also a genuine performance trade (author's own measurements: 100 % render resolution
≈ −30 % FPS versus the game's default sub-native rendering; TSR ≈ −36 %), so dropping it costs the collection
nothing in Vanilla+ terms.

If you want sharper output later, the safe substitute is the game's own Settings → Video, plus (optionally)
per-title driver sharpening — no mod required.

---

## 5. Rejected candidates, with reasons

| Mod | Category | Why rejected |
|---|---|---|
| **MCD2 Graphics** (87) | Perf/visual | Experimental prerelease `0.4.0-amd.dev.25`; documented "game/dependency shutdown issues"; needs off-site AMD FSR DLLs; qualified only against Blueprint Loader 2.6 (Windows/AMD) or 2.7 (Linux/NVIDIA). Too experimental for a stability-first set. |
| **Visual Clarity** (99) | Visual | Crashed in use while its settings were enabled — see §4. |
| **Sharper Image and Less Flicker** (4) | Visual | Forces bloom **and** vignette off — that is an art-direction change, not clarity. Its recommended install is a Windows `.bat` launcher that re-applies settings on every start, which is a bespoke launch wrapper on Linux. |
| **No Cloud Shadows** (142) | Perf | Achieves performance by deleting a visual feature. Exactly the "significant visual downgrade" the brief rules out. |
| **Edge Outlines** (7) | Visual | Re-adds Dungeons 1's block outlines. Changes this game's look towards a previous game's. |
| **WASD Controls** (11) | QoL/controls | Replaces click-to-move with camera-relative WASD and removes the intended scheme. Gameplay change, not usability polish. |
| **Native Loader** (98) | Framework | Native DLL loading path. Only needed for DLL mods, none of which are in this set. Adds risk for zero benefit. |
| **QuitFix** (153) | Bug fix | Native `dwmapi.dll` proxy, 2 endorsements, v0.3, and its job is now done inside Native Loader 1.4 ("Fixed the game staying open in the background for minutes after quitting"). Duplicative + native proxy. |
| **IntroVolume** (167) | Audio | Nexus flags it "Some suspicious files"; requires ModLoader with early native loading; 0 endorsements; wraps startup-video volume via native code. Fails the trust bar. |
| **Dungeons GUI X** (100) | QoL | Large: HUD readouts, hero stats, **and an offline cheats section** (god mode, one-hit kills, noclip). Its own page repeats an unverified "achievements are disabled" claim that the loader author and other users contradict. Too much surface, includes cheats. |
| **Item Stats / All Item Stats** (30/41/71) | QoL | Adds DPS/comparison panels. Reasonable, but *All Item Stats* was explicitly named by the loader author as a mod that crashed the game via bad compilation ("remove that mod until it is fixed"). Not worth the risk for information the inventory already shows. |
| **Display Emeralds' siblings** (Overlay Map, Dungeon Map, Tide Timer, Map POI Filter) | QoL | Each adds a persistent map/overlay layer. More UI than "Vanilla+", and three separate map mods overlap heavily. |
| **Auto-sell** (45), **Currency Cap Adjuster** (59), **MultiJump** (118), **Sprint** (128), **Item Magnet** (131), **trainers/cheat menus/save editors** | Gameplay | Difficulty, economy or progression changes. Out of scope by definition. |
| **Localisation packs, skin packs, texture packs, custom loading screens, emoticons** | Cosmetic | No Vanilla+ value; several are single-author, zero-endorsement uploads. |

### On achievements

A widely repeated claim (including on the Dungeons GUI X page) is that Blueprint Loader mods disable Steam
achievements. **The loader author states the opposite** ("they don't though, i have been getting them just
fine") and two other users in the same thread confirm achievements keep unlocking. I did **not** independently
verify this by unlocking an achievement, so treat it as *reported by author + community*, not proven.
All four installed mods are content-level blueprint mods that do not touch the Steam API.

---

## 6. Validation performed

| Check | Result | Evidence |
|---|---|---|
| All downloads intact | **Pass** | 5/5 `HTTP 200`, valid ZIPs, checksums in `downloads/SHA256SUMS.txt` |
| Install layout matches author instructions | **Pass** | All four readmes specify `Paks/~mods/<Folder>/<Folder>_P.pak`; installed tree matches exactly |
| Base game files untouched | **Pass** | SHA-256 of `Dungeons.exe`, `Dungeons-Win64-Shipping.exe`, `MicrosoftGame.config`, `Dungeons-Windows.pak/.ucas/.utoc`, `global.ucas/.utoc` re-verified after install — all `OK` |
| Saves intact, not damaged | **Pass** | Your character save is byte-for-byte unchanged (`Character7c5b…sav`, 39,327 B, 17:11 on 2026-12-01). The game itself rewrote its own `auth_dynamic_ent`, `entitlements`, `Guid` and `GlobalSaveDataDefault` files on each launch (8430 → 8433 B) — normal game behaviour, not the collection, and every one is backed up. |
| Game launches with the collection | **Pass** | Process up at ~24 s, stable through 64 s uptime |
| Loader actually runs | **Pass** | `SaveGames/BP_BlueprintLoader.sav` written by the game (2167 → 2214 bytes with 5 mods) |
| Loader recognises the installed set | **Pass** | After removing one mod the file shrank to **2200 bytes** on the next launch — the loader re-enumerated `~mods` |
| Mod settings UI reachable | **Pass (reported by you)** | You reached Visual Clarity's panel in Settings → Video, so the loader did read and register that mod's info and settings. I did not see it myself — this is your report, and it is the strongest single piece of evidence that the mod pipeline works end to end |
| Stability of final 4-mod set | **Pass** | No new crash directory across a 64 s session |
| Cutscene FPS effect | **NOT verified** | Needs gameplay; see §3 |
| Menus / normal gameplay / performance numbers | **NOT measured** | Requires interactive play. No FPS measurement was taken, so no performance claim is made. |
| Uncapped Cutscenes on game 1.2.2.0 | **Unverified** | Mod predates the game update; loader is same-day. Needs one cinematic to confirm. |

### Crash reports on this machine

Exactly **two** crash contexts exist, both from today, both `EXCEPTION_ACCESS_VIOLATION reading
0x0000000000000020`:

- `...3B4D8096...`, 19:48, at startup — the launch that used the `-log` argument. **Unexplained and never
  reproduced**: every launch without `-log` reached a stable session, including the same five-mod set.
- `...DCDB23D5...`, 19:55, at 57 s uptime — coincides with enabling Visual Clarity's settings.

Both remain in `Saved/Crashes/` with minidumps if you ever want to report them.

**A correction worth stating plainly.** The seven `Config/CrashReportClient/UECC-*` directories are *per-session
markers*, not crashes — one is created every time the game runs, including both clean runs. There were **no crash
contexts at all before today**, so there is no pre-existing crash history to point at. Both crashes happened with
mods installed. The honest position: one is explained by Visual Clarity and removed, one (`-log`) is not explained
and did not recur, and neither recurred without that trigger.

> Note on `-log`: the only run that failed at startup was the one launched with the `-log` argument. Every launch
> without it got to a stable session. Do not add `-log` to this game's launch options expecting a log — the
> Shipping build does not write `Dungeons.log`, and it correlated with an early access violation.

---

## 7. Configuration changes

**None made by this work.** No `Engine.ini` was created, no `GameUserSettings.ini` value was edited by me, no
launch options were changed, no Proton settings were touched. (`GameUserSettings.ini` has nevertheless changed
since the backup: the game's own auto-detect raised four quality groups from 2 to 3 during testing — see §8.)

This is deliberate. The game is already configured well for smoothness on this hardware — frame limiter
disabled, VSync off — so there was nothing to gain. Inventing an `Engine.ini` or a `dxvk.conf` would have been
an unverifiable change with a real chance of making things worse, and the brief explicitly prefers a small,
stable result over speculative tuning.

### Engine- and Proton-level options considered, and why none was applied

| Option | Verdict | Reason |
|---|---|---|
| `Engine.ini` renderer tweaks (`r.*` CVars) | Not applied | The one packaged variant available (mod 4) forces bloom and vignette off, i.e. an art change. Hand-picking CVars would be authoring a tweak with no way for me to see the result. |
| `-dx12` / `-vulkan` launch flags | Not applied | The game already runs D3D12 through vkd3d-proton; the pipeline cache in the prefix (`Dungeons_PCD3D_SM6.upipelinecache`) shows DX12 is the active path. Forcing a different backend would be a large, unverifiable change. |
| `VKD3D_CONFIG` / `DXVK_` env overrides | Not applied | These trade correctness or memory for speed and are driver/version-specific. With no measured problem to fix, turning them on is risk without a target. |
| Feral GameMode | Not applied | Would need a system package install and a launch-wrapper change that persists outside the game folder. Out of scope for an in-game collection, and nothing observed suggests CPU governor is the bottleneck. |
| MangoHud / frame-time cap | Not applied | Measurement/monitoring tooling, not part of a mod collection; no evidence a cap is needed (the game is already uncapped). |
| Oodle / shader-cache warming | Not applied | The game warms its own pipeline cache on first run; stutter in the first minutes is expected and self-resolving. |

In short: every performance lever that is *safe* is already at its best setting, and every lever that is left is
speculative. The only real defect in this category was the cutscene clamp, and that is a mod, installed.

If you want the mod settings:
- **Blueprint Loader:** Settings → Mods. Has its own options (main-menu MODS button, an "Open Mods Key", system-menu
  button). Defaults are fine.
- **Actually Pause the Game:** Settings → Mods → *Actually Pause the Game*. "Pause Screen Only" is **on** by
  default; switch it off to also pause while the inventory, map or quests are open. Offline saves only.
- **Display Emeralds:** Settings → Mods → *Display Emeralds* → show emeralds / show echo shards.
- **Uncapped Cutscenes:** no settings; always active.

---

## 8. Performance observations

No benchmark was run, so no speed-up is claimed. What can be stated factually:

- The game's own limiter is already off (`FrameRateLimit=0`) and VSync is off, so there is no limiter to remove.
- The one *measurable* smoothness defect that a mod can fix is the 24 fps cutscene clamp, which drops the
  **entire game** (not just the cinematic) to 24 fps while a cutscene plays. That is what Uncapped Cutscenes
  addresses; it is installed.
- Scalability is currently **9 of 11 groups at 3, with only Shadow and Effects at 2** (resolution quality 100 %).
  During testing the game re-ran its own graphics auto-detect and raised Global Illumination, Reflection,
  Post-Processing and Foliage from 2 to 3 against the baseline backup. That is the game's doing, not this work —
  but note that restoring the backup (§9) would quietly drop those four back to 2.
- There is no trustworthy general-performance mod for this game on Linux. Anything claiming big FPS gains here
  is either a visual downgrade (No Cloud Shadows), experimental with documented shutdown bugs (MCD2 Graphics),
  or a native injection framework (Native Loader). The honest answer for this category is: *the game is
  well-behaved once the cutscene clamp is gone.*
- Shader-compilation stutter: the game builds `Dungeons_PCD3D_SM6.upipelinecache` in the prefix. The first
  minutes after a driver or game update stutter while it fills; this settles on its own. Nothing to install.

---

## 9. Backup and reversibility

Everything is additive. No base file was modified, so uninstalling is a folder delete and the game returns to
byte-identical stock.

**Backups** (`mcd2-vanilla-plus/backup/`):

| Item | Path |
|---|---|
| `GameUserSettings.ini` before any work | `backup/GameUserSettings.ini.20261201-194041.bak` |
| Saves snapshot (character, global, auth) | `backup/SaveGames.20261201-194041/` |
| Full game-directory inventory | `manifest/game-dir-tree.20261201-194041.tsv` |
| Prefix `Saved` inventory | `manifest/prefix-saved-tree.20261201-194041.tsv` |
| SHA-256 of every base game file | `manifest/base-game-files.20261201-194041.sha256` |
| SHA-256 of every installed mod file | `manifest/installed-mods.sha256` |
| Downloaded archives (re-install source) | `downloads/*.zip` |
| Rejected mod (archive + written reasoning) | `downloads/VisualClarity.zip`, `rejected/VisualClarity.md` |

**Files added to the game** — exactly these, nothing else:

```
Dungeons/Content/Paks/~mods/BlueprintLoader/     (3 container files + README)
Dungeons/Content/Paks/~mods/UncappedCutscenes/   (3 container files + README)
Dungeons/Content/Paks/~mods/PauseInMenus/        (3 container files + README)
Dungeons/Content/Paks/~mods/CurrencyHUD/         (3 container files + README)
```

**Full restore to stock (one command):**

```bash
rm -rf "/home/polar/.local/share/Steam/steamapps/common/Minecraft Dungeons II/Dungeons/Content/Paks/~mods"
```

**Restore the game's settings** (only needed if you want the exact pre-work config back):

```bash
cp "/home/polar/Applications/freebuff/st/mcd2-vanilla-plus/backup/GameUserSettings.ini.20261201-194041.bak" \
   "/home/polar/.local/share/Steam/steamapps/compatdata/1912410/pfx/drive_c/users/steamuser/AppData/Local/Dungeons2/Saved/Config/Windows/GameUserSettings.ini"
```

**Restore saves** (only if something ever goes wrong with them — they were not modified by this work):

```bash
cp -a "/home/polar/Applications/freebuff/st/mcd2-vanilla-plus/backup/SaveGames.20261201-194041/." \
      "/home/polar/.local/share/Steam/steamapps/compatdata/1912410/pfx/drive_c/users/steamuser/AppData/Local/Dungeons2/Saved/SaveGames/"
```

**Verify the base game is still pristine at any time:**

```bash
cd "/home/polar/.local/share/Steam/steamapps/common/Minecraft Dungeons II" \
  && sha256sum -c "/home/polar/Applications/freebuff/st/mcd2-vanilla-plus/manifest/base-game-files.20261201-194041.sha256"
```

**Removing one mod only:** delete its folder inside `~mods`. Anything **other than Blueprint Loader** can be removed
on its own without affecting the rest; the other three all depend on the loader, so remove it last (or not at all).

**Game updates:** a Steam update may leave `~mods` alone but can invalidate mods compiled against the old build.
If the game misbehaves after a patch, delete `~mods` first and confirm stock behaviour before reinstalling.

---

## 10. Known limitations and remaining issues

1. **Cutscene fix installed, effect unconfirmed** — one cinematic closes this; see §3 for exactly what to look at.
2. **Uncapped Cutscenes predates game 1.2.2.0.** The loader was updated on the day of the update; this mod was
   not. It is the most likely thing to break after a future patch. If cutscenes revert to judder, that is the
   mod, not the game.
3. **Visual Clarity is out.** If you want its sharper output, use the game's own video settings; there is no
   equally safe mod alternative right now.
4. **No audio mod installed.** There is no audio mod in this ecosystem that clears the trust bar. The only one
   tagged Audio (`IntroVolume`) is a native injection mod flagged by Nexus's scanner with zero endorsements.
5. **No performance mod beyond the cutscene fix,** because none exists that isn't a visual downgrade or an
   experimental injection.
6. **Online play:** none of the four mods writes game state or talks to a server, and Display Emeralds only reads
   your own numbers. Even so, Mojang publishes no stance on modding, so treat online play with mods as
   officially unknown. Turning the collection off for online sessions costs nothing.
7. **Crash attribution is not fully closed.** Two crashes occurred today, both with mods installed. One coincides
   with enabling Visual Clarity (now removed); one was the `-log` launch and never reproduced. The final four-mod
   set ran a clean 64 s session — meaningful, but not proof of hours-long stability.
8. **A stray file that was there at baseline is now gone.** At baseline `Dungeons/Binaries/Win64/` contained a
   62,123-byte high-entropy file named `Dungeons-Win64-Shipping.exe:1` — a Windows alternate-data-stream style name,
   timestamped with a play session, not part of the depot. **It is no longer present**; the folder's mtime shows it
   went during today's launches. I did not delete it, no Steam "verify integrity" was run, and I cannot say which
   process removed it. Nothing else in that folder changed and `Dungeons-Win64-Shipping.exe` still matches its
   baseline hash, so this is a curiosity, not a problem.

---

## 11. Summary

Minecraft Dungeons II now carries four mods intended to make it a smoother, more legible version of itself and
nothing else: the cutscene frame-rate clamp removed, a pause menu that actually pauses, and your emeralds visible
without opening the inventory. 1.76 MB of blueprint content, one dependency, zero base files touched, zero
gameplay rebalance, one command back to byte-identical stock.

What is proven, and what is not. The loader runs and enumerates the installed set; the game launches and stays
stable with it installed; the base game is byte-identical to before. What is **not** proven is the visible effect
of the three behaviour mods. That needs two minutes of real play, and §3 says exactly what to look at.

Everything larger was considered and rejected on the record, including a visual mod that was installed, crashed,
diagnosed and removed rather than papered over.
