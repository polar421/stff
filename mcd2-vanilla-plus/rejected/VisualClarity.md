REMOVED FROM THE COLLECTION
===========================

Visual Clarity 1.4.1 — Nexus mod 99, by offmama
Archive: ../downloads/VisualClarity.zip   (SHA-256 in ../downloads/SHA256SUMS.txt)

WHY IT IS NOT INSTALLED
-----------------------
Enabling its options in Settings > Video crashed Minecraft Dungeons II with:

    Unhandled Exception: EXCEPTION_ACCESS_VIOLATION reading address 0x0000000000000020

reached after ~57 s of uptime. No SaveGames/VisualClarity.sav was ever written, so the
crash landed before its settings could persist.

Corroborating context:
  * The mod's own 1.4.1 changelog exists solely to fix a very similar load-time crash
    against Blueprint Loader 2.5 — "ObjectSerializationError / serial size mismatch".
  * Its page carries 2 open bug reports.
  * Its non-default options are a real performance cost by the author's own figures
    (~-30% FPS at 100% render resolution, ~-36% with TSR), against a game that renders
    below native resolution by default.

None of this was isolated experimentally — the settings sit behind in-game menus an
external process cannot drive. The attribution rests on the crash timing, the reporter's
account, and the mod's history.

TO PUT IT BACK (if you want to experiment)
------------------------------------------
    cd "/home/polar/.local/share/Steam/steamapps/common/Minecraft Dungeons II/Dungeons/Content/Paks"
    unzip -o "/home/polar/Applications/freebuff/st/mcd2-vanilla-plus/downloads/VisualClarity.zip" -d "~mods"

That yields Paks/~mods/VisualClarity/ with both pak sets. Relaunch, then open
Settings > Video > VISUAL CLARITY. Change ONE option at a time and save between, so that
if it crashes again you know which option did it.

TO REMOVE IT AGAIN
------------------
    rm -rf "/home/polar/.local/share/Steam/steamapps/common/Minecraft Dungeons II/Dungeons/Content/Paks/~mods/VisualClarity"

Full reasoning: ../REPORT.md section 4.
