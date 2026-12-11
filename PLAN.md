# YardsToKm plan

Goal: take the addon from a Classic Era beta to a stable 1.0 that works on Classic Era and WoW Forever, is cheap to run, and is safe in combat.

Priority (decided 2026-11-06): WoW Forever comes first. In-game checks happen on Forever; Classic Era only needs a check when a change is Classic-specific.

## 1. WoW Forever compatibility

Forever (launched 2026-11-04, client 1.60.1) uses the Mainline (Midnight-era) UI with interface `16001`, TOC suffix `_Forever`/`_Camelot`, and Midnight secret values. Install folder at launch: `_forever_` (seen on the maintainer's install, enUS client).

- [x] **Multi-client TOC:** declare `## Interface: 11509, 16001` so one package loads on Classic Era and Forever (2026-11-05)
- [x] **Secret-value guards:** skip FontStrings whose text is a secret value instead of erroring (2026-11-05)
- [x] **Forbidden-frame guards:** skip forbidden frames while scanning (2026-11-05)
- [x] **Mainline spell tooltips:** hook `TooltipDataProcessor` when `OnTooltipSetSpell` doesn't exist (2026-11-05)
- [x] **Docs and packaging:** README/CONTRIBUTING mention Forever; regression tests cover the guards (2026-11-05)
- [x] **Commit on a branch:** committed and pushed `forever-support`; merged via PR #1 (2026-11-05)
- [x] **In-game check on Forever:** load with the two-value Interface line, spell tooltips, settings panel, `/reload`, `/console scriptErrors 1` (2026-11-05, reported working by maintainer)
- [x] **Combat check on Forever:** cast and hover spells in combat; watch for Lua errors, "blocked action" or taint messages (2026-11-05, reported working by maintainer)
- [x] **Confirm install folder:** Forever installs to `_forever_`; README updated (2026-11-05)
- [x] **Regression check on Classic Era:** confirm nothing changed on 1.15.9 (tooltips, settings, on/off) (2026-11-05, reported working by maintainer)

## 2. Stable 1.0.0 (decided 2026-11-05)

Decision: skip a beta.3 release and go straight to 1.0.0. The first beta (8 downloads of the beta.2 file) had no problem reports, and Forever, combat and Classic Era were checked in-game by the maintainer. 1.0 covers reliability work that needs no new in-game testing; new conversion features wait for 1.1.

- [x] **Client-neutral ZIP:** drop `-classic` from the package and CI artifact names (2026-11-05)
- [x] **Skip cheap misses:** bail out before pattern work when text has no digit or no `y`/`Y` (2026-11-05)
- [x] **Slash status and shortcuts:** `/ytk` prints current settings; add `/ytk km|auto|precise|compact` (2026-11-05)
- [x] **Formatting and settings tests:** unit modes, precisions, 1,000 m threshold, separators, dashes, markup skips, saved-variable defaults (2026-11-05)
- [x] **Lint in CI:** `luacheck` with a WoW globals config; 0 warnings on PR #1 (2026-11-05)
- [x] **Local test runner:** `scripts/test.sh` runs syntax checks and every `tests/*.lua` (2026-11-05)
- [x] **Stable docs:** remove beta wording from README, add a CHANGELOG (2026-11-05)
- [x] **Quick in-game check of 1.0.0:** `/ytk`, `/ytk km`, `/ytk precise` on both clients (maintainer)
- [x] **Version 1.0.0:** set `## Version: 1.0.0` in the TOC (2026-11-05)
- [x] **Pull request:** opened [#1](https://github.com/jlblancolb/yards-to-km/pull/1) as `jlblancolb` (2026-11-05); merged to `main` as `b782f3a` (2026-11-05)
- [x] **Connect CurseForge source:** GitHub source, tagged commits only; push webhook added and pinged OK (2026-11-05)
- [x] **Tag and publish:** published [v1.0.0](https://github.com/jlblancolb/yards-to-km/releases/tag/v1.0.0) at `b782f3a` (2026-11-05); `YardsToKm-1.0.0.zip` attached and checked (2026-11-05)
- [x] **CurseForge release:** v1.0.0 approved as Release with 1.60.1 + 1.15.9 (2026-11-07, seen in the CurseForge file list)
- [x] **Archive beta files:** archived both beta.2 files on CurseForge, the auto-built `v0.1.0-beta.2` duplicate and the original `YardsToKm-0.1.0-beta.2-classic.zip`; only Release files remain (2026-11-07, maintainer)

## 3. 1.1: conversion quality

Released as [v1.1.0](https://github.com/jlblancolb/yards-to-km/releases/tag/v1.1.0) via PR #3 (2026-11-05).

- [x] **In-game check of 1.1 options:** settings panel layout, Display and Decimal separator on both clients (2026-11-05, maintainer)
- [x] **Release 1.1.0:** merged, tagged, ZIP attached and checked; CurseForge webhook delivered OK (2026-11-05)
- [x] **CurseForge 1.1.0 file:** live as Release, `YardsToKm-v1.1.0.zip` (2026-11-05)

- [x] **Show both units:** `Display` option, `30 yd (27 m)` (2026-11-05)
- [x] **Decimal separator:** `Decimal separator` option, `0,5 km`; manual, not from locale, since many European players run enUS (2026-11-05)
- [x] **Edge cases:** ranges written with `to` (`8 to 35 yards`) (2026-11-05)
- [x] **Localized clients:** decided English only, by design (2026-11-05)
  Non-English clients already label the same numbers as meters (deDE "35 Meter" = enUS "35 yd"; ru м, ko 미터; zh 码/碼 means yard, so Chinese is left out of the README claim), so those players already see metric labels. Converting them would contradict their guides and guildmates, and WoW's unit doesn't match real-world size anyway. Based on player reports, not official Blizzard docs. Sources: eu.forums.blizzard.com/en/wow/t/change-yards-to-meters/202159, curseforge.com/wow/addons/nameplate-distance
- [x] **README note:** Compatibility section says why only English clients are converted (2026-11-06, in #4)
- [ ] **Coverage outside tooltips:** quest text, map pins, nameplate/raid range text, TomTom-style waypoint arrows
  Waiting on examples from the maintainer while playing: screenshot or exact text plus where it appeared (quests, map, Questie, RXPGuides, nameplates, raid frames).

## 3a. 1.1.1: settings fixes

Found on Forever 2026-11-06: Display and Decimal separator buttons blank, enable checkbox invisible.

- [x] **Defaults after saved variables:** apply option defaults on `ADDON_LOADED`; a 1.0 save lacked `display`/`decimal`, so labels errored and stayed blank. Test now loads saved variables in WoW's order (2026-11-06)
- [x] **Visible checkbox:** use `UICheckButtonTemplate` for the enable toggle (2026-11-06)
- [x] **In-game check:** Forever OK with the existing 1.0 save: checkbox shown, all four buttons labelled, toggles work (2026-11-06, maintainer). Classic Era skipped, maintainer expects it fine
- [x] **Release 1.1.1:** [#4](https://github.com/jlblancolb/yards-to-km/pull/4) merged as `8f598d3`; [v1.1.1](https://github.com/jlblancolb/yards-to-km/releases/tag/v1.1.1) published, ZIP attached and checked; CurseForge webhook delivered 200 (2026-11-06)
- [x] **CurseForge 1.1.1 file:** superseded by 1.2.0 the same day (2026-11-06)

## 4. Next: settings and UX

- [x] **Native settings controls:** vertical-layout page with a checkbox and four dropdowns on Forever; canvas page kept for Classic Era (`WOW_PROJECT_CLASSIC`), missing API, or a native error (printed in chat). Built on `native-settings` with `tests/settings.lua`; Lua 5.1 + luacheck pass. Checked in-game on Forever (2026-11-07, maintainer)
- [x] **Restricted-frame error:** Forever's `AurasNext` cooldown frames aren't `IsForbidden` but error on `IsObjectType` (YardsToKm.lua:229, seen 2026-11-07); type checks and `GetRegions` now go through `pcall`, regression test in `tests/mainline.lua`, no error after `/reload` on Forever (2026-11-07, maintainer)
- [x] **Addon compartment:** minimap addon-menu entry on Forever; left-click opens settings (deferred in combat), right-click toggles, tooltip shows state; settings page renamed to "Yards to Kilometers". Checked in-game on Forever (2026-11-06, maintainer)
- [x] **Release 1.2.0:** [#5](https://github.com/jlblancolb/yards-to-km/pull/5) merged as `b3c6c03`; [v1.2.0](https://github.com/jlblancolb/yards-to-km/releases/tag/v1.2.0) published, ZIP attached and checked; CurseForge webhook delivered 200 (2026-11-06)
- [x] **CurseForge 1.2.0 file:** live as Release, `YardsToKm-v1.2.0.zip`, game version 1.60.1 (2026-11-06, maintainer)
- [x] **Release 1.3.0:** [#6](https://github.com/jlblancolb/yards-to-km/pull/6) merged as `1dbcea6`; [v1.3.0](https://github.com/jlblancolb/yards-to-km/releases/tag/v1.3.0) published, ZIP attached and checked; CurseForge webhook delivered 200 (2026-11-07)
- [x] **Cooldown tooltip flicker:** on Forever, a spell tooltip showed "33 yd range" unconverted while casting with a cooldown counting down (screenshot 2026-11-08); the button re-sets the tooltip every ~0.2 s, bypassing hooks, and the 0.1 s poll lagged. Now hooks tooltip setters (`SetAction`, `SetSpellByID`, …) and checks every frame; regression test in `tests/tooltip.lua`. Checked in-game on Forever (2026-11-14, maintainer, with 1.3.1 copied to `_forever_` and `_classic_era_` on E:; the earlier "looks fine" was still on 1.3.0)
- [x] **Scan time limit:** `script ran too long` in `ScanFrames` on Forever (1.3.0, 2026-11-14, a `Widgets.lua` addon with many buttons); the scan now stops after 4 ms and resumes next frame, test in `tests/scan.lua` (2026-11-14). Checked in-game on Forever (2026-11-14, maintainer, with 1.3.1 copied to `_forever_` and `_classic_era_` on E:; the earlier "looks fine" was still on 1.3.0)
- [x] **Release 1.3.1:** flicker + scan fixes and `/ytk debug`; [#7](https://github.com/jlblancolb/yards-to-km/pull/7) merged as `cc7e8e8`; [v1.3.1](https://github.com/jlblancolb/yards-to-km/releases/tag/v1.3.1) published, ZIP attached and checked; CurseForge webhook delivered 200 (2026-11-14)
- [x] **CurseForge 1.3.1 file:** live as Release with 1.60.1 + 1.15.9, seen in the public listing (2026-12-11)
- [x] **CurseForge 1.3.0 file:** live as Release with 1.60.1 + 1.15.9, seen in the public listing (2026-12-11)
- [ ] **CurseForge project name:** listing says "Yards to Kilometer"; the addon calls itself "Yards to Kilometers". Rename the project on CurseForge if unintended (maintainer)

## 5. Later: performance and safety

Frame OnUpdate scripts only run while a tooltip is shown, so polling already stops when it's hidden. Act on the rest only if players report lag or taint. The scan is time-sliced since 1.3.1 (4 ms per game frame).

- [~] **Measure:** profile CPU and memory with many addons loaded (`C_AddOnProfiler` on Mainline)
  2026-11-07 on Forever (1.3.0 branch): 30,953 KB reported. Scan and tooltip refresh no longer build a table/closure per frame; after GC 4,210 KB on the old code, 3,636 KB after `/reload` with the fix; about 27 MB was uncollected scan garbage. Fix shipped in 1.3.0; 4,144 KB after GC 15 min later, levels off ~4.2 MB (2026-11-07)
- [x] **Cheaper rescans:** maintainer's Numy Addon Profiler (Forever, 30 s, 2026-12-09) had YardsToKm 3rd: 15.5% of addon time, 110 frames over 1 ms, avg 0.131 ms, all from the 10 s full rescan. Rescans now skip frames whose `GetNumRegions` is unchanged (regions are never destroyed); failed reads are retried; `/ytk scan` still forces a full pass; tests in `tests/scan.lua` (2026-12-09)
- [x] **Release 1.3.2:** [#8](https://github.com/jlblancolb/yards-to-km/pull/8) merged as `b2183de`; [v1.3.2](https://github.com/jlblancolb/yards-to-km/releases/tag/v1.3.2) published, `YardsToKm-1.3.2.zip` attached by CI; CurseForge webhook delivered 200 (2026-12-09). Installed to `_forever_` and `_classic_era_`
- [x] **CurseForge 1.3.2 file:** live as Release with 1.60.1 + 1.15.9, seen in the public listing (2026-12-11)
- [x] **Re-measure (2026-12-09, Forever, 30 s, Numy):** 1.3.1 → 1.3.2: total 439 → 181 ms, avg 0.131 → 0.072 ms, 15.5% → 7.6% of addon time, frames over 1 ms 110 → 45, none over 5 ms, peak ~4 ms. The rest is the walk over every frame (one `GetNumRegions` each) plus tooltip polling. Next step if ever needed: walk only frames created since the last pass (`EnumerateFrames` from the last one) with a rare full pass
- [ ] **Combat queue:** defer non-tooltip rewrites until `PLAYER_REGEN_ENABLED` if taint shows up
- [ ] **Tooltips-only option:** advanced setting for players who want zero risk
- [x] **Package and forms match the other addons:** `PLAN.md` and `media` left out of the CurseForge package; current version in the bug form example (2026-12-11)
- [ ] **Other storefronts:** Wago Addons and WoWInterface uploads
- [x] **Update CI actions:** `actions/checkout` v7.0.1 and `actions/upload-artifact` v7.0.2 on Node.js 24, merged in [#2](https://github.com/jlblancolb/yards-to-km/pull/2) (2026-11-05)
