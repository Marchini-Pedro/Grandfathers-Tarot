# Results log (split from doc 06 on 2026-10-04)

The dated results of every change, oldest first. The open issues, the test matrix and the risks stay in [06-verification-and-open-issues.md](06-verification-and-open-issues.md).

- 2026-10-03 (branch `feature/heresy-card-and-ui-pass`, nine commits from `main` at `6d5756d`): exact custom health under Havoc, card-coloured pages, tighter chips and six enemy rows, "Deck presets", `/rw_test_close`, HERESY, 100 cards, the last-card window and the Deck cooldown row. Offline only: all five scripts pass on Lua 5.5 and LuaJIT 2.1 (32 compiled files; logic zero failures; editor 751, entry 47, HUD 217 checks); `check_docs.py` under 100 KB. Not played: matrix rows 114-121. Dead ends and lessons are in `07`.
(Append dated entries: what was tested, result, fixes.)

- 2026-10-03, PR #3 merge synchronization: merge `origin/main` at `44e536f` into PR #4, keeping completed audit/remediation checklist, history and index links across the three documentation conflicts. Runtime/descriptor/tools are unchanged from `5eacc3e`; no conflict markers or unresolved paths remain. All six checks pass on both runtimes: 30 compilation inputs and 1,746 assertions each. Markdown size/link and Git whitespace checks pass. New diagnostics are separate under `.git/audit/2026-10-03-pr4-sync/`; historical evidence is preserved. Native acceptance remains pending.

- 2026-10-03, remediation batch 6 and final review: clear all tuning/protocol owners at retirement, guard captured callbacks/delayed hooks/executors, attach late/replaced event managers, and prevent failed snapshots from requeueing after synchronous teardown. Skip malformed host candidates within the existing five-card bound; test partial shared capacity. All six checks pass on both runtimes: 30 compilation inputs, logic 828, editor 694, entry 45, HUD 179 (1,746 assertions each). All seven original and ten new mutations fail intended behavioral assertions with no harness errors. Twenty supported-max samples (five per VM/mode) stay at 16 jobs / 8,000 entries and reset to zero; tracing-off collected floors return near baseline. Exact scripts/controls/results are in [remediation validation](audits/2026-10-03/remediation-validation.md). Authorized runtime/test paths are the only non-Markdown changes; saved configuration, load order and read-only installed/source references retain baseline hashes/state. Native acceptance remains pending.

- 2026-10-03, remediation batch 5 (F06): track up to 16 Realms peers and fan out sizes using direct sends, aggregating availability failures into the existing retry queue and skipping unsupported RPCs. Coalesce pending ids at admission, retain failed late-join snapshots, and detach the outbox before synchronous sends. Primary installed ModNetwork + real Protocol/Tuning injection confirms a recovered recipient receives size 180 after rejection. All six checks pass on both runtimes: logic 822, total 1,735 assertions. Native delivery/rejection frequency remains unverified; good peers may receive idempotent duplicates.

- 2026-10-03, remediation batch 4 (F07): validate all nine imported numeric fields before rounding/clamping. Correctly checksummed NaN, infinity and overflow strings reject both full presets and individual cards without settings writes; huge finite values still clamp/round-trip. Legacy absent/empty threat remains zero. All six checks pass on both runtimes: logic 811, total 1,724 assertions. Native import UI remains pending.

- 2026-10-03, remediation batch 3 (F04): enforce 64 jobs / 8,000 pending globally before admission and repeat construction. New waves are rejected atomically when they cannot fit; repeat ticks use available room or skip overdue ticks when full. Throttle timed-wave failure warnings to one per five seconds. The real 32-card fixture stays bounded for 10,000 updates; repeat-only jobs cannot evade the job cap, and progress/unload remain correct. All six checks pass on both runtimes: entry 40, total 1,677 assertions. Limits are an explicit initial policy; native cost/tuning remains pending.

- 2026-10-03, remediation batch 2 (F02/F03/F05): separate job cancellation from full reset, freeze real executor clocks on pause, maintain/prune living units while stopped, and cancel disabled work. Disable suspends native hooks/tuning; host explicitly starts after re-enable and clients reset/re-handshake. Real entry/director/executor/tuning checks cover combined alive cap, equal-value recompute, 200-second pause, disable/enable and pending-work unload. All six checks pass on both runtimes: entry 35, total 1,672 assertions. Native acceptance remains pending.

- 2026-10-03, remediation batch 1 (F01): release original-manager event subscriptions at unload; protect captured objective/update callbacks and tolerate missing manager. Entry regression checks 100 generations, replaced/missing manager and double unload. All six checks pass on both runtimes: entry 22, total 1,659 assertions. Native reload remains pending; see the remediation log.

- 2026-10-03, final audit-document review: corrected descriptor line count, specified the rounded MiB precision of `/rw_status`, and distinguished injected SessionControl rejection from unverified native packet loss. Runtime/test/configuration scope remains unchanged. The user subsequently authorized systematic remediation on a new branch; the dated report remains the frozen pre-fix evidence.
- 2026-10-03, adversarial audit: [report](audits/2026-10-03/report.md). Target `8c81c1bbfb6107788dafa98f56c6194dcaa80421`; all six checks pass, 30 compiled inputs and 1,655 assertions on each Lua runtime. Five of seven isolated mutations detect the intended behavioral regressions; retired-tuning and unload-reset variants survive. Seven findings reproduced; no production fixes applied. L1–L8 have results or explicit limits; Lua retention and normal-JIT timing use separate controls. 27 real-widget previews inspected across 1080p/1440p/4K. Native rendering, multiplayer and eight-hour/ten-mission soak remain pending. Reference/runtime/test/configuration hash integrity verified; only Markdown changed.

- 2026-09-28: Audit complete, docs written.
- 2026-09-28: Implementation written (all files in `docs/05`). Static: all 14 Lua files compile under Lua 5.5 (lupa). Offline logic tests pass (34 checks): recipe parser (aliases, caps 24/breed and 60 total, errors), pool normalisation to 100 with custom slots, vote tally (change vote, wrong ballot, ties), director state machine in random and vote modes (countdown, voting window, winner fires the 2-vote option, no-vote skip, new cycle after incoming, hub does nothing), client rendering of a synced state, version-mismatch disable, and a 20,000-roll simulation within 0.3 percentage points of the configured chances. **NOT tested in the game**: spawning, position search, budget hooks, Realms RPC delivery, HUD rendering, keybinds. Test matrix above is still "not run".
- 2026-09-28 (first in-game launch, log `console-2026-09-28-22.51.21-*.log` in `%APPDATA%\Fatshark\MicrosoftStore\Darktide\console_logs`): mod loaded (`Init DMF mod 'RealmsWaves'`), all 4 hooks installed (PacingManager.add_aggroed_minion, MinionSpawnManager.num_spawned_minions / total_allocated_num_enemies / unregister_unit). 74 errors `(localize) "%": invalid option '%' to 'format'`: DMF runs every localized string through `string.format`, so a literal `%` in a localization string is an error (a lone `%` unit label, plus `100%)` in a group title and `(%)` in HUD labels). Fixed by using the word "percent". Lesson: never put a bare `%` in DMF localization text (use `%%` only in strings that are always formatted with args, like the HUD lines). The one stack traceback in that log is a game backend promise error, unrelated to the mod.
- 2026-09-28 (user feedback after testing, changes in 1.1.0): (a) HUD percentages showed `52.100000000000001%` -> now formatted with `%.1f`; (b) minimum interval 30 s -> 5 s; (c) the options-menu numeric widget showed `<unit_percent>` because that localization key was broken by the `%` bug -> the per-wave sliders were removed from the options menu anyway; (d) custom waves had options but no interface -> wave editor built; (e) panel not movable in `custom_hud` -> real-sized node. Verified offline only: `logic_test.py` 52/52, `editor_test.py` 45/45, `check_lua.py` 18 files. Still needs in-game verification (matrix rows 10-16).
- 2026-09-28: discovered the user has purged RealmsEvent and TwitchVersus from `mods\` (only empty Vortex marker folders remain). Their files are still in Vortex staging at `%APPDATA%\Vortex\warhammer40kdarktide\mods\<mod folder>\mods\<mod>\...` (e.g. `RealmsEvent 1338 1.1.0 ...\mods\RealmsEvent\scripts\mods\RealmsEvent\v2\view\`). Read them there if a future task needs them; do not restore them into `mods\`.
- 2026-09-29 (user report, changes in 1.5.4): (a) `/rw_test twins` in the solo Psykhanium printed "queued" but nothing spawned. Root cause from code reading (no log yet): no main path there, so `Positions.candidates` fails every tick with "main path not ready" and the only trace was a debug log line. Fixed with the test-only ring fallback plus visible failure reasons; (b) enemy picker auto-opens the search when typing; (c) new stay/back toggle in the picker. Verified offline only: `check_lua.py` 18 files, `logic_test.py` 0 failures (new psykhanium/uses_ring checks), `editor_test.py` 151/151, `entry_test.py` 9/9. NOT verified in game: matrix rows 42-45. Risk to watch: the real text-input widget must read the first typed character in the same frame the box opens (a fill-in fallback covers it next frame; if a character is doubled or lost, look at `_auto_search`/`_finish_auto_search`).
- 2026-09-29 (user report, 1.5.5): twins spawned by the mod had no void shield. Found by reading the game source (not a log): `twin_captain_one` toughness template starts depleted and the game re-arms it with `optional_init_toughness` at spawn; our direct `spawn_minion` call omitted it. Fixed generically for any `start_depleted` template. Offline tests only (`logic_test.py` 0 failures incl. new twins checks, editor 151, entry 9); in-game check pending (matrix row 46).
- 2026-09-29 (user question, 1.5.6): "Rotten" modifier for units that can have it, and would it work on a map without it. Answered from the source (docs/03, "Rotten Armor"): buff yes, model swap no, particles unverified. Implemented as a buff-only modifier restricted to Scab Mauler, Scab Rager and Crusher. Offline only (logic 0 failures with new rotten checks, editor 151, entry 9); in-game check pending (matrix row 47, watch the console for missing-resource errors).
- 2026-09-29 (user report, 1.5.7): chat error `[update] failed ... attempt to index global 'FixedFrame'` after a modifier wave (Rotten Armor). Cause: missing `require` in `spawn/execute.lua` (used since modifiers were added in 1.2.0, hidden by a test stub that defined a global). Fixed and the stub changed so the test fails without the require. Offline: all four scripts pass. In-game re-check: run any `[modifier]` wave and confirm no chat error.
- 2026-09-29 (user screenshot, 1.5.8): Rotten Armor's Mods-screen description was five lines and overlapped the next row. Shortened and added a length test (<= 138 chars). Offline only; the row layout itself is unchanged (two-line rows), re-check visually in game.
- 2026-09-29 (user request, 1.6.0): presets (5 named slots) and import/export of wave setups. Design decisions: a preset = the whole setup (only changed waves stored), load = reset everything then write (never a mix) with a one-step undo, text format with a check field so damaged pastes are refused. Offline only: `check_lua.py` 19 files, `logic_test.py` 0 failures (19 new preset checks), `editor_test.py` 183/183 (30 new), `entry_test.py` 9/9. NOT verified in game: matrix rows 48-50 (layout, Clipboard API, long text in the input box).
- 2026-09-30 (user report, 1.6.1): after opening a wave, Back went to the presets page. Diagnosed by reading the code (click-through between overlapping Back and Presets buttons in the same frame), not from a log. Fixed by moving the Presets button; geometry test added (fails on the old layout). Offline: logic 0 failures, editor 184/184, entry 9/9. In-game re-check: open a wave, press Back, you must land on the wave list.
- 2026-09-30 (user request, 1.6.2): performance review of RealmsWaves after a Mod Performance Monitor screenshot (0.066 ms/frame, 8 calls). Read `director.lua`, `execute.lua`, `positions.lua`, `budget_bypass.lua`, `votes.lua` and the HUD element; nothing heavy while idle. Removed two per-frame allocations (`Votes.counts` scratch table, HUD change signature without string building). Known remaining risk, not changed: above the heap guard (800 MB default) `over_heap_guard` runs `collectgarbage("collect")` at most every 15 s, a full GC of a large heap can hitch. Offline only: check_lua 19 files, logic 0 failures, editor 184/184, entry 9/9. Not verified in game.
- 2026-09-30 (user screenshots, 1.6.2): options menu rows wrapped (long titles, units "enemies"/"percent"/"options"). Shortened and added length tests (titles <= 27, units <= 3 characters; limits estimated from the screenshots). Offline only; re-check the options page in game.
- 2026-09-30 (user request, 1.7.0): enemy name colours (Spidey Sense sync), click-a-row hint, percent-in-vote toggle, Delete/Create/Reset instead of Edit, timing screen with a random/fixed wave timer. Spidey Sense's colour settings were read from its source (`mods\Spidey Sense\...\core\Colours.lua`, `Spidey Sense_data.lua`: setting ids `<type>_front_colour`, values `Color.list` names). Offline only (logic 0 failures, editor 219/219, entry 9/9); in game: matrix rows 51-54. Still to do from the same request: per-wave spawn distances, sharing single waves, all-players wave pool (host + clients), see the next entries.
- 2026-09-30 (user request, 1.8.0): per-wave minimum/maximum spawn distance with the options as fallback. Offline: logic 0 failures (17 new), editor 230/230, entry 9/9. In game: matrix row 55.
- 2026-09-30 (user request, 1.9.0): sharing individual waves (RWW1 text, Share wave / Import wave). Offline: logic 0 failures (15 new), editor 243/243. In game: matrix row 56.
- 2026-09-30 (user question + request, 1.10.0): "a toggle for waves of host AND clients used when rolling chances, would that be possible?" Yes: implemented as a host option with a client -> host RPC (`rw_waves`). Offline only (logic 0 failures incl. 24 new, editor 243/243, entry 9/9); never run with two players, matrix row 57. Open risks: Realms delivery of a ~10 KB argument; a client that never closes the editor sends only at the handshake; waves a client enables later through console commands (`/rw_custom`) are not re-sent until the editor closes or the mission restarts.
- 2026-09-30 (user question, no code): enemy images like Vermintide 2's Twitch mode. Searched the 1.13.0 source (`scripts\settings\minion_loot\expedition_minion_loot_settings.lua`): only 7 portrait materials exist, `content/ui/materials/icons/portraits/minion_portraits/{scab_trapper,mutant,chaos_spawn,chaos_ogryn_houndmaster,beast_of_nurgle,chaos_hound,bomber}_portrait` (used by the Expeditions loot UI), plus NPC portraits for named enemies `content/ui/textures/icons/npc_portraits/enemies/{wolfer_a,officer_01,officer_02}` (dialogue speakers), no portrait set for crusher, mauler, rager, bulwark, twins, poxwalkers, etc. Whether those materials are loaded outside the Expeditions UI is unknown (a missing material in a UI texture pass can error or draw nothing). Not implemented; coloured names (1.7.0) cover the "recognise at a glance" need for now.
- 2026-09-30 (user request, 1.11.0): per-wave fixed timer ("always triggers every X seconds, independently of the other waves, ignoring the chance"). Design decisions: timer lives on the wave (`ev_<key>`), timed waves leave the draw, own clocks in the director, clocks run only with a living player, not forwarded by "everyone's waves". Offline: logic 0 failures (28 new), editor 258/258, entry 9/9. Not run in game: matrix row 58.
- 2026-10-01 (user request, 1.12.0): editor corner buttons + help tooltip, time-between-waves steppers, delete any wave + Restore defaults, blank preset loading, /rw_stop /rw_pause /rw_next, anti-snowballing, the per-enemy palette without Spidey Sense, modifier colours from Improved Havoc Tags (read from `mods\ImprovedHavocTags\...\ImprovedHavocTags_data.lua`), tighter steppers. Death event found in the source: `PlayerDeath.die` triggers `event_player_died` (`utilities/player_death.lua:45`). Offline: logic 0 failures, editor 289/289, entry 13/13; matrix rows 59-64 not run in game. Lesson (again): a PowerShell `@( @(a,b) )` with ONE inner array flattens to a string and `.Replace(char, char)` then mangled a whole file (restored from git); use `,@(...)` or the Edit tool.
- 2026-10-01 (user question, no code): could waves use duplicated breed entries with other colour/health/damage ("Nurgle's Rage" poxwalker, black "Murmur" crushers) so normal enemies stay untouched? Read `network_lookup.lua`, the havoc buff templates, the minion unit templates and the havoc colour settings. Result: no new breeds or buffs (`NetworkLookup` lists are built from sorted keys, a new key renumbers the rest and breaks guests); a variant is a recipe on an existing breed (game modifiers + `optional_health_modifier` + optional per-peer `stimmed_color` tint). Written up in docs/03 "Enemy variants without new breeds". Not tested in game: whether `stimmed_color` can reach black, damage through `stat_buffs`, syncing a custom tint to peers.
- 2026-10-01 (user screenshots/requests, 1.13.0): easier random groups (picker mode), coloured random groups, colours lost on cut text, twins renamed (which twin is melee read from the breed files), cooldown column, blue gunners. Offline: logic 0 failures, editor 310/310, entry 13/13; in game: matrix row 65.
- 2026-10-01 (2.0.0 step 0, UI primitive feasibility, read from `Darktide-Source-Code`, nothing run in game): (a) **Rotated shapes**: `UIPasses.rotated_texture` and `rotated_slug_icon` exist (`managers/ui/ui_passes.lua:440-540`, style `angle` in radians and `pivot`), so the threat diamonds are a rotated square (`content/ui/materials/backgrounds/default_square`, already used by the editor rows, tinted by `style.color`). A rect pass cannot rotate. (b) **Suit icons**: no stock icon with the shape of an eye (the only eye is `icons/item_types/eye_color`, a character-appearance icon), half moon, flame, drop, dot cluster or four-point star was found; the stock icon materials seen are skulls, `generic/danger`, `generic/havoc`, the Havoc mutator icons (`icons/circumstances/havoc/*`) and talent/buff icons, none of them verifiable by shape from the source and none known to be loaded in the HUD package. Proposed fallback: draw each suit mark from `default_square` primitives (eye = diamond with a pupil, moon = square with a shifted dark square, flame = stacked diamonds, drop = tall diamond, cluster = four small squares, star = plus of two thin rectangles over a diamond), a text/letter fallback is possible but the fonts (`proxima_nova_bold`, `itc_novarese_medium`, `machine_medium`) have no symbol glyphs that can be relied on. (c) **Dots**: no plain circle texture was found for the HUD (`hud/crosshairs/center_dot` is a crosshair dot, whose tint support is unverified), so dots are small squares or rotated squares. (d) **Gradients/glow**: `materials/gradients/gradient_vertical` and `gradient_horizontal` and `frames/frame_glow_01` exist (used by stock views) for glows and fades; there are no radial gradients, so rot blotches are growing dark squares (rotated squares), drips thin rectangles and flies tiny squares moved per frame on the winner card only. (e) **Text**: alpha of `text_color[1]` can be set per frame (the editor already recolours rows that way); a letter-by-letter reveal is done by cutting the string (no per-letter fade). (f) **Fonts**: no Cinzel; the display font stays the game's (`itc_novarese_medium` for headings, `proxima_nova_bold` for body). Unverified: everything about how these look in game, and whether the stock materials are loaded where the Deck screen and the HUD draw.
- 2026-10-01 (2.0.0 step 1): card data model, tarot names for the standard waves, one-time rename of the user's old wave names, card data in the share/spread format. Offline only: `check_lua.py` 21 files, `logic_test.py` 0 failures (+60), `editor_test.py` 310/310, `entry_test.py` 14/14. Nothing visible in game yet.
- 2026-10-01 (2.0.0 step 3, correction to the step-0 report): the step-0 entry above said the UI has no circle and no rotated shape. That was wrong: `UIPasses.circle`, `UIPasses.triangle` and `UIPasses.rotated_rect` exist (`managers/ui/ui_passes.lua:486-690`, drawn by `UIRenderer.draw_circle` / `draw_triangle` / `draw_rect_rotated`) and stock views use them (group finder status, havoc badges, trait inventory). The Spread therefore uses real circles for dots, pupils, flies and blotches and triangles for the eye and the suit marks, and rectangles for everything else; no rotated shape other than the 45 degree diamonds. Also read: `ui_widget.lua` (`style.visible`, `widget.alpha_multiplier`, `widget.color_intensity_multiplier`, `widget.offset`, only texture passes support `clip`, widget order is a `pairs` loop so layers are z offsets), `hud_element_base.lua` (one widget table per name), `custom_hud` (it re-pins a node with `set_scenegraph_position(..., "left", "top")`, so a saved position survives a change of the default alignment).
- 2026-10-01 (2.0.0 step 5): the option "Default card cooldown" (see the CHANGELOG), 13 new logic checks. Step 6 (per-group health and size multipliers) was left out deliberately: the brief says to test it on one crusher first, and neither the engine's health modifier nor a unit's scale can be checked offline (docs/03 "Enemy variants without new breeds" lists what is known: `optional_health_modifier` exists as a spawn parameter, a size change was not investigated and may not be synced to the other players).
- 2026-10-01 (2.0.0 step 4c, the card builder): a "Card face" screen with suit (suggested one marked), threat auto/1-5, whisper, cooldown look, cooldown and a live preview tile; Delete moved earlier into the card's screen (4a). 42 new editor checks (401). Two of my tests were wrong, not the code (a row beyond the 10 that exist, the position of a static node). A claim worth keeping in mind: clearing the whisper of a STANDARD card shows its built-in line, not the suit's (the data model of step 1), which the screen says nothing about. Offline only.
- 2026-10-01 (2.0.0 step 4b, cooldown looks): the resting tile follows the card's look (rot and renewal colour path, the murmur's letters, the vial). 24 new editor checks; no bug found by them, one vacuous check of mine (`or true`) was removed rather than kept. Looked at in `tools/deck_preview.py`. Offline only. Open: the per-frame cost of a few resting tiles (should be a few dozen number writes a second), how the vial's translucent liquid reads over the text.
- 2026-10-01 (2.0.0 step 4a, the Deck): the wave list became a grid of card tiles (see the CHANGELOG). The list tests (about 170 lines of `editor_test.py` drove the old rows) were rewritten for the Deck, new ones cover paging, the wheel, toggle, hover, the blank tile, Delete in the card's screen, colours on tiles and `deck.lua`'s arithmetic (editor_test 336). I looked at the real tile widgets in `tools/deck_preview.py` (found and fixed: "1 1 of ..." on random groups). Offline only. The cooldown looks (4b) and the card builder (4c) are the rest of step 4.
- 2026-10-02 (2.0.0, branch `feature/attack-timing`, user's fourth test, log `console-2026-10-02-00.03.19-*.log`): `/rw_tune` on a gunner and a rifleman. The stats were written right (x3, x5, x0.25) but each burst read speed 1.3 and 2.25x the shots (gunner 168.75 shots, rifleman 4.5-6.75): the buff-recompute hook was installed on `BuffExtensionBase` and never reached `MinionBuffExtension` (the game's `class()` copies parent methods into the subclass); fixed by hooking both and by listing the written stats in `_modified_stats` (docs/03). Offline: check_lua 27 files, logic 0 failures (14 new recompute checks, one mutation check), editor 497, entry 18, hud 179. In game: matrix row 103 again.
- 2026-10-02 (2.0.0, branch `feature/attack-timing`, user's third test): `/rw_anim` run on three breeds: no animation speed variable, so Animation attack speed is not built (docs/03); a burster with a custom size had the bigger danger zone but the old blast, fixed by scaling the explosion templates for that unit; gunner fire rate and shots per burst still do nothing on riflemen and scab gunners, cause NOT found in the source (both read at `start_shooting` from the same stat table that works for melee), so the log lines and `/rw_tune` were added to see it. Offline: check_lua 27 files, logic 0 failures, editor 497, entry 18, hud 179. In game: matrix rows 102-103.
- 2026-10-01 (2.0.0, branch `feature/attack-timing`, user's second test): Plague Ogryn and Chaos Spawn stopped their chain after the first hit at 250 percent (cause read from `bt_melee_attack_action.lua:259-271`: the attack ends at max(duration / speed, first hit's end + 0.27 s)); fixed for our units by a hook after `_start_attack_anim`. "Melee attack speed" renamed "Time between attacks" with the number inverted (old recipes converted on reading); `/rw_anim` probe for a per-unit animation speed (none found in the scripts). Offline: check_lua 27 files, logic 0 failures (new checks incl. the multiplayer edge cases), editor 497, entry 16, hud 179. A mutation check proved two of the new tests fail without the guarded send. In game: matrix rows 94, 97-101 (the user's confirmation merges the branch).
- 2026-10-01 (2.0.0 first test of the custom mods, user screenshots): health, size, run speed, hit mass work; melee attack speed, fire rate, burst do not. Cause (read from the source, matches the user's guess): a recompute of the stats every frame drops our value while any buff touches them. Fixed with a hook after each recompute (see the CHANGELOG). Also: explosion and damage-over-time custom mods, the countdown centred, the info column of an enemy row capped (it ran over the steppers with many modifiers and custom mods), strip hover. Offline only: logic 0 failures, editor 497, entry 14, hud 179. Matrix rows 94 (attack stats) and 91-96 still need the game; for row 94 try values like 300 first.
- 2026-10-01 (2.0.0 custom mods, user request with a screenshot of an enemy row): "a new custom mods beside mods that changes those values of the specific unit when spawned: Health/Size/Run speed/Melee attack speed/gunner fire rate/shots per burst/Hit mass". Read the source for each (docs/03, "Custom mods per group"): every value is one the game already reads (spawn parameter, navigation movement modifier, `set_hit_mass`, three stat buffs, the root scale), so no breed or buff was added. Two findings shaped the code: a stat written directly is lost when a buff touching it changes (hence the 0.25 s re-check), and nothing syncs a unit's scale (hence `rw_scale`, which only reaches players with the mod). This is the brief's step 6, which asked for a one-crusher test in the game FIRST; that has not happened, the feature is offline only: logic 0 failures (+35: recipe syntax, aliases, clamps, errors, merging, every application step against stubbed extensions, the re-check, sends, late joiners, the client side, the protocol checks, the director hand-off), editor 493 (+21: the button and its place, the screen, steps, ranges, number box, Reset, the row text, the picker, the card's line, the recipe), entry 14, hud 178. Not verified in game: matrix rows 91-96 (most uncertain: the hit areas of a bigger unit, a fast run animation sliding, the scale on clients).
- 2026-10-01 (2.0.0 Deck polish, the user played the Deck in game and sent six screenshots and eleven requests): low-resolution icons, right click to edit, clickable pips, jagged circles, "holes" in the rotated squares, an Edit highlight that was too big, modifiers not coloured, a wasteful gap under the name, five more faces plus a purple Daemonhost face, dynamic rarity. Done as in the CHANGELOG. Decisions worth keeping: rarity is the literal min-max of the draw (ten pips = heaviest, one = lightest; when all weigh the same, ten each) because that is what the user described, `weight_for_level` writes the weight that shows the clicked level among the *other* cards (so clicking never makes the other cards jump), the faces were added as suits and the Daemonhost's is the default for a card that holds one, no default Daemonhost card was added, the Card face screen puts the four settings first (sixteen rows do not fit a page of ten). Two bugs found by my own tests while doing it: `%d` in the colour tag cannot take the drained (non-integer) colour (`string.format("%d", 12.5)` raises in Lua 5.3+; now rounded), and a test helper that returned no value made `tonumber()` raise. The first preview showed a two-line name running into the divider (the estimate guessed one line): the name's lines are now measured with the game's text measuring when there is a renderer, and the estimate is more careful. Offline: all five scripts pass (logic 0 failures, editor 472, entry 14, hud 178). Not verified in game: matrix rows 85-90.
- 2026-10-01 (2.0.0 step 3, second round): the user confirmed custom_hud works and asked for: the chosen card desaturating to grey over its time, a HUD size slider, a transparency slider for everything, the timer below instead of above, a font option, a way to hide the corner symbol, and said the text looks "jarred or blurred" (screenshot of three card names with a drop shadow). Done as described in the CHANGELOG. Size and opacity are applied in an override of `draw` (renderer scale and widget alpha, shift by node x (1/size - 1), all undone afterwards even if drawing errors); the size option also resizes the node so custom_hud's box matches. Unverified in game: that multiplying `render_settings.scale` scales text, circles, triangles and the glow texture exactly like the stock scale (read from `ui_renderer.lua`/`ui_widget.lua`, every pass multiplies by `ui_renderer.scale`), that custom_hud's own opacity feature (which sets, not multiplies, `alpha_multiplier` for the draw) leaves ours intact (ours is applied to the widgets, not the render settings), and what in the text looked wrong (my diagnosis, the shadow, is a guess). Offline: all five scripts pass (hud_test 174, logic +4).
- 2026-10-01 (2.0.0 step 3, first in-game look by the user, 6 screenshots): the HUD draws and the hands, card faces, suit marks, fuse and urgent colour work in game, so the `circle`, `triangle` and `rotated_rect` passes do draw in a HUD element. Reported and fixed: not editable in custom_hud (node moved to a top-left basis, an inference from reading custom_hud, not verified), the label read "Next card in" while a hand was shown (now "Card revealed in"), five dots touching the diamonds (adaptive size and count), empty diamonds looking smaller than filled ones (thicker outline), jagged shapes (anti-aliasing copies, my reading of "needs more resolution"), a weird shut eye (a smile with lashes now), the rot "nothing like the html" (rebuilt: stacked-circle blotches, no squares, no sag, stock glow texture). Open questions to the user: a small second copy of the HUD at the bottom right and a "3/3" under the fuse in the second screenshot (custom_hud's overlay? a second instance?). I rasterised the shapes offline (`tools/hud_preview.py`) to check the eye, icons, dots and the rot before handing them back; the preview showed a bug in my own preview script first (lens and lid classified by list position), not in the HUD. Offline: all five scripts pass (hud_test 132). Not verified in game: all of the fixes.
- 2026-10-01 (2.0.0 step 3): the Spread HUD, built as pure arithmetic (`ui/spread.lua`), widget definitions and the element, plus the seven visual options and a new offline test, `tools/hud_test.py` (the real HUD files against stubbed engine classes: an audit of every pass it would draw, allocation per frame, the whole timeline, a late join). The user said "your call" to the primitive-shape fallback; with the circle and triangle passes the marks are closer to the reference than planned. Test failures on the way that were real: widgets started visible instead of hidden, one moon cut-circle poked 0.7 px outside its box, `paint` ignored text styles (caught by reading, fixed before the first run). Offline only: `check_lua.py` 22 files, `logic_test.py` 0 failures (+7), `editor_test.py` 310/310, `entry_test.py` 14/14, `hud_test.py` 118/118. **Nothing has been seen in the game**; matrix rows 69-75. Open: how the shapes look, whether stock `circle`/`triangle`/`rotated_rect` passes draw in a HUD element, text wrapping of three-line names, layering by z offset.
- 2026-10-01 (2.1.0 step 5, the Mirror): the card face screen rebuilt (docs/08): suit plates, threat diamonds, whisper field with a live box, cooldown stepper with three look plates, Reset face, the shared stage and "In the hand". Offline: editor 623 (the old 45-check face block rewritten, 11 new), logic 0 failures (3 new), entry 14, hud 179; the screen drawn with `ui_preview.py` and looked at. Found by the tests: the preview ran only on the Cauldron (the per-frame hook was limited to that screen); Cancel in the whisper box would have written the card's built-in line as if it were the player's own (now the raw setting is restored). NOT checked: how it looks and feels in the game (matrix rows 110-113); the look plates' pictures are static, not animated as on the design page.
- 2026-10-01 (2.1.0 step 4, the Cauldron): the card's own screen rebuilt (docs/08): enemy rows, shelf of 30 chips with the Dreg / Scab switch, spawn block, action bar, the 1.4 times card on its stage, the quick face, the tabs. Offline: editor 612 (48 new, the detail-row tests rewritten), logic 0 failures, entry 14, hud 179; every screen drawn with `ui_preview.py` and looked at. Found by the preview: the old cooldown stepper still drawn over the new layout, the spawn labels too wide for their plate, chips whose tag touched the name (the width estimate per letter is now 0.6 of the font size), a selected suit tile that overlapped the button in the label row. Found by the tests: the list kept the picker's scroll offset (33) after adding an enemy (with five rows that hid the card's groups: now the list shows the group that was added), Back at 125, 800 would have lain on the spawn stepper of the screen it returns to (click-through): Back is in the action row of every card screen now. NOT checked: everything about how it looks and feels in the game (matrix rows 104-109): the real fonts are wider or narrower than the preview's, chip widths are estimates, the 1.4 times card has not been seen, the glow made of translucent circles has not been seen.
- 2026-10-01 (2.1.0 step 3, the tile at any scale): `blueprints.tile(node, k)` and `tile_metrics(k)`, the painting reads `content.metrics`. Offline: editor 562 (12 new; the 550 before pass unchanged, so scale 1 is the old tile), logic 0 failures, entry 14, hud 179. Nothing visible changes yet (the Deck is scale 1); the 1.4 card appears with the Cauldron (step 4).
- 2026-10-01 (2.1.0 step 2, Dreg or Scab and the shelf catalog; user answers to the design page): `Groups.faction`, `faction_suffix`, `SHELF` (30 chips, Packmaster and both vanguards in), the faction word on rows and in the picker. Offline: logic 0 failures (12 new), editor 550 (3 new, 3 updated), entry 14, hud 179. Not seen in the game (matrix row 103); the shelf itself is drawn in step 4.
- 2026-10-01 (2.1.0 step 1, the button family; user request "all buttons need to be remade", design page and answers in doc 08): the whole editor in the new button look. Offline only: `check_lua.py` 27 files, `logic_test.py` 0 failures, `editor_test.py` 547 (49 new), `entry_test.py` 14, `hud_test.py` 179; the screens were drawn with the new `tools/ui_preview.py` and looked at. Found by the preview, not by a test: More options was wider than its node and covered the help icon (a pre-existing quirk, the user's screenshot shows it as one wide button); Share wave was 280 x 44 in a 300 x 42 node; a pass with no style id was skipped by my first dump. Found by thinking about the engine: the three copies of the components file (view, blueprints, definitions each `io_dofile` it) would not share a module-level accent, so it lives on the mod object. NOT checked: how the buttons look and feel in the game, whether the `is_held` hotspot flag gives the pressed look (read from `ui_passes.lua:1088-1186`, never run), whether `snap_pixel_positions` changes anything visible (matrix rows 97-102).
- 2026-10-01 (2.0.0 step 2): the tarot draw in the director (hand, winner chosen at the deal, strict cooldown on a played-time clock, synced hand and cooldown map, protocol 2). Design choices: the weights decide who is dealt, the pick is uniform among the hand (as the brief says); a resolved hand stays 16 s in the state for the reveal; nothing eligible retries every 10 s. Two of my new tests failed at first because of my own timing (the pick was reached too early, 300 hands not 400); the director was right. Offline only: `check_lua.py` 21 files, `logic_test.py` 0 failures (+51), `editor_test.py` 310/310, `entry_test.py` 14/14. In game: matrix rows 66-68 (never run with two players). The HUD still shows only the old panel.

- 2026-10-03: recovered 25 unpublished commits plus the eight-file unfinished sorting/drag work without changing the supplied folder. Review and offline validation pending; no game test performed. Provenance: 09-recovery-review.md.

- 2026-10-03: fixed harness checkout paths and LuaJIT compatibility. All six scripts pass on Lua 5.5 and LuaJIT 2.1 (30 compiled files, editor 650, entry 14, HUD 179, logic zero failures). LuaJIT allocation checks exclude trace compiler allocations by disabling tracing only during heap measurement. Existing checks still lack sorting/drag coverage. No game test.

- 2026-10-03: integrating feature/attack-timing with workshop recovery (nine additional unpublished commits). Shared conflicts resolved; running compile, logic, editor, entry, HUD and docs checks on Lua 5.5 and LuaJIT. No game test.

- 2026-10-03: integrated branches pass all six offline scripts on Lua 5.5 and LuaJIT 2.1 (30 compiled, editor 650, entry 18, HUD 179; logic zero failures). Preserved histories and resolved conflicts; gameplay remains pending.

- 2026-10-03: 44 new editor checks (694 total) pass on Lua 5.5 and LuaJIT 2.1. Restoring the stale outside target, removing page-change cancellation, or re-enabling the double-click toggle causes the checks to fail. Idle stubbed editor measured about 0.007 ms/update and 0.053 bytes/update on Lua 5.5, 0.006 ms and 0 bytes on LuaJIT with tracing disabled for heap measurement. These are harness costs, not engine/render CPU time. Remaining game checks: all four sorts/reopening, drag within each visible page, quick click vs hold, scaling at 1080p/1440p/4k, scrolling, popup and right-click cancellation, cooldown opacity.

- 2026-10-03: repeat cap, latest client scale, deferred unit handle, full inbox, disconnect/false-send retries, session host authorization, and numerically equal stat recomputes now have regression coverage. Reintroducing the queue overflow, stale size or skipped equal-value multiplier fails logic checks. Logic: 764 checks; editor: 694; entry: 18; HUD: 179. Offline render inspection of Deck, Cauldron and Mirror at 1080p completed; actual game fonts/materials/layering remain unverified. Final two-runtime validation pending below.

Final validation (2026-10-03): all six tools pass on both Lua 5.5 and LuaJIT 2.1: 30 compiled files; 764 logic, 694 editor, 18 entry and 179 HUD checks (1655 assertions per runtime); 13 Markdown files below 100 KB. In-game and actual CPU/process RAM testing remain open.

- 2026-10-03: synchronized local main after PR #1 merged, added the concise player README, compacted the technical index and updated CLAUDE.md maintenance rules. Corrected superseded branch/plan status without marking game acceptance complete. All five required offline scripts pass: 30 compiled files; logic zero failures (764 checks), editor 694, entry 18, HUD 179. Docs check passes with 14 Markdown files below 100 KB. Checked 38 relative links/anchors across the touched docs in this repo and BetterInventory; command paths, README structure and normal Git whitespace checks pass. BetterInventory's complete verifier passes all 59 behavior files and static/package checks. No runtime edits, new game evidence or live deployment.

- 2026-10-03: confirmed documentation PR #2 and BetterInventory PR #1 merged; synchronized both local main branches. Prepared the reusable adversarial audit brief and linked it from the technical index/CLAUDE.md. Scope is Markdown only: no audit findings, live measurements or code fixes were produced. All six required repository checks pass (30 compiled files, logic zero failures, editor 694, entry 18, HUD 179; 15 Markdown files below 100 KB). Prompt structure, 15 relative links and Git whitespace checks pass. These are change-validation checks, not execution of the new adversarial audit.

- 2026-10-03: post-PR #4 coverage review starts from merged main `6d5756d`. Added 80 behavior assertions (1,826 per runtime: logic 828, editor 697, entry 68, HUD 179, positions 35, protocol 19). Both Lua 5.5 and LuaJIT 2.1 pass. New fixtures cover hidden-position selection, nearest/all-player constraints, bounded queries, native failures, command adapters and protocol serialization/availability failures. The editor no longer reads sibling game source. All six selected mutations are detected on both runtimes in isolated temporary copies. Line hooks are suspended during the existing heap probes; no assertion threshold was weakened. No runtime Lua changes or new live-game acceptance evidence.

- 2026-10-03: added the dual-runtime GitHub workflow and fail-closed coverage runner. Compilation (30 inputs), 1,826 behavior assertions and 11 gate/runner contracts pass per runtime (1,837 total). Scores reach 81.56% on Lua 5.5 and 78.30% on LuaJIT against 12,947 eligible source lines; overall floor is 78%, with explicit floors for all 29 Lua modules. Standalone verification and uninstrumented suites pass. Artifacts and the [coverage review](10-ci-and-coverage.md) record exact limits. Hosted runs await publication; required checks need owner configuration because this identity still has Write access without admin/maintain permission. No native/game acceptance claim.

- 2026-10-03: at the user's request, pushed `feature/ci-coverage` and opened [PR #5](https://github.com/Marchini-Pedro/Grandfathers-Tarot/pull/5) against `main`, including owner-side required-check instructions. The [first hosted PR run](https://github.com/Marchini-Pedro/Grandfathers-Tarot/actions/runs/37153728118) at `fd56262` succeeds on both Ubuntu/Python 3.13 jobs. Downloaded reports confirm 1,837 assertions per runtime, 10,560 / 10,138 covered lines out of 12,947 (81.56% / 78.30%), and no coverage failures. GitHub reports the user (`EduardoKenji`) merged PR #5 at `03785e3` while publication notes were being prepared; the [first main run](https://github.com/Marchini-Pedro/Grandfathers-Tarot/actions/runs/37153916183) passes both jobs. Synchronized local `main` and prepared these notes on `feature/ci-publication-docs`. Markdown sizes and Git whitespace checks pass. Production Lua is unchanged; no repository settings were changed. Required checks and in-game acceptance remain separate pending work.

- 2026-10-03: resumed `feature/heresy-card-and-ui-pass` at `a95ee8b` in an isolated worktree; preserved old checkouts. Full baseline runners pass all behavior checks (2,092 assertions each: appearance 79, coverage 11, editor 754, entry 72, HUD 217, logic 905, positions 35, protocol 19; 34 Lua inputs). Coverage gates fail: unassigned last-card modules, Face 81.98/82, and additionally LuaJIT editor definitions 77.98/79. Baseline scores: Lua 5.5 81.93%, LuaJIT 78.70%. Merge documentation-only main `1290abc`, retaining all feature history; no game testing or main merge.

- 2026-10-03: adversarial spawn fixes correct the game's nil boss flag, preserve local health after rejected native synchronization, and contain a vanished facing target without retaining `Bypass.spawning`. Each failure was reproduced with realistic fixtures before repair. Eight reverse mutations compile and fail their named assertions on both runtimes (16 detections). Focused uninstrumented checks pass; full Lua 5.5 verification passes 2,103 assertions and 81.97% source-line coverage. LuaJIT full verification passes 2,102 assertions / 78.75% before the final older-host stop assertion; the final complete rerun is recorded separately. No game acceptance.

- 2026-10-03: completed the [Heresy continuation review](audits/2026-10-03/heresy-review.md), including pooled-deck escaping/empty updates, synchronized stop cleanup, partial-HUD hiding/recovery, strict composition geometry and cooldown hover work. Before fixes, focused fixtures fail on the intended paths; after fixes, all eight valid reverse mutations are detected on both VMs (16/16). Generated and inspected real-widget Deck and Cauldron previews; original stand-alone deck_preview renders some backgrounds white, while ui_preview correctly renders real widget styles, so use the latter for colour evidence. Existing geometry assertions cover three-line names. Final full runner results follow in the coverage entry; rows 114-121, real fonts/materials/input/transport and appearance acceptance remain unplayed.

- 2026-10-03: H9 in the Heresy continuation review reserves wrapped modifier space in the last-card panel. A 96-byte uppercase list has six lines of room and fits the expanded node. The original one-line height fails the new assertion on both VMs. Inspected the real-widget last-card preview with actual English caption/age and Windows substitute fonts: the conservative uppercase estimate avoids the modifier overflow shown by the initial preview. Name wrapping still depends on actual native font metrics (the substitute font has a wider name); in-game font/scale acceptance remains pending. Final full runner results are recorded separately.

- 2026-10-03: complete the Heresy merge-fix verification owed by the hand-off and the nine audit repairs. Both full runners pass **2,104 assertions** (appearance 79, coverage 11, editor 755, entry 72, HUD 219, logic 911, positions 35, protocol 22), 34 compilation inputs, docs sizes and every coverage gate. Scores: **Lua 5.5 81.97% / LuaJIT 2.1 78.75%**. All nine compiling reverse mutations trigger their intended behavior failure on both VMs, 18/18. The [current module table](10-ci-and-coverage.md) records all 34 floors, including explicit declaration/source-denominator exceptions. Real-widget Deck, Cauldron and last-card previews were inspected; native rendering, input, damage, RPC behavior, performance/soak and rows 114-121 remain unplayed. No installed files changed; prepare a draft PR and keep main unmerged.

- 2026-10-03: push the reviewed Heresy continuation at `a163552` and open draft [PR #8](https://github.com/Marchini-Pedro/Grandfathers-Tarot/pull/8), as explicitly requested. GitHub reports it conflict-free and unmerged. The [first hosted PR run](https://github.com/Marchini-Pedro/Grandfathers-Tarot/actions/runs/37159420038) passes both Ubuntu/Python 3.13 jobs: **2,104 assertions each**, all module gates and **Lua 5.5 81.97% / LuaJIT 2.1 78.75%**. Downloaded artifacts confirm these results. This publication follow-up changes documentation only and records the completed branch review; native rendering, damage, input, transport, appearance, performance/soak and rows 114-121 remain pending. Installed mods and repository settings were preserved.

## 2026-10-03 — PR #9 implementation

Confirmed PR #8 merged at `fe957632`; created `feature/card-effects-and-ui`
from up-to-date main. Implemented the nine requested feature groups and added
schema/native-contract/editor/HUD tests. All 39 Lua inputs compile.
An initial Lua 5.5 run passed every harness but a blueprint coverage gate was
invalidated by concurrent source edits; final suites must run on frozen source.
PNG review found and fixed a sound/chance overlap, long face-line overflow,
state-caption wrapping and a pre-existing ARGB/RGB ring-colour mix error.
Last Card, shelf, beneficial panel/Mirror, DESPAIR, sounds and appearance previews
use real widgets with substitute fonts. Native gameplay, materials, Wwise banks,
HUD scales, host/client transport and multiplayer acceptance have not been run.
The [feature guide](12-card-effects-and-ui.md) is the native test checklist.


- 2026-10-03 (PR #9 final offline verification): both full runners pass **2,321
  assertions** (appearance 95, coverage 11, editor 755, effects 187, entry 72,
  HUD 233, logic 911, positions 35, protocol 22), 39 Lua inputs, all 38 module
  gates and the unchanged overall 78 floor. Source-line proxies: **Lua 5.5 82.37% / LuaJIT 2.1 79.13%**.
  Every pre-existing floor is unchanged. Final real-widget PNGs cover the shelf,
  beneficial panel/Mirror, DESPAIR, audio search, appearance controls/dropdown
  and full compact Last Card; appearance switches now clear the explanation.
  Markdown sizes, changed guide links and Git whitespace checks pass. No native
  rendering, material/buff/bank, transport or multiplayer acceptance was run.
  Publish a draft PR and retain the [native checklist](12-card-effects-and-ui.md).

- 2026-10-03 (PR #9 publication): push four implementation/verification commits
  and open [draft PR #9](https://github.com/Marchini-Pedro/Grandfathers-Tarot/pull/9). GitHub reports it conflict-free.
  The [first hosted branch run](https://github.com/Marchini-Pedro/Grandfathers-Tarot/actions/runs/37170104362) at `9f9082b`
  passes both jobs. Downloaded reports match all local module scores and gates:
  **2,321 assertions each, Lua 5.5 82.37% / LuaJIT 2.1 79.13%**. This follow-up
  records publication in documentation only. Native acceptance remains pending;
  no installed mods, repository settings or main merge.

- 2026-10-03 (PR #9 hosted timeout): first branch run passes both VMs, but the
  parallel PR run `37170106824` times out in Lua 5.5 logic after 120 seconds.
  Its preceding harnesses pass; missing collector output causes the expected
  fail-closed coverage errors. Give CI the same explicit 280-second harness
  allowance used in local verification and contributor commands. Retain the
  ten-minute job limit and all assertions/module floors. Production Lua is
  unchanged; the corrected hosted run is the remaining verification step.

- 2026-10-03 (PR #9 corrected CI): both branch and [PR runs](https://github.com/Marchini-Pedro/Grandfathers-Tarot/actions/runs/37170808353)
  at `7b74e39` pass with the 280-second harness allowance. Downloaded branch
  reports match all local module scores, all gates and **2,321 assertions each**
  (Lua 5.5 82.37% / LuaJIT 2.1 79.13%). Production Lua, tests and floors are
  identical to `9f9082b`; final follow-up changes these records only. Native
  acceptance remains pending and PR #9 stays a draft.

- 2026-10-03 (black stimm analysis): native zero RGB is the effect reset;
  actual shader darkening/readability remains unproved. Both VMs pass 21 grey
  recipe/flag/vector cases and an A=0 probe. Document a matched-control charcoal
  test, existing experiment coexistence and shared outline/tint colour. No
  production code, preset or material asset changes; native visual proof pending.
  Full runners pass **2,321 assertions each**, 39 Lua compilation inputs and all
  38 module gates (Lua 5.5 82.37% / LuaJIT 2.1 79.13%). All Markdown stays under
  100 KiB and the three new guide links resolve. Publish this documentation
  follow-up on the existing PR #9 branch; no main merge or native acceptance.

- 2026-10-04 (feature/cauldron-redesign, offline): Heresy crimson with a heartbeat
  and blood drops, Faith, threat 6 Despair/Apotheosis and its shine, one cooldown
  look, the threat 5/6 murmur, the hostile/beneficial switch, compact steppers, the
  beneficial rows and four-group shelf, Raise the fallen, Refill ammunition, Med
  Station disabled, and two-sound completion audio with experimental volumes.
  New and changed checks in logic, effects (runtime and editor), editor and HUD
  harnesses, including late UTF-8 cuts, allocation-free per-frame painting, the
  sound chain's native/SimpleAudio/timeout paths and the 16-suit layout. Real-widget
  previews of the beneficial Cauldron, the Cauldron, the Mirror and the sound screen
  were inspected. Dead code of the removed choices (the murmur and vial cooldown
  looks, Automatic for this suit, Auto | By hand) was deleted rather than left
  untested. Full runners pass **2,382 assertions each** with every module gate and
  no floor lowered (Lua 5.5 82.34% / LuaJIT 2.1 79.15%). Nothing tested in game;
  see [the checklist](13-cauldron-redesign.md#in-game-checks-before-merge).

## 2026-10-04 — Cauldron redesign: tests brought up to date (feature/cauldron-redesign)

- Three rounds (design-page shelves, card text, Deck search, Last Card; sound, outline line of sight, 30 minute cooldown; the voice
  line sound list) had gone in without the suites (the user's choice). This round updated them: logic (30 minute cap, a shorter
  saved option still caps), effects (native audio: UI world without a player, level world on the player's auto source, voice lines
  on the 2D player voice route, volume on that source, gap without an id; the list's content; card lines with colour tags and +N
  more; effect dots; label-width chips, one unit outline, the effect chips' diamond, four columns; the Deck search replacing the
  Consecrate checks), editor (four-column shelf, label-width chips inside their column, no overlap, plain chips), HUD (the Last
  Card as the hand card; rot under the 30 minute default), appearance (13 new line-of-sight checks: wall, cache, head fallback, hit
  at the enemy, tag, root fallback, dead enemy, failing ray, no camera) and the markup helper.
- Code fixed on the way: the local player lookup of the audio and the outline tolerates a player manager without
  `local_player_safe`; the Deck search trims its text; Med Station ranks the players' health station lines (the medicae route is
  gone); the faction chip tint (dead since the chips are plain) was deleted; the column layout was written more compactly (LuaJIT
  counts `end` lines).
- Full runners pass on both runtimes with every module gate and no floor lowered: Lua 5.5 2,412 assertions, 82.42%; LuaJIT 2.1
  2,411 counted, 79.21% (one passing line was merged with another in the LuaJIT log, so the counter missed it). Nothing tested in
  game yet.

## 2026-10-04 — Cauldron redesign, fifth round (feature/cauldron-redesign)

- Built: the movable, see-through search box; the card sound as an alert at the draw with the wave held until it ends (draw, vote,
  random, fixed timers; at most 20 s; not while paused; dropped by stop) and no more completion sound; Raise the fallen for one
  downed and one hogtied player; Yellow/Blue/Red Stimm buffs (Buffs) and items (Items); Replenish grenades; Ammo Crates; Nightmare
  in Dusk's place (black, breathing darkness, flickering frame, ink, horned eye; once per game; Dusk's cards become Murmur); Warp's
  pulsing glow and motes.
- Tests: new checks for each (effects: alert, two-sound alert, muted host, client journal, new effects; logic: the held wave,
  Nightmare once per game in the draw and the random mode; HUD: Nightmare and Warp; editor: the drag, the Deck tiles of Nightmare
  and Warp). They found two defects, fixed: the drag read only the pointer's x (`a and f()` keeps one value) and the fixed amount
  read "1 player". Nightmare's flash was made 0.6 to 1 (it could be too faint to see).
- Full runners pass every gate: Lua 5.5 2,405 assertions, 82.44%; LuaJIT 2.1 2,404 counted, 79.26% (the completion-ticket checks
  went with the tickets). Nothing tested in game yet.

## 2026-10-04 — Cauldron redesign, sixth round (feature/cauldron-redesign)

- Built: the start_shooting rehook warning (and the same pattern for the minion buff class) fixed; /rw_test and /rw_test_close play
  the sound first; /rw_drawtest and /rw_fulltest; Nightmare's black fog over its card (HUD, Deck, stage, Last Card); the Nightmare's
  dread, a full-screen see-through overlay when a Nightmare card is drawn (option); the Draw HUD sliding below boss bars (option).
- Tests: entry (a file loaded twice hooks once, the commands), appearance (the buff class once), logic (sound-first tests, staged
  draws: the hand, the pick after 3 s, nothing sent or heard, the cycle restored, refusals, vote mode), HUD (the fog, the dread,
  the boss push), editor (the tile fog; a repainted tile clears it, a defect the test found).
- Floors added for the new overlay modules (75 and 82, just under what both runtimes measure); none lowered. Full runners pass every
  gate: Lua 5.5 2,460 assertions, 82.36%; LuaJIT 2.1 2,459 counted, 79.20%. Nothing tested in game yet.

## 2026-10-04 — Restart crash and summoners (feature/cauldron-redesign)

- From the console log of the crash: the game's summon action summons in `leave` even when the unit is destroyed; mission cleanup
  and a despawn key destroyed a Packmaster mid-summon. Hooked: no summon while destroyed. A wave's summoners lead no patrol, summon
  aggroed minions and are re-aggroed once a second. Entry tests for the hooks and the watcher. Full runners pass every gate:
  Lua 5.5 2,465 assertions, 82.32%; LuaJIT 2.1 2,464 counted, 79.17%. Not yet tested in game.

## 2026-10-04 — Rescues, damage dealt, boss-bar options (feature/cauldron-redesign)

- Built: Raise the fallen = one hogtied player rescued (force_assist; `success` alone had done nothing) and teleported to the nearest
  standing player (host directly, a remote human by a journal grant); Instant rescue; Damage dealt (`damage` stat); options for the
  Nightmare card darkness, the Draw HUD opacity while a boss is up and the boss bars below the Draw HUD. Answered: black outline or
  stimm colour is not possible (additive tint), the sniper laser colour would need an in-game probe.
- Tests for each (effects, logic, editor, HUD). Full runners pass every gate: Lua 5.5 2,489 assertions, 82.32%; LuaJIT 2.1 2,488
  counted, 79.19%. Nothing tested in game yet.

## 2026-10-04 — Clients, darkness, teleport, boss health, imports, On Fire (feature/cauldron-redesign)

- Built: effects update on clients (Specialist outlines), grants applied to the client's own player with a log line, Raise the
  fallen teleporting once the player stands, Nightmare darkness 0 to 100 (30 = the old look) with a grey world while it lasts,
  boss health capped at what the network carries, chat-safe card texts, On Fire damage on the Mods screen. Found: the Daemonhost
  fog particle as a possible enemy shadow (not built).
- Tests: effects (deferred teleport, client grant), entry (the burn wrap, its hooks, a failing enemy interval, a summoner that
  cannot be made to fight), editor (the On Fire stepper), HUD (darkness scale, the grey world), logic (the health cap, chat-safe
  texts, the damaged text refused). Full runners pass every gate: Lua 5.5 2,518 assertions, 82.28%; LuaJIT 2.1 2,517 counted, 79.17%.
  Lua 5.5 needs `--timeout-seconds 280`: its instrumented logic_test now takes about 140 s and the default 120 s times out. Nothing
  tested in game yet.

## 2026-10-05 — Boss health in bars, On Fire that lasts, the editor's memory (feature/cauldron-redesign)

- Built: no health cap (divided network fields, the real maximum in the state, boss bars in layers with "xN"); the On Fire look
  kept on while the enemy lives; On Fire damage 35 percent by default; the Deck's scroll and the last screen remembered.
- Tests: logic (divided health and its failures, the state list, the bar layers incl. 490k/450k at 130k, the boss bar element,
  the director's `hl`, the 35 default in recipes and waves), entry (hooks, the On Fire look, the boss bar hook), editor (the
  stepper default, every remembered screen and its fallback). Full runners pass every gate: Lua 5.5 2,573 assertions, 82.20%;
  LuaJIT 2.1 2,572 counted, 79.13% (both with `--timeout-seconds 280`). Nothing tested in game yet.

## 2026-10-05 — Renamed The Grandfather's Tarot (feature/cauldron-redesign)

- Built: the rename (folders, files, DMF id, /gt_ commands, Workshop), the one-time copy of the RealmsWaves settings, the Nurgle
  menu colours. The mod folder was copied to mods\GrandfathersTarot (the rename was refused while the folder was in use) and the
  old one removed; mod_load_order.txt points to the new one.
- Tests: entry (the copy, once, without old settings, without a settings store; every command /gt_; the menu colours and the
  Workshop title).
- 2026-10-05, feature/twin-voice-lines: added 122 twin-boss voice lines (from mission_vo_km_enforcer_twins_captain_twin_*, circumstance_vo_darkness_captain_twin_female_a) and the syringe events play_syringe_stab_self and play_syringe_heal_husk_charge_cancel to catalog/sounds.lua (9,434 to 9,558). Not tested: the user told me to skip both Lua runners; not heard in game.

## 2026-10-05 - Living cards, Dream, the Workshop (polishing)

- Built: Twins (the Purple Stimm modifier's name); holding a cooldown's - or + repeats it; a row's name fits one line; a mark for a
  colour experiment; right click a row to change its enemy and keep the rest; the chip outlines drawn above the fill; the Dream
  suit (a rainbow card, Dream's sky on screen); every suit's aura on the Deck, the stage, the Spread and the last card (the warp
  motes on the Deck); options "Living card effects" and "Dream's sky on screen".
- Tests: hud (every suit's aura inside its card at five sizes, Rage warm and low, Plague green, no aura on Heresy and Nightmare,
  Dream's glow and Brute's flare, Dream the brightest card, auras on the Spread and the last card, the option; Dream's sky:
  start, light veil, clouds, rainbow edge, fade, late joiner, option), editor (hold to repeat on the stepper, the stage and a
  tile; nothing while a popup is open; the row fit; the colour mark; the swap and its random group; the Deck's aura, the Warp
  motes, Dream's rainbow frame, the option), entry (four HUD elements), effects (the chip outline above the fill), logic (Twins).
- Coverage the earlier polishing rounds had left untested, now tested so no floor is lowered: golden health (entry), the Mutant
  charge scaling (logic), the skin effects (appearance). New floors: ui/aura.lua 82, ui/hud_element_dream.lua 79,
  ui/hud_element_dream_definitions.lua 82. Full runners pass every gate: Lua 5.5 82.13%, LuaJIT 2.1 79.18%
  (`--timeout-seconds 280`). Not tested in game yet.

## 2026-10-05 - The effects seen, a clean help, the last card on the Face tab (polishing 2)

- Fixed: the aura's circles were drawn under the card's face (a circle is drawn on the whole layer under its z); every aura shape is
  on a whole layer above the face, Dream's sky's too.
- Built: twenty shapes a card; Volley's bullets; a stronger Dream, Rage (fire bed, flickering glow) and Brute (dust, cracks, shock);
  the "?" tooltip as a card of its own with headings and bullets (ui/help_text.lua), every help rewritten; the last card window
  beside the hand card on the Face tab ("When it is drawn"), painted by the HUD's painter (ui/last_card_paint.lua).
- Tests: hud (every aura pass on a whole layer above the face, Dream's sky's layers, twenty shapes, unused ones off, Rage, Brute and
  Dream above fifteen live shapes, Dream's big clouds, Volley's bullet, Rage's flicker, Brute's flare, the shared painter), editor
  (the tile's layers, the help markup, its height, every help titled and bulleted and fitting, the panel cut to its text and its
  pinned footer, the last card preview: shown, placed, repainted, living, hidden on the Cauldron). Not tested in game yet.

## 2026-10-05 - Effects that follow the threat, new looks, options (polishing 3)

- Built: every aura scales with the card's threat (count, size, light; glows too); 28 shapes and 12 triangles a card; Rage's blaze
  of flame tongues with balls of fire only from 3 (many at 5 and 6); Blight's pool and splashes; busier Swarm, Volley, Fateful;
  Murmur's letters at threat 5 and 6 (ui/murmur_text.lua); Heresy's storm at 5 and 6; Prayer's candles, smoke and light; Snare
  renamed Entrapment; the Dream sky slider; the option "Card effects in the Deck"; a description for every option.
- Tests: hud (every suit at threats 1, 3, 5 and 6 inside its card, triangles too; every suit grows with the threat; Swarm, Volley
  and Fateful much busier at 6; Rage's tongues and its toned-down balls; Blight without big circles, its pool and splashes;
  Heresy's rain, bolt and flash; Prayer's candles without blue; Entrapment's second chain; the murmur's cut, timeline and
  order; the Dream slider; the last card's Heresy storm), editor (the Deck's option and the HUD's apart, the Murmur card's
  letters on the Deck and the option giving them back, Entrapment). Not tested in game yet.

## 2026-10-05 - Rage's anger, quieter Heresy and Prayer, a slower murmur (polishing 4)

- Built: Rage's red veil, edges and throb that grow with the threat (its flames removed); Heresy's rain removed (lightning kept);
  Prayer's candles, smoke and halo removed (beams kept, 2 to 6); the murmur at 11 letters a second at threat 5 and 7 at 6, held
  2.5 s, wiped, again; 8 triangles a card.
- Tests: hud (Rage only red rects, its veil and edges deeper at 6, its throb faster, its glow stronger; Heresy without rain;
  Prayer only beams, 2 to 6; the murmur's speeds, its timeline and five repeats; the last card's Rage and Heresy), editor (the
  Murmur card on the Deck at the new speed). Not tested in game yet.

## 2026-10-06 - The author's deck as the default, the Packmaster's dogs

- Built: catalog/user_defaults.lua (the author's 621 card settings, the Deck's order and sort), seeded once on a fresh install and
  written back by every reset; the options' defaults and the last card window's place set to the author's; the Packmaster's Dogs
  toggle ("(no dogs)" in the recipe, the summon refused for such a unit).
- Tests: not run this round (the user's request). Expected to need updates: the reset values, the row chips' widths.

## 2026-10-06 - 75 s between waves, the Captains' shield, the Daemonhost's kills
- Built: the waves' default interval 75 s; the row's toggle for Captains and Twins ("(no shield)", destroy_shield on the host) and
  for Daemonhosts ("(leaves 2|3|all)", a per-unit death counter through PacingManager.set_minion_listening_for_player_deaths).
- Found: a wave's Daemonhost spawns aggroed and so was never registered for player deaths: it never left. It now leaves after
  one death unless its row says otherwise.
- Tests: check_lua passes; recipes with the new markers round-trip through Groups.parse and to_recipe (an offline script). The
  suites were not run.

## 2026-10-06 - Fixes from the user's test: the row's toggle, combat abilities for clients
- The row's toggle did nothing: the editor's copy of the groups (wave_editor_view.lua copy_parts) dropped nodogs, noshield and
  leaves, so every click was saved and reloaded without it. It copies them now.
- "Restore combat abilities" did not reach clients: the host applied it only to its own unit and sent the others a grant their game
  applied alone; the host's simulation of their unit then corrected it back. The host now restores every player's resource on
  its side too (core/effects.lua), and still sends the grant.

## 2026-10-06 - Reveal Elites, the Boss bar, the Blackout crash
- Built: Reveal Elites (the combat abilities effect retired), the Boss bar custom mod, the Blackout without light RPCs.
- Crash (a client's console log, 2026-10-06 07:28): rpc_light_controller_set_enabled for a level light with no light controller
  extension on that client, sent by the Blackout's set_enabled(false, false); fixed by deterministic switching on every machine.
- Tests: check_lua passes; offline: a card with cooldown=100:4 parses without it, reveal_elites round-trips, {boss=1} round-trips
  and reads "Boss bar". The suites were not run.

## 2026-10-06 - The Boss name
- Built: a per-group Boss name for the boss bar ("(name ...)" in the recipe, sent with the host's boss list).
- Tests: check_lua passes; offline, names with "and", separators and too many characters parse, clean and round-trip. The suites
  were not run.

## 2026-10-06 - Version 2.2.0: clients without a cycle, boss bar colour and numbers, a client crash
- Found: the state (effects, health layers, boss bars) was sent only while the card cycle ran; a client crashed reading a stand-in
  boss's destroyed HuskHealthExtension (the bar ended a few frames late); a client undid the network division of a unit's health
  only above the limit, not from 98 percent of it.
- Built: the side state (`o = 1`), the same-frame end of a stand-in's bar, real numbers for any divided unit, the boss bar colour,
  the version (catalog/version.lua, 2.2.0, also the handshake).
- Tests: check_lua passes; offline, colours parse, clean, step and round-trip, the protocol reports 2.2.0. The suites were not run.

## 2026-10-06 - Boss name and colour on real bosses
- Found: units with the game's BossExtension were skipped, so their group's name and colour did nothing.
- Built: such units go on the boss list when their group has a name or colour; every machine writes them on the real extension.
- Tests: check_lua passes. The suites were not run.

## 2026-10-06 - Boss bar colours over Recolor Boss Health Bars
- Found: RecolorBossHealthBars recolours every bar after the bar's update (nil, white, for a non-boss unit), over ours.
- Built: the colours are set right before the bars are drawn; a stand-in without a colour takes that mod's "others" colour.
- Tests: check_lua passes. The suites were not run.

## 2026-10-06 - Instant rescue's golden health after healing
- Found: the panels redraw their health segments only when a health value changes, so a gold that came or went without one
  kept the old colour.
- Built: the panel hook asks for the redraw whenever the gold decision changes.
- Tests: check_lua passes. The suites were not run.

## 2026-10-06 - Boss bar colours, second fix
- Found (in game, still white): RecolorBossHealthBars writes nil as a non-boss unit's bar colour, and the colouring skipped a bar
  with no colour.
- Built: a bar with no colour is coloured too (its default the game's red).
- Tests: check_lua passes; offline, a fake boss bar: a named colour on bar and name, a custom bar left at nil takes Recolor's
  "others" colour. The suites were not run.

## 2026-10-06 - The Plague Ogryn's combo, Random combo end
- Found: the game ends a sped-up attack after its first hit plus 0.27 s while its hits keep their times; the mod's correction
  covered only units with a custom time between attacks, not Enraged ones.
- Built: the correction for every unit of a wave; the Random combo end custom mod.
- Tests: check_lua passes; offline, a x1.3 combo lasts 3.11 s (was 2.73 s) and Random combo end splits 300 combos about evenly
  between one, two and three hits. The suites were not run.

## 2026-10-06 - Attack cancel chance
- Built: a percent custom mod; each single-hit melee attack has that chance to end 0.15 s before its hit.
- Tests: check_lua passes; offline, {cancel=30 combo=1} round-trips and 291 of 1000 single attacks were cancelled at 30 percent.
  The suites were not run.

## 2026-10-06 - Spray cut chance, Net feint chance
- Found: the game's net action marks the net used on any exit, so an interrupted aim means a reload.
- Built: Spray cut chance (a hook on BtShootLiquidBeamAction.run) and Net feint chance (BtShootNetAction.run, and its leave
  gives the net back with a 1.5 s cooldown).
- Tests: check_lua passes; offline, {spray=40} and {net=40} round-trip; 395 of 1000 sprays cut, 404 of 1000 aims feinted and each
  kept its net. The suites were not run.

## 2026-10-06 - Net feint pause
- Built: the wait after a Trapper's feint is a custom mod (0 to 15 s, 1.5 by default; tenths in the recipe, seconds on screen).
- Tests: check_lua passes; offline, {pause=25} round-trips (the default is not written), reads "2.5 s", and a feint waits 2.5 s.
  The suites were not run.

## 2026-10-06 - The test suites before the merge
- Ran: every suite (`run_tests.py --timeout-seconds 280`). Found two real bugs (a preset or Undo left the default deck's enemies on
  a card it kept as built; the editor's time steppers started from 150 / 300) and many checks out of date (the version, the
  author's defaults, Combat abilities retired, the deterministic Blackout, the Custom screen's rows, the new hooks).
- Fixed: `Presets.apply` starts from the built-in cards, `Presets.restore_defaults` for Restore defaults and a blank slot; the
  editor's and director's fallbacks match the mod menu. Updated the checks; added checks for this round's features.
- Tests: all suites pass, coverage above every floor (see the CI run for the numbers).

## 2026-10-06 - Performance pass, Delete and Clear
- Measured: the Spread's update and draw offline (hud_test's stubs, a timed loop): microseconds on main and polishing alike.
- Found: per-frame work new since main: a hook on every enemy's set_wanted_velocity (the Mutant's charge) and a material write
  per skinned enemy per frame (the dark skins); hidden HUD elements still drew; boss bar and golden health hooks did work with
  nothing to do. Delete and Clear this card gave a default deck's custom card back.
- Built: the charge factor on the Mutant's own locomotion for the step (hook removed), skins held at 10 Hz, early returns; a
  custom card emptied by the built-in reset.
- Tests: all suites with new checks (the charge on the instance, the skin step, a hidden HUD not drawn, Delete and Clear with the
  default deck).

## 2026-10-06 - Performance pass 2: per-enemy hooks, once-a-second deck reads
- Found: two class hooks on every enemy's per-frame stat recompute (the 134 calls); the Spread handing all 768 passes to the
  game's widget loop; the boss bar allocating every frame; once a second every card's recipe parsed twice (fixed timers,
  cooldowns); every coloured enemy re-applied four times a second.
- Built: the recompute watched on tuned units' own buff extensions; only shown widgets drawn; the boss bar's lookups cached; the
  deck reads limited to the cards concerned; settled colours checked every 2 s.
- Tests: every suite, with checks for each.

## 2026-10-06 - Entrapment, the Hunt dog crash, performance again
- Built: Entrapment as a Trapper's net (cords, corner weights, sparks on its knots, the cable it is thrown on; a Pox Hound's claws
  at 5 and 6). Fixed: the dead-bar check read a destroyed extension outside its pcall (from the first performance pass).
  Reveal scans read each unit's breed once.
- Tests: hud_test (the net, its mesh by threat, the claws only at 5 and 6), logic_test (an extension that raises when read),
  effects_test (one breed read per unit); every suite.

## 2026-10-06 - The hound's feint; the Beast's colour
- Built: the Attack cancel chance feints a Pox Hound's pounce at take-off (the game's _stop), then the Feint pause (renamed from
  Net feint pause, shared with the Trapper).
- Found: every enemy colour is `stimmed_color` (Enraged included); the Beast's colour needs an in-game check of the explicit body
  write before anything else is built.
- Tests: logic_test (feint, pause, a roll above the chance, no chance, the default pause), entry_test (the two hooks).

## 2026-10-06 - Wording: cards, not waves
- Every user-visible text (options, Deck settings, HUD lines, chat messages, command help) renamed from waves to cards;
  the Spread is the Draw. Setting ids are unchanged, so saved options keep their values.
- Tests: the four checks that matched the old messages updated; every suite.

## 2026-10-07 - The chance text, the author's defaults again
- The Deck's "not drawn" ran into COOLDOWN (its text could run 20 units past its node, and the COOLDOWN label starts right
  there): the chance's trailing text stays in its node and wraps (an editor check).
- The default deck and options regenerated from the author's settings (8 options changed); the code fallbacks of those options
  follow. The generator had an old copy of user_defaults.lua's card cache (without the rebuild when `cards` is replaced): fixed in
  both. The author's presets 2 and 3 emptied in their settings (a backup kept).
- Tests: the checks pinned to the old values (395/500, The Wheel 60 s, 50 percent fade, sky 100) moved; every suite.

## 2026-10-07 - Asleep in official games
- Report: in an official Havoc game GrandfathersTarot 0.103 ms / 124 calls, Realms 0.447 ms (spikes 1.5 ms).
- Found: Tarot never knew it was in a game it cannot play in (an official game: a client with no Realms session) and ran all its
  hooks. The monitor bills a mod for the whole of its wrapping hooks, the game's own work inside included: Tarot's keybind
  guard wraps DMF's check of every mod's keybinds each frame, the golden health hook the player panels' health bar draw, the
  boss bar hooks the boss bar. Realms (deluxghost's, not ours) wraps PlayerUnitBuffExtension.fixed_update in every game
  (private outlines): the game's player buff update is billed to it.
- Built: core/dormancy.lua: at a game's start (and 2, 10, 30 s in, for hooks DMF creates late) the mod checks whether this
  machine hosts the game or is a Realms server's client; if not, DMF's disable_all_hooks, no HUD elements (validation_function),
  the update only ticks the editor's sounds. Back to the menu it wakes. The keybind guard is switched on only while a text box
  is open. Realms not changed.
- Tests: the entry suite (an official game sleeps and re-applies, a hosted game and a Realms client stay awake, DMF's own
  enable/disable respected, the guard, unload holds nothing); every suite.

## 2026-10-07 - Empty presets, Delete all, Nightmare repeat, the cooldown reset
- An empty preset slot loads an empty deck (Presets.clear_all: custom cards emptied, built-in ones deleted), not the defaults.
- Delete all on the Deck (right of the time steppers: the other screens' Back sits where the left spot was, a click on Back
  would have landed on it): two warnings in the button and the chat, the deletion on the third click; an undo is kept.
- Options: Nightmare can repeat (once_suit returns nothing while on); Reset cooldowns at, 80 percent by default: the tarot
  draw ends every cooldown of its pool when that share is resting (the vote and random modes already fall back to resting
  cards). 80: a hand of 3 to 4 cards stays possible in a deck of 15 to 20 before the reset.
- Tests: logic (the reset at 100, 50, the default 80 and 0; the rule alone; Nightmare repeating), editor (Delete all's three
  clicks and expiry, the empty slot, no overlap); every suite.

## 2026-10-07 - Twins: SoloPlayPurpleStimms merged, a card row's own twins
- twins/ (catalog.lua as it was; cosmetics.lua and twins.lua adapted): settings under tw_, copied once from the old mod
  (RW.migrate_twins_settings); installed at load; refuses to install while SoloPlayPurpleStimms is loaded; removed from
  mod_load_order.txt (backup in the session scratchpad).
- The condition's random purple stimm only while the condition loaded the purple mutator (__tw_condition on the mutator
  manager): a card's Twins row also creates that mutator, which with the old mod turned every enemy of the mission purple by
  the per-breed chances.
- A card row's twins: part.twins, "(twins <a> <b> <sa ka sb kb> <gen>)"; Execute claims a Twins enemy on spawn; the purple
  buff's death effect splits a claimed enemy into its row's twins, queued and spawned by Execute.spawn_twin (counted as card
  enemies, waiting up to 10 s for room). Target: the dying enemy's while alive and not invisible/unperceivable, else the nearest
  visible player, else the nearest player.
- The crash guard of _stop_material_vector_effect moved into Appearance's hook (one hook per mod per method in DMF).
- Tests: skipped at the user's request; a parse/recipe/twin-rule check run by hand.

## 2026-10-08 - The author's defaults again, the Twins tests
- Defaults written from the author's settings (the scratchpad's gen_defaults.py, now skipping table settings): 99 cards on,
  12 of them empty (custom_77 to 88), so 87 in the draw; options interval_max 195, max_per_wave 200, max_alive 400,
  cooldown_reset_pct 90, nightmare_repeat on, and the code's fallbacks to match. The three tw_cfg_ tables became catalog
  defaults (twin1/twin2/twins_buff on a catalog entry): Daemonhost on at 30, Poxburster into two Poxbursters, Never stimmed;
  tw_guest_safe off, tw_no_restim on.
- Tests: new twins_test.py (104 checks: refusals, the condition through SoloPlay and the mutator manager, the options menu and
  its loop warnings, reset, the rows' twins and their target, the queue, the boss fix in die, the stim action, the spawn roll,
  colour and smoke); editor (22 checks: the Twins rows of Custom, the popup, the recipe round trip); appearance (the wrapping
  stop hook and its crash guard); the description of Twins under 138 characters; tw_popup_unknown without %q. Every suite:
  3,037 checks, coverage 83.30% (Lua 5.5).

## 2026-10-10 - The LuaJIT coverage gate, green again
- Found: the LuaJIT gate was already red on main (71ecc05: user_defaults 2.49%, wave_editor_view 82.56%, overall 76.36%).
  LuaJIT reports a whole table literal as one line, so the 1,800 settings of user_defaults.lua read as uncovered.
- Fixed: gen_defaults.py writes one assignment per line (cards.on_custom_1 = true); the floors of twins/ are the lower of the
  two runtimes (catalog 70, cosmetics 85, twins 75: LuaJIT does not count function header lines the way Lua 5.5 does); an
  editor check for set_kind_in_draw (every enemy card or blessing in or out of the draw).
- Tests: both runtimes, every suite.

## 2026-10-17 - The hook gate and DMF's delayed hooks (feature/hook-gate-delayed-hooks)
- Seen (console logs 2026-10-17 04:52 and 05:08, fresh game starts, no mod reload): 24 and 6 DMF warnings `(hook_disable): trying to
  toggle hook that doesn't exist: _draw_health_bar`, 8 and 2 for `_leap`; at load DMF logged `[HudElementPlayerPanelBase._draw_health_bar]
  needs to be delayed` and the same for every gated class named by mod:hook. Also once at shutdown: `on_unload: ...:185: Cannot access
  property "unregister" on destroyed object of type EventManager`.
- Cause and fix in doc 07 (2026-10-17). Changed: core/hook_gate.lua (Gate.hook_file; a class named before it loads is never
  switched), the dread and golden hooks (GrandfathersTarot.lua; the base panel class dropped), the six gated tuning hooks
  (spawn/tuning.lua, gated_file with the by-name fallback when there is no gate), release_events.
- Tests: entry_test 180 checks (was 159): hook_file (made on the file's table, normal and safe, once per table, a new table again,
  nothing after an unload or for another mod's gate), a pending target never switched and not holding its gate back, a loaded
  class without the gated method (answer stays unknown; it also keeps hook_gate.lua over its LuaJIT floor: 71.88% without it), the late
  classes no longer hooked by name, no hook on the base panel class, the golden panels on their tables, a destroyed EventManager
  at unload. The old check "a class loaded later is switched at the next resync" encoded the bug and now says the opposite.
  logic_test unchanged (its Tuning has no gate, so the hooks are made by name as before). Full suites green on both runtimes
  (LuaJIT 2.1 80.53%, Lua 5.5 83.2%). On this machine one earlier Lua 5.5 run of main lost appearance_test's coverage file
  (FileNotFoundError in the temp folder) while every test passed; it did not happen again.
- Not tested in game yet: start the game and enter the hub and a mission; the console log must have no "toggle hook that doesn't
  exist" from GrandfathersTarot, the gold of Instant rescue and the hounds' feint must still work, and closing the game must log
  no on_unload error.

## 2026-10-19 - Performance pass: the recipe cache and the spawn-point search in steps (optimizing)
- Why: the user's Mod Performance Monitor report (0.129 ms mean, p95 0.026 ms, peak 22 ms, 402 spikes, all in `event update`).
  Cause and numbers in doc 07 (2026-10-19). Changed: catalog/groups.lua (Groups.parse cached by text, a copy per call),
  core/director.lua (the recipes parsed at gameplay entry), spawn/positions.lua (Positions.new_search / step_search; candidates runs
  one to its end), spawn/execute.lua (searches stepped every frame, 3 queries a frame, old points kept up to 0.75 s past their time,
  "searching" is not "stuck"), spawn/tuning.lua (the On Fire look's require hoisted).
- Offline timing with the user's own 150-card deck, 10 simulated minutes as host: worst director frame 6.5 ms -> 1.2 ms, mean
  0.0020 -> 0.0005 ms, Director.cooldown_map 0.046 -> 0.008 ms a call. The engine's occlusion queries cannot be timed offline.
- Tests: logic_test 1124 checks (parse cache: copies, errors, emptying, an edited card; the search in steps: budget, no 10 s gap,
  old points during a refresh and not past their grace, a failed search remembered, the test ring, an error in a step, a cancel),
  positions_test 43 (was 35: budget per step, same answer as at once, players dead or a new level between steps, the 160-point
  stop). LuaJIT 2.1 suite green (80.50%). Lua 5.5: every test passed except appearance_test, which timed out at 120 s while both
  suites ran at once (its coverage file then missing, as on 2026-10-17); the rerun alone was skipped at the user's request.
- Not tested in game yet: see doc 05.
- Same day: /gt_status failed in game ("bad argument #27 to 'format'", user's screenshot). Director.peer_wave_count() returns two
  values, but in the middle of string.format's arguments Lua keeps only the first, so the format was one value short (since the
  custom mods were added to the line). Both counts are read first. New logic_test check calls Director.status() for real (it was
  never called by a test); green on LuaJIT 2.1 and Lua 5.5.
- Same day: after /gt_stop with `tracked=0` (no card enemy alive) Tarot still showed 0.125 ms, +/- 0.157 (monitor report: p95
  0.025 ms, peak 9.5 ms, all `event update`). Offline the stopped host's update is 0.0013 ms and 37 bytes a frame (entry_test's
  real modules with a probe), so the spikes are engine calls or GC steps the monitor bills to the mod; offline cannot tell which.
  Added /gt_perf (core/perf.lua): wraps the update's parts with a QueryPerformanceCounter timer for N seconds (Mods.lua.ffi,
  os.clock fallback), counts the calls the GC ran inside, prints the report, puts every part back (also at unload, and never
  over a function a hot reload put there). entry_test 193 checks (was 180, then 192 with the /gt_status check counted in
  logic_test); LuaJIT 2.1 suite green (80.50%; perf.lua 73.81%, floor 72 added to coverage_policy.json). Not run in game yet.
- Same day: the user's /gt_perf alone in a mission: mod.update 0.018 ms/frame, max 0.18 ms, no call over 1 ms, no GC inside a call.
  The spikes (03:14 log) were in a session with a client. With a peer every send goes synchronously through Realms' ModNetwork ->
  SessionControl -> BinaryNetwork -> a native DLL call (Realms runtime/binary.lua, ffi), billed to this mod; alone there is no
  channel and it returns at once. The host sent its state every second (stopped: the side state), though clients count the
  countdown, the ages and the cooldowns down themselves. Now: sent on a change (compared without those fields), on a marked
  change, or every 5 s (KEEPALIVE); a failed send retries next tick; a joining player still gets the state at once (on_hello).
  logic_test 1134 (9 new: countdown silent, keep-alive, pause at once, stopped side state, failed send, a new game). LuaJIT suite
  green (80.46%). Not tested in game with a client yet.

## 2026-10-19 - Guaranteed hands repeat (feature/guaranteed-repeat)
- The user asked for a "repeat this effect" toggle and a minutes slider for each of the three guaranteed hands: the 12-18 min hand
  with the toggle on and 10 min comes again every 10 min after the first. Built: settings `forced_<kind>_repeat` (checkbox, off)
  and `forced_<kind>_every` (1-120 min, 10) in GrandfathersTarot_data.lua with their texts; core/director.lua keeps the first
  moment (forced_due, random between min and max) and the last guaranteed hand (forced_fired); the next is last + every with the
  toggle on, none with it off (was: a new random min-max moment after each). Options are read at each deal, so a change applies
  in the game; switching a kind off forgets it; a new game starts over.
- Tests: logic_test, the old repeat checks now switch the toggle on (every 1 min); new: off = one hand then nothing planned, on =
  180 s between two hands at 3 min, switched on after the first, every below 1 = 1, kind off/on, a new game. Green on LuaJIT 2.1
  and Lua 5.5 (logic_test); LuaJIT full suite green (80.54%). Not tested in game.
- Same day: version 1.2 at the user's request (catalog/version.lua; the options' name and the handshake follow it). Nexus changelog
  docs/changelog-post-1.2.txt; release zip built from `optimizing` (mods/GrandfathersTarot: the .mod and scripts). entry_test
  checks the version. Not merged to main yet: the user has not confirmed 1.2 in game.
- Same day, the per-frame review with several clients (the user's request): read every function the update reaches on host and
  client and the HUD elements' refresh. Changed: twins/twins.lua (Twins.update: at the limit only the first twin of a frame is
  tried, the rest only age; require hoisted), spawn/tuning.lua (Tuning.update_client: the inbox every 0.1 s, the age still counts
  every frame; update_bosses without a closure per boss), spawn/appearance.lua (the pending lookups without two closures each).
  Kept: the appearance renewal every 5 s (it keeps the clients' 15 s colour lease; one send per client every 5 s), the Blackout's
  light rescan (catches lights the level turns on again), the HUD elements (0.007 ms offline), Effects.update (0.25 s cadence).
  Tests: twins_test (1 navmesh query a frame while full, not 8), logic_test (inbox: none before 0.1 s, once each after, the
  timeout still counted per frame). LuaJIT full suite green (80.46%); logic, twins and appearance green on Lua 5.5. The zip for
  Nexus was rebuilt.
- Same day, after the merge of 1.2 into main: the user asked for both suites on main. LuaJIT 2.1 green (80.46%). Lua 5.5: every
  test passed but core/perf.lua's coverage was 67.86% (floor 72): its QueryPerformanceCounter path was only tested with LuaJIT's
  real ffi. entry_test now gives a stand-in ffi on both runtimes (a cdef that raises as when another mod declared it, ticks
  turned into milliseconds, a zero frequency falling back to os.clock): 195 checks on Lua 5.5, 196 on LuaJIT.
- Same day: the GitHub run of main (d7eb797) failed on luajit21: "perf: with the game's ffi the timer is QueryPerformanceCounter"
  (the CI is Ubuntu: the real ffi has no QueryPerformanceCounter, so /gt_perf correctly fell back to os.clock; appearance_test failed
  only because it runs entry_test). The check now expects the Windows timer on Windows and the os.clock fallback elsewhere. The
  earlier optimizing runs since 8b8d2a1 failed the same way.

- 2026-10-26: the user's client saw a "Warped Trapper" boss bar at 0 (the host's read 363 and 3374), and the Chasers card's
  Mutants (750 percent, about 30k) as 3.6k. Cause: Tuning capped and divided every unit at `NetworkConstants.health_large.max`,
  but each breed's game object has its own health type (only in the network config; the Reaper's breed names its own
  `health_type_override = "health_medium"`), and a special's is far smaller. Now `Tuning.network_health_max_for(breed)`: the
  breed's override, health_large for a Monster (tags.monster), health_small for every other breed (dividing more than needed is
  still exact). Used by the spawn parameter (`health_modifier`, via the Breeds table) and `set_exact_health` / `fit_network`.
  Second finding in the game source: 1.13.3 (2026-10-20) changed `HudElementBossHealth.update` to read
  `ScriptUnit.has_extension(unit, "health_system")` instead of `target.health_extension`, so the layered proxy no longer gave
  the bar its fill (NumericUI still reads `target.health_extension`). The bar's `health_bar_logic.update` is wrapped once per
  logic to take `target._rw_fraction`. Tests: logic_test (per-breed limits, a Trapper at 1000 percent divided by 14 with its
  damage exact, listed in `hl`, the limits read again after `Tuning.forget_network_limits`; the 1.13.3 bar's logic gets the
  layer's fill and is wrapped once). Suites: LuaJIT 2.1 green (80.46%); Lua 5.5 green (83.15%) with
  `--timeout-seconds 400`: appearance_test takes ~143 s with Lua 5.5 coverage, over the runner's 120 s default (the same at
  HEAD before this change). Not tested in game.
- 2026-12-07 (optimizing): game 1.14.0 compatibility. An API sweep of the installed mods against the 1.14.0 scripts (a friend's
  decompile, the public repo was still at 1.13.4) found one Tarot break: `spawn/appearance.lua` `look()` called
  `SmartTagSystem.is_unit_tagged`, removed in 1.14.0 (replaced by `unit_tag_ids`, a list). `look()` runs under pcall in
  `in_sight`, so it would not crash: it warned once and hid every outline. New `is_tagged(tags, unit)` (unit_tag_ids, then
  is_unit_tagged, else untagged). The sweep's other Tarot hit, the twins `MinionDeathManager.die` hook (1.14.0 inserted
  `hit_actor_index_or_nil` after attack_direction), is safe: it reads only `unit` and passes `...`. Tests: appearance_test gains
  three line-of-sight checks (1.14.0 tagged, 1.14.0 empty list, a game with no tag method) and passes on both runtimes; full
  suites in the commit message. Not tested in game.
