# Progress (NOT committed) — updated 2026-10-28 23:06 ET
Live: b1aa711 (pushed 2026-10-28 23:01 ET, Pages built 23:02 ET, live index.html byte-identical). ALL items below are LIVE.

## Original task
- Pythons — done (built, full regression passed 21:23 build)
- Bird fire fix — done
- Northern sea animals — done
- Wizard island moved south (11500,-1500) — done (shots 228, 230)
- Wind wall — done
- Northern buildings destroyable — done

## QUEUE_zack.md items
1 Cerberus — done (shot 231)
2 Kraken still spawns — done
3 Worm safe zones — done (d2 radius bug fixed)
4 No treasury cap + uiAmt — done
5 Stone buildings — done (shots 232/233)
6 Carts faster — done (12s/3/58/0.6/20 vs 22s/2/46/1.1/35)
7 Surplus archer towers — done (shot 234)
8 Stone >100 1/min, crossbow after full-stone reserve — done
9 Wild dragons land — done (shot 235)
10 Wizard dead until death — done
11 Mixed armies — done
12 Medusa — done (shot 236)
13 KO linger 1.3 s — done
14 Lava destroys burrows — done (shot 237; meerkat burrows only)
15 Central citadels — done (shots 238/239)
16 Centred coords L(-4400,-4950) D(-4400,-9100) — done
17 Armies march from citadels — done
18 Egg visible in flight + HUD icon — done (shots 240/241)
19 Fixed health bar width — done
20 All bars fixed width — done
21 Alpha trolls — done (shot 242)
22 Alpha centaurs — done (shot 243)
23 Regular roamers kept — done
24 In armies (alpha from lvl 4) — done
25 Replaced by 26-28
26 Tower invulnerable while wizard alive — done
27 Smash after death — done
28 Magic shield — done (shots 244/245)
29 Isle south of wind wall — done (shot 230)

## Infra / status
- README updated — done
- Perf regression (minimap ground blit 484 ms/frame) — FIXED via cached minimap (q.js), nrperf passes (battle 55 ms)
- /tmp wipe at 22:08 lost the ~70-script test suite; rebuilt nrperf + smoke test
- REAL perf cause found 22:50: alpha troll/centaur tint used live ctx.filter on the main canvas (each shape = filtered layer). Fixed: alpha drawn offscreen, filtered offscreen, one blit (q.js atFx, flag AT_SPRITE_FX). Battle 450->55 ms (live 47). Minimap cache now refreshes only after ground writes. Shots 246/247.
- Checkpoint publish — DONE b1aa711; smoke + nrperf passed on this exact build before push
- Remaining: nothing from the task list. Known nits: Medusa-gaze stone tint on the dragon still uses live ctx.filter (only while petrified, short), 'null' box bottom-centre in headless screenshots exists in 24fe38a too.

## Save compat + loads start at the lair (Oct 29 2026)
- Old 24fe38a saves load cleanly in b1aa711 (level, gold, food, wood/stone, damaged/ruined buildings, burnt trees, fog all carry over; new content present; wizard-defeated flag keeps the north open).
- partSV.js: every load (autosave + slots, old + new) now starts the dragon at the lair spawn (LAIR.x, LAIR.y+150), landed, zero velocity (svToLair). A carried princess goes back to her tower (fresh newGame PR; capture tally not double-counted via G._prCap); a carried egg goes back to its citadel nest (D.nrEgg cleared). Carried gold is banked on load, as before (partGA).
- Tests: /tmp/svt fixload.js (all pass, no errors), smoke (only file:// manifest CORS artefact), nrperf pass. Shots 248-251.

## Oct 29 ~8:00 AM ET — publish #1: hoard raids every 5 min + items 30/31
- Raids: clock-based. Next raid 5:00 after the previous raid ends (Easy 7:00, RAID_CD_EASY), no gold growth needed; tier = current hoard (partRK raidTier). Minimum hoard 100 gold (140 Easy) via raidMinGold(). KA/prince holds unchanged.
- Item 30: NR_WAR_T=180 (3 min). March/result toasts only when nrInNorth(D) (nrWarSay); silent otherwise (G.nrWarQuiet).
- Item 31: trade ship banner/toast/horn only when not in the north (kbSay); G.kbQuiet counts silent ships.
- Tests: raids.js (2nd raid 309 s after raid 1 ended, tier 3 at 600 gold, save/load mid-cooldown), gate.js (no raid <100, raid at 100, none while KA fights), warship.js, smoke, nrperf, fixload. Shots 252, 253.

## Batch 2 (items 32-37), Oct 29 ~8:20 AM ET
- Hydra mini-boss replaces Medusa (3-5 regrowing heads, burn stumps, +50 max HP, edible after defeat, saved mid-fight; old mdDown saves -> Hydra beaten).
- Medusa is a regular dark unit (grey/slow gaze 1.2 s, never deadly, edible, joins dark armies).
- Turrets: bite 32 (was 15), stomp 45 x stompDmg/60 (was 0), fire unchanged.
- Griffin light-side mini-boss (walk/fly, fights dark units within 520, never seeks battles, +50 max HP, edible after defeat, saved).
- Tests q32/q32b pass; smoke (only the known file:// manifest CORS line), nrperf fail [], fixload diff [].

- 45 phone HUD overlap: DONE locally (hudlay PASS 8 sizes; smoke/fixload/nrperf ok); shots 260/261; publishing #3
- Items 61-74 DONE: commit 74c6088 (12:45:51 PM ET), Pages built 12:46:40 PM ET, live cmp ok, shots 280-283 200. Tests t58/t61b/t63/t67/t69/t73, s50, hudlay, smoke, nrperf4 all pass.
- 14:36 ET checkpoint, items 75-89: all code done locally (q.js achievements block, part6/partM title row). t75/t76/t78/t79 passed earlier; t80 ALL PASS (72 defs, hints = constants, 100% explore + all regions reachable, alpha respawn lion 1->2 wolf 3->4 gorilla 1->2 hippo 2/2). t80b: every feast animal (74 keys) eaten through the real bite path. Shots 286-291. README Achievements section added. Final regressions running on /tmp/svt/fix; s50 + hudlay done.
- Items 75-89 DONE: commit 2b4086b (2:50:15 PM ET), Pages built 2:51:03 PM ET, live cmp ok, shots 284-291 all 200. Final regressions on this build: s50 FAILS [], HUDLAY PASS, smoke fail [], nrperf4 fail [] (battle avg 62.61 / p95 69.9), fixload diff1/diff2 [] errs [], t75/t76/t78/t79/t80/t80b all pass.

## 15:06 ET checkpoint: items 90-92 (not yet published)
- 90 (2.5x shortfall) was superseded by 91 before release.
- 91: kbOrder() in partKB.js: the order is worth 25% of the treasury (min 40 gold, always >= the shortfall; if that's unaffordable, the bare shortfall), split evenly by value across the needed goods, and the king pays the value.
- 92: KB_TIERS Small <100 / Medium 100-249 / Large 250-499 / Grand 500+.
  - Ship HP 130/180/240/320.
  - Guards per cart 3/4/5/6 (-1 when there are two carts); archers 0/1/2/3.
  - Escort warships (kind 'kbwar', 200 HP) 0/0/1/2.
  - Save format adds a tier field (ships) and archers+tier fields (carts); old saves load as Small.
- t90 passes (FAILS []); shots 292/293 taken; README updated.

## Items 90-104 DONE: commit 0bf9e32 (4:16:25 PM ET), Pages built 4:17:17 PM ET, live cmp ok, shots 292-305 all 200
- 93/99 Nessie (NSZ 9700,-3500) + all mermaids/floes/rocks north of the wind wall; old saves relocate. 94/95 Nessie edible (food 90, +60 HP); king/princess/guardians never edible. 96 no isle mountains. 97 deep edge fade ~840 px + loch single gradient. 98 storm (0 at 3200 px -> 1 on isle; .35 after wizard; LOW 30 streaks, flash <= .22).
- 100-104 Dark Wizard (Cinder Isle 9700,-9000): shield 525 (no level scaling, Easy x.7), lava 13 / erupt 6 + KB 1300 / bolt 8; +400 gold +50 max HP; edible (+40 HP); achievements Volcano Tamer + Spicy Snack (74 total). Purple triple lava: 3 globs/1 lava, +50% dmg each. Kept through level-ups + saves; fresh new game resets (like wizard flags).
- Regressions on /tmp/svt/fix: nrperf4 fail [] (battle avg 62.88 / p95 74.6), smoke thrown [], fixload diff1/diff2/errs [], hudshot PASS, s50 FAILS [] (274/275 restored), t80 ALL PASS (74), t90/t93/t100 FAILS [], audit3 errs [] (mason next to the princess keep not eaten: pre-existing, live build same; E near the keep is used for the keep).
- Items 105-106 DONE: commit a83daf5 (5:10:25 PM ET), Pages built 5:11:27 PM ET, live cmp ok, shots 304/306/307 all 200.
  - 105: the Dark Wizard no longer gives +400 gold or +50 max health. His reward is now his volcano plus the purple triple lava. Kept: full heal, +40 HP for eating him, +100 gold for the spire. Updated the alert, the Volcano Tamer hint and the README.
  - 106: Cinder Isle volcano: land, then E to drink. Same rules as Mount Cinder (20 shots, 8s cooldown, full message). Kept through save/load and level-ups; a new game resets it. Fix: while the dizzy wizard is on the rim, E now gulps him first (before, E drank lava every time and he could not be eaten with the key). The drink hint stays hidden until then.
  - Tests: t105 / t106 pass; nrperf4 fail []; smoke fail []; fixload diffs []; HUDLAY PASS; s50 FAILS [] (274/275 restored); t90 / t93 FAILS []; audit3 errs []; t80 ALL PASS.

## Items 107-132 checkpoint (8:07 PM ET, not yet published)
- All 107-132 coded in nrsrc (q.js), real build done at 19:31 ET (index.html == /tmp/b3/elb), copied to /tmp/svt/f51 + fix.
- README sections added for 129 (white alpha elephant herd), 130 (ruin stones), 131/132 (sizes); shots 311/312 in shots/.
- Regressions on the real build: t129/t130/tsz/t127/t125/t113 FAILS 0; nrperf fail [] (castle 32.01, battle 50.52 / p95 57.1, cap 52); smoke fail []; fixload errs []; HUDLAY PASS; s50/t90/t93 FAILS []; audit3 errs []; t80 running.
- Next: when t80 ALL PASS, publish 107-132 in one commit, verify Pages + live cmp + shots 302-312.
- Items 107-132 DONE: commit 94b506d (8:16:54 PM ET), Pages built 8:17:47 PM ET, live cmp ok, shots 302-312 all 200. t80 ALL PASS. (251/274/275 regression re-shots also went out: same content, different background.)

## Items 133 + 134 (checkpoint 20:40 ET)
- 133: accessories removed (white alpha elephant blanket/crest/gem, alpha hippo crown, bull nose ring, cavalry saddle cloth, prince's horse caparison+plume, camel-rider camel blanket+tassels, rich caravan camel blankets/tassels/bell/bridle). Alphas: size/colour/scars/tusks/mottling.
- 134: new species rhippo, HR134.per=1 per pond -> hippos 2 -> 4 (1a+1r per pond). t133 FAILS 0 (respawn fix was in the test: dragon starved during the 130 s wait).
- Shots 313 (before), 314 (after), 315 (pond). README section "Natural animals (queue 133 and 134)" added.
- Build current and copied to f51/fix; reg133.sh (reg132 + t133) running.
- 20:47 ET: 135/136 added (q.js end): raidShare flat .25 (old T1 20..T7+ 50%); escaped champion sacks+purse and escaped escorts' purses -> treasury with toast. Before: escaped gold just vanished. t135 FAILS 0. README updated. Rebuilt + copied; full reg133.sh (incl. t133, t135) restarted.

## Checkpoint item 137 (2026-10-29 ~8:52 PM ET)
- q.js: MAPC/mapCastle/mapCastles drawn from an outermost drawMap wrapper; n.js:195 citadel rect removed, label moved right (big map only).
- Sizes: 13 px minimap, 26 px big map, forts x0.75. Lumenspire light, Doomforge dark, Aldric warm stone/gold, Ironhold light, Gorgrim dark. Dragon dot + princess redrawn on top.
- Shots 316 (minimap before/after), 317 (big map after), 318 (big map before). README section added.
- Full reg133.sh running on the final build; publish 133-137 next.

## Checkpoint 133-137 ready, NOT published (2026-10-29 ~9:22 PM ET)
- Full reg133.sh on the final build: all pass (t129/t130/tsz/t127/t125/t113/t133/t135 FAILS 0; nrperf fail [] castle 32.08 camp 46.27 elven 30.62 orc 31.11 battle 47.78/p95 56.2; smoke/fixload/HUD/s50/t90/t93/audit3/t80 pass).
- 251/274/275 restored from the repo copies.
- Publish command rejected 3x by Auto-review ("An error occured while classifying this action"), including the approval retry. /tmp/pub untouched (still 94b506d, clean). Rerun the exact publish command when allowed.

## The user pushed 133-137 as 6a00719 (9:20:27 PM ET)
Pages finished building at 9:21:06 PM ET. The live index.html matches the pushed copy, and shots 313-318 return 200. Queue items 133-137 are marked DONE.

## 138 attack balance: in progress (10/29 night)
- The AB138 block is at the end of q.js (the backup is /tmp/b3/q.js.p137).
- Ship burn context comes from wrapping updShip.
- t138.js and t138chk.py measure the attacks, and t138 has been added to reg133.sh.
- Before/after JSON: /tmp/b3/t138_before.json and t138_after.json. The README table has been added.
- 140/140a are built: G.wzBeat/G.dwDown mean "beaten this level", and G.nrOpen/G.dwKey/G.lavaUp are the rewards. Edits are in g.js and h.js (backups *.p139 in /tmp/b3) plus a q.js block. t140.js passes. t113 was adjusted (backup t113.js.p139). Full regressions started at about 9:50 PM ET.
- Published 138+140 as 32e3930 (9:56:15 PM ET). Pages built at 9:56:53 PM ET, and the live site matches. All regressions passed. Next: 142 arrows.
- 10:01 PM ET: 142 built in q.js (AR142 block: hunter edge arrows cut via poly filter; raid-march/prince-hunt/king-charge arrows in the lair arrow slot). t142 PASS, shot 319_arrows_142_after. Regressions running (reg142.log).

## 10:30 PM ET Oct 29: batch 142-147 built (not yet published)
- 142 arrows, 143 alpha tigers (+ t143 flake fixed: test clears prey; home-walk zone guard only blocks when leaving the zone), 144a KW144, 145/145a/145b BT145, 146 PB146 (+2.5% per repeat wizard win, localStorage dr_perm_v1 + G.pb146), 147 TX147 (horse taxmen, 2x speed, dismount on fire/stomp).
- Tests: t143 PASS x6, t145 PASS, t146 PASS (18 checks). Shots 319, 320, 321 (+ _zoom).
- README updated (138 table now 3 columns, 144a/145/146/147 sections). Backups /tmp/b3/q.js.p145a, q.js.p145b.
- Next: full reg133.sh, restore 251/274/275, publish one commit, post-checks, mark DONE.

## 10:42 PM ET checkpoint
- 147a-147e (bolt to castle, cap 4/2, regions E/N/S/desert), 148/148a/148b (tiers work 4x / market 2.5x / house 1x), 149 (merchant ships 36) built in q.js (backup /tmp/b3/q.js.p147). t147.js PASS (16 checks), added to reg133.sh line 16.
- Full reg133 regression started 10:41 PM ET -> /tmp/b3/reg_all.log (REGDONE). Do NOT build during it.
- Next: publish 142-149, then Vikings 141 (all modes; 141n hard bits via hook). Hard mode 139 stays on HOLD (parent 10:39 PM).

## 10:56 PM ET checkpoint
- 147f-h(-fix) added to q.js (no 30-coin stop cap; areas ranked by total, richest first; credit only at castle - verified). t147f PASS, t147 PASS, t143 3/3 PASS (earlier one-off fail was a flake).
- Rebuilt, copied to f51/fix; full reg133 restarted 10:54 PM (adds t147f). Next: publish 142-149 + 147f-h, then Vikings (141), then hard mode (139) per 10:46 steering.
- 23:26 ET: 996b0e0 published (142-149+147f-h), Pages built 23:24:50 ET, live match, shots 200. Viking code appended to q.js (backup q.js.p149pub); testing next.

## Checkpoint 11:58 PM ET Oct 29 - Vikings (141) built, regression running
- Fixed: hire loop hires all owed ships at once; crew corrected to 18 (10 warriors, 5 throwers, 2 berserkers, 1 chief on a bear) per 141a/141c; landed units no longer "board" a missing ship; rebuild waits for stragglers (max 25 s); the formation anchor hops water so longship crossings complete; drawViking colour index crash fixed (vkc 0-2).
- t141 PASS (24 checks). Shots 322, 322b, 323 (+zoom), 324, 325, 325b (+zoom), 326 copied to shots/.
- README Viking section and ship rows added. reg133.sh now includes t141. Full regression started 11:53 PM ET.
- Next: restore 251/274/275, publish "Queue 141", verify the live site, then hard mode (139).

## Checkpoint 12:45 AM ET Oct 30 - Vikings live; 147i/147j/147k built, regression running
- Vikings (141) published as 538d3af at 12:24 AM ET; Pages built 12:25 AM ET; live index.html matched; shots 322-326 return 200.
- 147i: hat sits on head (mounted and on foot); collectors always mounted (2 s remount after fire/stomp, loads always mounted). Zoomed shots 331 (before) / 331b (after).
- 147j: one area per trip, re-ranked each trip, retires when region is empty. 147k: borrowed escort stays and fights when he bolts, rejoins patrol after dragon is 700 px away for 3 s.
- Tests: t147i PASS, t147jk PASS, t147/t147f/t146 updated and PASS. Added to reg133.sh. Full regression started ~12:40 AM ET.
- Next: publish "Queue 147i-147k", verify live, then hard mode (139) from /tmp/b3/hm139.js.

## Checkpoint 1:20 AM ET Oct 30 (Viking follow-up batch + hard mode)
- In q.js: 147i/j/k, 141aa/ab, 150/150a, 147l, 147m(+fix), 151(+fix, silent), 152 (wave banner, horn and shake suppressed in a spawnWave wrapper). Built and copied to f51/fix.
- Tests: t151.js (147l/147m/151/152) PASS; t141ab fixed (fantasy-edge search) PASS; mm150 shots final (harness fix: last=0 after fake frames, so the arc "Oops" was a harness negative-dt artifact) -> shots 332/332b/332c/332z/333.
- Hard mode in /tmp/b3/hm139.js: + 139s (tax 30 s), 139t (rescue chase 5 s vs 6 normal/7 easy, rides horse at 145 vs 115), 139u (dizzy 20 vs 30). t139tu.js PASS on /hm; shot /tmp/hm/shots/334_hard_king_rides_horse_139t.png.
- README sections added for 141aa/ab, 147l, 147m, 151, 152, 150/150a. Full regression reg133.sh running (started ~1:17 AM).
- Next: regression results -> restore 251/274/275 -> publish Viking follow-up -> hard mode append + regression + publish.

## 2:15 AM ET Oct 30 — Viking follow-up batch PUBLISHED
- Commit a919ccf (2:13:42 AM ET). Pages built a919ccf at 2:14:28 AM ET; live index.html identical; shots 331/331b/332/332b/332c/332z/333 all 200.
- Full regression all PASS (t143 failed once on guardHit 0 — timing flake; re-ran 2/2 PASS on the same build).
- Next: hard mode (139 + q/r/s/t/u) into q.js, tests, regression, publish.

## 2:18 AM ET — hard mode merged
- Backup /tmp/b3/nrsrc_pre139/. Appended /tmp/b3/hm139.js (139 a–p, q, r, s, t, u) to nrsrc/q.js; built, syntax OK, copied to f51/fix.
- t139, t139q, t139tu, t139s (new: normal 40 / easy 55 / hard 30 s, cycles measured 40/55/30) all PASS on the merged build. Added to reg133.sh.
- Shots 327–330, 328b, 329b, 334 copied to shots/. README "Hard mode (queue 139, selectable)" section inserted.
- Full regression started 2:17 AM.

## 3:20 AM ET — regression #1 after hard-mode merge: 2 failures, fixed; regression re-started
- t145 "hard80": old placeholder expected hard mode to eat an 80-HP knight whole; 139b now requires biting first (24 dmg → 56 HP, not eaten). Updated test expectation (backup t145.js.pre139). PASS.
- t141 flaky (1 in 7 runs: ship stuck spinning because a randomly placed octopus circle sat on the route; 1 in 7: 35 of 36 Vikings ashore). Real fix in q.js 141aa: vkSlide() — blocked ship slides along the circle edge toward its waypoint (backup /tmp/b3/q.js.preslide). Forced test t141s.js (octopus parked on route at 8 spots): before 0/7 reach berth, after 5–6/8, never inside the circle. Added to reg133.sh + README note.
- Rebuilt, syntax OK, copied f51/fix. Full regression re-started ~3:20 AM.

## 3:48 AM ET checkpoint (hard mode publish)
- Regression #2 finished (REGEND/ALLDONE 3:45 AM). Everything passed except t141 at "castle hit -> defend landing".
- Cause: the test, not the game. (a) A Viking who lands at the water's edge takes the longship ferry, so he is briefly off `units`. The test now counts longship cargo as ashore. (b) Once in 14 runs the octopus sat on the river mouth and ship 0 held outside its circle for 200 s, as designed. The t141 pathing check now sets the sea-boss radii to 0 while sailing (t141s still covers boss avoidance). Backup: t141.js.preferry.
- t141 re-run: 12/12 PASS. Next: restore 251/274/275 and publish.

## 3:51 AM ET: HARD MODE PUBLISHED
- Commit 1b785dd (3:48:06 AM ET). The Pages build finished at 3:48:57 AM ET, the live index.html matches /tmp/pub, and shots 327/328/328b/329/329b/330/334 return 200.
- QUEUE 139 items are marked [DONE 1b785dd]. Neither QUEUE nor PROGRESS was committed.

## 6:40 AM ET: queue 153 (minimap blue side strips)
- In q.js, the MM150 drawMap wrapper used to fill the frame with #1d3a5c. It now stretches the map to fill the frame (ctx.scale k=frame/map, about 1.18x). The big map had no strips. Backup: /tmp/b3/q.js.pre153.
- Built; syntax OK; copied to f51/fix. Before/after shots are shots/335*. README has a new section. reg133 started at 6:33 AM.

## 8:05 AM ET: queues 154-161 + 160d ready, final regression running
- 160d: wood and stone each get their own order (25% of the treasury at the time of that order) and their own 45 s cooldown. If both are low: wood 25%, then stone 25% of the rest. t160 PASS with new 160d checks.
- 156b fix: viking ships following a path now refuse a step onto land and slide along the coast instead (they used to swing their hull over the shore while turning). t156 PASS (long sim: 0 ships on land).
- t141 longship check is now a swim check (156j removed the longships). reg133 now includes t154/155/157/158/160/156.
- README has sections for 154-161. Shot 336 (154) still to take after the regression.

## 2026-10-30 8:48 AM ET: 153-161 + 160d final regression done
- reg133 + reg112 ran. Failures were: t156 long sim (a rebuilt garrison ship was launched on land, fixed with a vkLaunch water check), t158 (old flee metric) and t147 (taxman stuck at Mirror Lake, fixed with the 158b detour). t90 checks the old 90-92 cargo rules, which 160/160d replaced, so it is superseded by t160.
- Built 158b, the 156b launch fix and a null-toast guard. Reran t156, t147, t158, t157, t155, t160, t154 and t141: all PASS. Shots 336, 337, 338, 339 and 339b were retaken.

## Batch A progress (Oct 30, 3:42 PM ET)
- Build = tags 160efg 167a 3205 3212 3476 3514 (bb.sh), on top of 8eab9f7. Includes 184a (as184Safe: AS184.anytime) + 183b (gamepad mm183Chk after pollPad; was instant new game on pad Back/A at game over/pause). README batch: /tmp/bt/readme/README.A2.md.
- t183.js updated for 184a (pass on xA2 build 14:58). New t172p.js (pad Select/pause/game over) PASS.
- t143 idx7: passes on Batch A; on full build intermittent; full build also fails allAlpha (from 176) and lv3 (from 188) -> update t143 in those batches.
- Regression rerun started 15:10 (outputs /tmp/b3/rg_*.txt; prev run rgA1/). Next: tlevel desktop+iPhone normal+hard, publish, verify.
- 16:02 tlevel desktop+iPhone normal+hard: FAILS 0 (bA2_tlevel.txt). regh1 done; regh2 running.
- 16:16 regression rerun clean (only known: t141 ship, t139 139v, t151 147l-as-M; t147 nav timeout passed rerun). t143 PASS. Publishing.
- 16:16 PUSHED ea25c0d; full README restored. Next: verify Pages + live.
- 16:27 Pages built (16:21 ET), live cmp match, live t172p/t143/t183 checked. Batch A DONE.

## Bite batch (started 4:28 PM ET) on top of ea25c0d: 173/173a, 191/191a, maybe 146a/b, 193
- 16:32 ET: 191/191a, 146a/b, 193 written as q.js blocks 3724/3755/3770; built with tags 160efg 167a 173a 3205 3212 3476 3514 3261 3724 3755 3770
- 16:36 ET: t191.js written (191/191a/146a/b/193, FAILS 0); t146 updated for 146a/b (PASS); t191 added to regh2. Starting full regression.
- 17:19 ET: full regression done (regh1+regh2+t191+t173): all as baseline; t146 nav timeout -> rerun PASS; t155 one ellipse negative-radius (ripple) flake -> rerun PASS; t151 147l/t139 139v known. Starting tlevel.
- 17:29 ET: tlevel desktop+iPhone normal+hard FAILS 0 (bB_tlevel.txt). Batch shots: q191a_one_bite_four_villagers_deer_beside_safe, q146a_attack_up_pill_normal, q193_burning_villager_doused_in_water (no errors; earlier Oops banner was a hand-spawned pen-less test animal, not game code). Publishing.
- 17:29 ET: pushed 38be932 (17:29:24 ET). Full README restored. Verifying live.
- 17:35 ET: LIVE VERIFIED 38be932 — Pages built 17:30:19 ET, live index cmp SAME, live t191 FAILS 0, t173 FAILS 0, t146 PASS, t183 FAILS 0. Bite batch DONE; stopped per instructions.

## Difficulty batch (started 5:35 PM ET) on top of 38be932: 141ac-af + 141ag, 176, 177, 182
- 17:36 ET: picked items (blocks 3080, 3313, 3318, 3331, 3409); 180/180a left out (its hitbox uses 174's sz174Ext → goes with 174). Building.
- 17:43 ET: built (tags +3080 3313 3318 3331 3409). tdiff.js (141ag/176/177/182 + 40 s play per mode) FAILS 0; t141 updated for 141ag cooldown (VK141.cool+1) → all 24 ok (it crashed on the old build); new t141m.js (milestones/cooldown per mode) FAILS 0.
- 17:50 ET: found 176 issue: tiger alpha lost its +25/50% after loading a save (tgMake rebuilds health; the al176 mark stayed). Fixed in q.js 176 block (tgMake wrapper clears the mark so the next scan re-applies; also covers level change). Block line numbers after 3318 shifted +2 → tags now 3333 (177) 3411 (182) 3478 3516 3726 3757 3773. New t176s.js (save/load keeps alpha HP within 1 HP rounding, normal+hard) FAILS 0. t143 allAlpha updated to expect the 176 factor (backup /tmp/bt/t143.js.bakdiff); t143 guard/intruder/goesHome checks are flaky on the live build too (seen failing on baseline), passes on rerun.
- 17:50 ET: full regression started (regh1+regh2; tdiff/t141m/t176s added to regh2; previous results saved in /tmp/b3/rgC).
- 17:51 ET: batch README written (/tmp/bt/readme/README.D1.md = live README + 141ac-ag hiring text, hard table row, 176/177/182 sections); full README saved /tmp/bt/readme/README.full.diff.md.
- 18:02 ET: regression partial: t129 failed only on the elephant alpha HP numbers (now x1.25 from 176: 225/259/293/326/360) → updated t129 expectations (backup /tmp/bt/t129.js.bakdiff), will rerun. t141 'escort' failed once (passed earlier on this build) → rerun after. t154 navigation timeout → rerun.
- 18:26 ET: resumed after interrupt. Reruns done at ~6:21 PM: t141 PASS, t154 PASS. t129 rerun must use HDR=./hdr90 (plain run hits old /el/ build); t129 now sets normal mode explicitly.
- 18:37 ET: regression complete. t129 (HDR=./hdr90) PASS, t141/t154/t143 PASS on rerun, tdiff/t141m/t176s PASS; only known baseline failure t139 139v (same in rgC). tdiff 182 block check lengthened to 40 s game time (was 10 s, flaky); its shots now go to /tmp (backup /tmp/bt/tdiff.js.bak182).
- 18:37 ET: screenshots done: shots/q182_king_golden_shield_block.png, q182_king_golden_shield_carry.png (s182.js, hard), q176_alpha_elephant_normal.png (s176.js, 225 HP). q176 image added to README 176 section (D1 + full). No worm shot. Follow-up: sand worm chomp float text still says "-5" (hard-coded in partD.js line 64), real damage 7.5/8.75; not changed in this batch.
- 18:37 ET: starting tlevel (desktop+iPhone, normal+hard).
- 18:41 ET: tlevel FAILS 0 (desktop+iPhone, normal+hard; bD_tlevel.txt); qlevel_win shots moved to shots_hold. partNR.js rebuild check identical. Publishing with batch README.
- 18:42 ET: pushed d6832cc; full README restored.
- 18:48 ET: live verified: Pages built d6832cc 18:43:09 ET, live index.html == pushed. Live tests: t176s/t129(HDR=hdr90)/tdiff/t141m FAILS 0; t143 (guardHit/intruderHit) and t141 (escort) known flakes failed once, PASS on rerun. Batch done; stopping.
- 18:48 ET: NEW BATCH on d6832cc: worm chomp label (partD:64) + 187/188/188a/188b boss scaling. Starting.
- 18:50 ET: q.js edits (backup /tmp/bt/q.js.bak188): 188 block no longer wraps cbAttack (G.lvl=1 during a call that can kill the dragon); instead divides out the partNR:924 +6%/lvl for cerberus (it double-counted with LVS hook). New end block 3791: worm labels show real damage. Built tags in /tmp/bt/tagsE.txt (191=3731,146a=3762,193=3778 shifted).
- 6:54 PM ET: t188c fixed (FAILS 0), t143 updated for 188b (normal lv3 frozen, hard grows) PASS, t188/b/c added to regh2; full regression started
- 7:46 PM ET: regression #1 done. Found real bug: t176s hard - elephant/bosses spawned during newGame got L1 values on hard (G.hard set only at end of newGame). Fixed lv188H fallback to HM.force/HARD. Tags now shifted (3733 3764 3780 3793) in /tmp/bt/tagsE.txt; rebuilt. Updated old tests for 188b design: t113 (escort cap mode-aware), t127 (normal flat + hard old values), t129 (normal flat, hard 270..432), t139 139i/139f, t145 King normal flat. Backups /tmp/bt/*.bak188. All pass (139v baseline). Regression #2 started.
- 8:00 PM ET: NEW item 194 queued for NEXT batch (hard only, per level compounding: troops +1% hp/+5% atk; alphas +5% hp/+10% atk on top of 176). Not in this batch.
- 8:36 PM ET: regression #2 matches baseline (139v/t151 baseline; t141, t154 flakes pass on rerun); tlevel FAILS 0 desktop+iPhone normal+hard; worm label shots q177_worm_chomp_label_normal/hard.png. Publishing.
- 8:36 PM ET: pushed ce2afdf; full README restored.
- 8:48 PM ET: Pages built ce2afdf 8:37:19 PM ET; live cmp match. Live: t188, t188c, t143, t129(HDR), t176s FAILS 0; t188b 1 flake (patrol L1 count 4 vs 6) then 2x pass; tdiff 1 flake (182 king attacked 12x while blocking) then 2x pass. STOP. Next: item 194 (hard troops/alphas per-level).
- 8:49 PM ET: START batch F on ce2afdf: 194/194a hard troop/alpha per-level scaling + King 182 attack-while-blocking bug.
21:14 batch F: built 182b(3803)+194a(3813) on ce2afdf tags in /tmp/bt/tagsF.txt
- 21:39 ET batch F: t194 PASS (hard L5 troop hp x1.0406 atk x1.2155, alpha hp x1.2155 atk x1.4641; normal/easy unchanged). t182b PASS after test fix (bolt counter baseline). tdiff PASS (King-only attribution: 0 King attacks while blocking; the old 12 were ordinary knights). t129 expectation updated for 194a alpha hp (270,327,387,454,525). Full regression running (regh1+regh2, t194/t182b added to regh2). README sections drafted in /tmp/bt/readme/sec_F.md.
- 21:56 ET: regh1 done. t129(HDR) FAILS 0 with 194a expectations. t143 guardHit failed 2x under regression load, then PASS 2x standalone (71/8.4, same as live; probe shows identical tiger behaviour) = known load flake. Waiting for regh2 (t80...).
- 22:23 ET: full regression done = baseline (139v, t90 test-script TypeError both baseline; t143 load flake passes standalone 2x; t129 passes with 194a numbers). tdiff 2 extra runs: 0 King attacks while blocking (5 blocks each). Starting tlevel.
- 22:42 ET: tlevel FAILS 0 desktop+iPhone normal+hard. Publishing batch F.
- 22:43 ET: pushed ec33771 (10:42:55 PM ET); full README restored (with 194a/182b).
- 22:55 ET: Pages built ec33771 10:43:40 PM ET; live cmp match. Live: t194, t182b, tdiff (0 King attacks while blocking), t176s, t129(HDR) FAILS 0. t143 guardHit intermittent on live (known timing flake, 800 ms load wait; probe on live passes 3/3, local passes 4/4; 194a does nothing in normal). STOP. Next: batch 195 crossbow rework + 196b/196c.
- 22:56 ET: START batch G on ec33771: 195/195a-c crossbow rework, 196b/c weaker regular troops, 197 viking hire cost, 198 iPhone portrait menu (last).
- 23:04 ET: G: q.js block 3848 (195 flying-only leader crossbows + 196b/c weaker regular troops + 197 hire cost) + tags 139w 3002; 3813 m>1 -> m!==1. tagsG.txt. t195/t196 new FAILS 0; t139 (D.mode air) + t182b (air) edited. Next: 198 iPhone menu, then regression.
- 23:2x ET: t198 OK (desktop harness errors pre-existing in live F too, filtered to menu errors); regression G started; README G sections drafted /tmp/bt/readme/G.md
- 23:36 ET: regh1 done; t141 (197 cost expectations) + t157 (dragon flying) updated and PASS on rerun
- 23:45 ET: crossbow shots q195_* (+ _zoom) done; tlevel running, regh2 still running
- 23:57 ET: regh2 done = baseline + t195/t196/t198 FAILS 0; tlevel FAILS 0 desktop+iPhone normal+hard. Publishing G.
- 23:59 ET: PUSHED 2bea157 (23:57:11 ET), Pages built 23:58:01 ET, live index cmp OK; live t195/t196/t198 running; full README restored + G
- 00:01 ET Oct 31: live t195/t196/t198 FAILS 0. Batch G done, reported.
- 00:05 ET Oct 31: batch H started on 2bea157: 185-185g (walk/sprint/swim ramps, tail swim) + 178 (no NPC starvation); 181 deferred (broad tuning)
- 00:12 ET: H = tag 3567 (185-185g, written+tested earlier, unshipped) + 178 audit (no NPC hunger damage exists; t178h test). Built tagsH.
- 00:08 ET: t185+t178h pass local (FAILS 0); screenshots q185g_swim_tail_*; full regression started
- 00:41 ET: regression running
- 01:04 ET: regh1 done, tlevel H 4/4 FAILS 0; regh2 still running
- 01:30 ET: regh2 done. t185 desktop swim flake (rerun FAILS 0). t156 berth fails 2x on H (2565/2571px) - checking on live G
- 01:40 ET: t156 berth: live G pass; H 2 fails, 1 pass (dbg) -> measuring flake rate
- 01:43 ET: H t156 berth 3/5 fail (ship stuck circling ~9100,5250 with path len 2). Running 4x on live G
- 01:53 ET: live G t156 also fails 1/4 (stuck 446px) -> pre-existing ship pathing bug; H 3/5. Investigating stuck-circling fix
- 02:05 ET: stuck ship = blocked from its post by a sea-boss no-go circle (squid/octopus wander); confirming. Not 185/178 code (no ship refs)
- 02:11 ET: confirmed octopus no-go circle over route corner (bosses wander randomly; G fails too). t156 now parks sea bosses during the return phase (backup /tmp/bt/t156.js.bakH). Running 5x H vs 5x G
- 02:24 ET: t156 (bosses parked) 3/3 H PASS, 3/3 G PASS; runs 4-5 going
- 02:33 ET: live G also stalls 1/4 (orbit near 9300,3380) -> pre-existing ship pathing stall; H 3/5. Tracing waypoints.
- 02:39 ET: H runs dbgC/dbgD passed (H now 3/7 fail). Path = corner(9150,4950)->berth(9115,3000). Running 4 more H w/ stall snapshot
- 02:49 ET: 4 more H pass -> H 3/11 fail vs G 1/6; G stall seen too. 4 more G runs
- 03:00 ET: G 1/10 fail, H 3/11 (not significant; 3567 has no ship/vk/random refs). Hunting an H stall snapshot (up to 8 runs)
- 03:13 ET: H 8 more pass -> H 3/19 vs G 1/10 = no worse (pre-existing stall, octopus zone). Pushing.
- 03:15 ET: t156 (bosses parked) passes on H. PUSH BLOCKED by Auto-review -> stopped, reported. Live still 2bea157.
- 03:46 ET: pushed 4cce446 03:45:25 ET, Pages built 03:46:26 ET, live cmp OK. Full README restored + H. Live t185/t178h running
- 03:53 ET: live t185 FAILS 0, live t178h FAILS 0. Batch H done; stopped.
- 03:54 ET: batch I started on 4cce446: 175 pythons + Viking ship boss-circle stall fix (+ maybe leftovers)
- 03:57 ET: batch I code: tags 3339(175+179) 3170(165a) 3895(new 156s ship stall fix); built; running tvk156s + t175
- 04:12 ET: batch I per-item tests pass (t175, t178+179, t165a, tvk156s; live H fails tvk156s B/D = proof); t156u (no boss parking) 2/2 pass. Full regression started
- 04:39 ET: regression running
- 04:53 ET: regh1 done (ok vs baseline; t143 known flake, t80 nav timeout rerun PASS); regh2 died after tdiff, running remainder regh2r.sh
- 05:34 ET: regh2r done (all ok except tvk156s D: octopus parked on berth 300s -> ship waited forever). Added park-outside-after-20s fallback (VH156.waitMax), rebuilt; tvkdbg 16/16 ok; rerunning tvk156s + t141s
- 05:34 ET: setsid runI.sh: tvk156s, t156u, t156, tlevel -> /tmp/b3/rI_*.txt, bI_tlevel.txt, marker rI_done
- 05:45 ET: runI: tvk156s PASS, t156 PASS, t156u FAIL (ship parked 966px from post: park fallback stranded it). Added vh156Unpark (anchored ship sails home when berth clears) + tvk156s C2 unpark check. Waiting for tlevel (old build) before rebuilding.
- 05:53 ET: rebuilt with unpark (syntax ok). setsid runI2.sh: tvk156s,t156u,t141s | t156,tvkdbg,tlevel -> /tmp/b3/rJ_*.txt, bI2_tlevel.txt, marker rJ_done
- 05:57 ET: runI2 part A: tvk156s PASS (C2 parks then unparks, docks 11s after release), t156u PASS, t141s PASS, t156 PASS. waiting tvkdbg+tlevel
- 06:04 ET: all green (tvkdbg 16/16, tlevel 4/4 FAILS 0). pushing batch I
- 06:05 ET: PUSHED 83d3d80 (06:05 ET). verifying live
- 06:10 ET: LIVE verified: pages built 83d3d80 06:05:53 ET, cmp match, live t175/t165a/tvk156s PASS. Batch I done.
- 06:13 ET: BATCH J (199 HIGH gfx) started. old build saved /tmp/svt/o199. 199 block q.js line 3941; tags /tmp/bt/tagsJ.txt; q.js backup /tmp/bt/q.js.bak199

- 06:30 ET batch J (199): first ident run showed LOW/MED mismatches -> traced to test nondeterminism (first scene after page load is not deterministic; lazy init). Added warm-up scene in t199 open(); with warm-up old==old2==new on LOW/MED. Found pre-existing croc bug (ripple ellipse negative radius throws, frame stops drawing; happens in old build too) -> guarded drawCroc (try/catch, CROC_ERR counter) appended in 199 block. Toned down volc/fant grades (too muddy). Next: ident desk+iph (running), rebuild, shots, perf, regression, tlevel.
- 06:44 ET: perf v1 FAILED (+5 ms/frame: two full-screen composite passes, soft-light grade + screen sun). Reworked: grade+sun baked into the vignette image (GX.vigH swapped in for GX.vigF during base gfxPost on HIGH by day) -> no extra pass. perf now desk worst 1.10, iph worst 1.04 PASS. ident desk 15/16 identical (1 nondeterministic in old), iph 16/16 identical. Fireflies boosted. Rebuilt; running run199f.sh (ident+shots final, marker r199_fin_done) and runJreg.sh (regh1+regh2, markers rgh1_done/rgh2_done). Baseline rg copies in /tmp/b3/rgbase_preJ. J.md written. Next: tlevel, push.
- 6:51 AM ET: found forest_night bug (H199.lt not reset on new game -> dt=0, particle/grade fade stuck). Fixed (dt snaps when G.t goes back), rebuilt f51. Killed old regression; runJall.sh started: ident+shots || regh1+regh2, then perf desk/iph, tlevel. marker /tmp/b3/jall_done
- 7:06 AM ET: 199 ident desk PASS, shots done (forest_night fireflies now visible). iPhone ident LOW/MED castle/desert flaked: old build vs itself also differs under load (regression running in parallel) -> rerun quiet via runIdq.sh after jall_done (marker idq_done, r199G_ident_iph3/desk3).
- 7:27 AM ET: PARKED 199 (Zack: item 200 first). 199 q.js saved /tmp/park199/q.js.199final (+tagsJ, J.md, shots s199, results, t199 tests). Remaining for 199: quiet iPhone ident rerun, full regression, perf, tlevel. q.js restored to batch I (/tmp/bt/q.js.bak199).

## 07:39 AM ET: item 200 (queue 200-200g) under way (199 parked in /tmp/park199)
- q.js block "queue 200-200g" at line 3942 (tag 3942). Tags in /tmp/bt/tags200.txt (tagsI + 3942). Backup before 200: /tmp/bt/q.js.bak200.
- Main Menu: 6 rows (New game, Mode, Settings, Continue, Load game, Achievements), same band height (30 px pitch). Continue = newest save.
- t200.js (/tmp/b200) PASS on desktop and iPhone. Shots in /tmp/b200/sh/q200_*.png.
- Running: /tmp/b3/run200.sh (regh1+regh2 -> r200_rg_done, tlevel -> b200_tlevel.txt, r200_tl_done). Then cmpJ.sh, then push.

## 09:03 AM ET: item 200 PUSHED and LIVE: f03768c (pushed 9:00:58 AM ET, Pages built 9:02:21 AM ET, live index.html identical)
- Pre-push: t200 PASS desktop + iPhone; tlevel desktop/iPhone normal/hard FAILS 0 (b200_tlevel.txt); regh1+regh2 vs rgbase_preJ: only known perf flake (31 vs 30);
  t143/t151 now PASS; t155 load-timeout rerun PASS; t173/t178h PASS.
- t183 (iPhone) and t80 tapped/selected the OLD 5-row positions. Updated copies with the 6-row layout: t183_200.js FAILS 0, t80_200.js ALL PASS. Use these from now on.
- Live: t200 PASS desktop + iPhone on the live URL.
- README restored: README.full.diff.md + 200.md. Next: batch J (199) from /tmp/park199 (re-append the 199 block after the 200 block; tags = tags200 + new tag).

## 09:04 AM ET: batch J (199) resumed on top of live f03768c
- q.js: 199 block appended after the 200 block (header line 3996). Tags: /tmp/bt/tagsJ2.txt (tags200 + 3996). q.js before 199: /tmp/bt/q.js.f03768c.
- OLD for the t199 comparisons = /tmp/svt/o199/index.html = live f03768c (previous o199 saved as /tmp/park199/o199_index_preJ2.html).
- Running /tmp/b3/runJ2.sh (log runJ2.log). Phase 1 ident (rJ2_ident_done), phase 2 shots + regh1/regh2J (rJ2_shots_done, rJ2_rg_done),
  phase 3 perf (rJ2_perf_done) + tlevel bJ2_tlevel.txt (rJ2_tl_done), all done: rJ2_all_done. regh2J uses t80_200/t183_200.
- 09:10 ET: shots desk/iph PASS. Launched runJ2id.sh (patched deterministic perf.now identity rerun, iph then desk; markers rJ2_ident2_iph_done, rJ2_ident2_done) alongside regression lane.
- 09:13 ET: iPhone ident still nondeterministic with det perf.now (same 6 LOW/MED castle/desert scenes, old vs old). Added: in ident mode each scene clears GX.chunks/baked/warm first (same for old and new). Relaunched runJ2id.sh.
- 09:21 ET: found ident flake source: real title rAF frames before takeover (+ Date.now per-call counter). t199 ident now blocks real rAF from doc start, Date.now/perf.now follow test clock; old x3 runs identical on iph. f51 vs o199 desk low desert/castle pixel-identical (diag). Relaunched runJ2id.sh.
- 09:25 ET: ident rerun PASS desk+iph (all 16 LOW/MED scenes identical to live, 8 HIGH changed, deterministic). Waiting on regression then perf/tlevel (runJ2 phase 3).
- 09:54 ET: resumed after interrupt. runJ2 still running (regh2J at t141m, 23/39). Launched runJ2m.sh (t173, t178h; marker rJ2_manual_done).
- 10:10 ET: regression done. cmpJ DIFFs: t155 (drawSeaLow ripple negative radius thrown, base code), t156u (ship post 812px), tvk156s (sea boss homeward), t185 (iphone hard swim speed); t80 fine (baseline was crash). t173/t178h FAILS 0. Launched runJ2r.sh: reruns on new then live after perf (markers rJ2r_new_done, rJ2r_done).
- 10:25 ET: perf PASS (worst HIGH ratio desk 1.11, iph 1.10). tlevel FAILS 0. Reruns: t155 PASS new / FAIL live (ripple throw = pre-existing flake), t185 PASS new / FAIL live (flake), tvk156s PASS both, t156u FAIL new (156b ships on land 147) / PASS live -> runJ2u.sh 3x each (marker rJ2u_done).
- 10:30 ET: t156u 3/3 PASS on new and live (flake). All green. Copied 32 q199 shots to $D/shots, J.md perf wording corrected, README = pub + J. Pushing.
- 10:32 ET: pushed 296877e 10:30:43 ET, Pages built 10:32:10 ET, live cmp OK. Live ident desk+iph running (marker rJ2L_done).
- 10:34 ET: live t199 ident PASS desk+iph (LOW/MED pixel-identical to f03768c in all 16 scenes, HIGH changed, H199 no errors). README restored to full.diff + J. Batch J DONE (296877e). Stopped.

## 10:39 AM ET: batch K started (174 + 180/180a) on top of live 296877e
- Finding: 174 and 180/180a are NOT live (live partNR has no sz174/BER180; the local README.full.diff.md carries draft sections for many never-shipped items: 162-169,174,180,181,186). Blocks exist in q.js: 3289 (174), 3392 (180/180a). Plan: tagsK = tagsJ2 + 3289 + 3392, after a conflict review against live 175/179/191/199/croc fix.
- 10:50 AM ET: conflict review done. Fixes in q.js (no header line shifts): 174 skips coiled 175 pythons (coils stay on the tree during lunges); 174 bite add path also respects dgInv/TG_NOBITE/PRN.noBite/princess; 180a extra charge skipped when dead or crew in furlret. Built tagsK (/tmp/bt/tagsK.txt) syntax ok. o199 baseline = live 296877e.
- tK.js (174+180/180a, easy/normal/hard) FAILS 0, no page errors. Shots: q174_lineup_{before,after}_{desktop,iphone}.png (sK174.js, 174-only toggle), q180_berserker_vs_viking_{desktop,iphone}.png (sK180.js, canvas toDataURL). Old q180_berserker_vs_viking.png removed.
- 10:50 AM ET: launched /tmp/b3/runK3.sh (regh1+regh2J || t173,t178h; then tlevel; then cmpJ). Markers rK_rg_done, rK_manual_done, rK_tl_done, rK_all_done.
- 11:14 AM ET: t173/t178h FAILS 0. regh1 nearly done, then regh2J; README draft /tmp/bt/readme/K.md written.
- 11:25 AM ET: resumed after interrupt. runK3 still alive (regh2J at t154), nothing to rerun yet.
- 11:51 AM ET: regh2J still running (rg_t80.txt).
- 12:14 PM ET: regh2J at t182b.
- 12:15 PM ET: resumed; runK3 alive, letting it finish.
- 12:36 PM ET: runK3 done. tlevel FAILS 0, smoke ok, t173/t178h ok. cmpJ DIFFs: perf cap (known flake), t141 escort, t172p nav timeout, t175 uncoil, t188b patrol size. Launched runK4.sh (new vs o199 live reruns; marker rK4_done).
- 12:46 PM ET: reruns: t141/t172p/t188b/t175 PASS on new; t175 uncoil FAILS on live too (flake). All green. README = pub + K. Pushing.

## Batch K DONE (2026-10-31)
- Pushed ac97e7e at 12:46:38 PM ET; Pages built 12:48:38 PM ET; live index.html cmp matches the build; live tK.js FAILS 0, no page errors (12:49 PM ET).
- README.full.diff.md: old 174/180 draft sections replaced by K.md.

## 12:51 PM ET: batch L started (190 prince-level win condition) on top of live ac97e7e
- 190 block already in q.js (line 3649), never live. Reviewed against base: prState only pending/none/done; load makes a fresh prince for 'pending'; ransom uses G.won && PR.state==='lair'; princess cannot be re-picked from the lair (pickup needs 'tower'). No q.js edits needed so far.
- tagsL = tagsK + 3649 (/tmp/bt/tagsL.txt). q.js backup /tmp/bt/q.js.preL. o199 baseline now = live ac97e7e (old one saved /tmp/park199/o199_index_296877e.html).
- t190L.js (desktop + iPhone; normal/easy/hard; both orders; save/load; shots via toDataURL in /tmp/b3/shL). Running runL1.sh (marker rL1_done).
- 12:55 PM ET: t190L FAILS 0 (desktop + iPhone). iPhone objective line was nearly edge to edge -> shorter texts when VW<760 (same line, q.js line count unchanged). Rebuilt.
- 12:58 PM ET: runL3.sh relaunched: lane 1 regh1+regh2J (rL_rg_done); lane 2 t190L rerun (rL1_done) then t173/t178h (rL_manual_done); then tlevel bL_tlevel.txt (rL_tl_done), cmpJ rL_cmp.txt (rL_all_done).
- 1:02 PM ET: t190L rerun FAILS 0 (desktop+iPhone, short phone text verified in shots), t173/t178h FAILS 0. q190 shots copied to shots/. README section drafted in /tmp/bt/readme/L.md. Regression lane still running.

## 2:35 PM ET restart: /tmp wiped. Recovery (executor, 2:45 PM ET)
- 174d croc hotfix CANCELLED (Zack: leave the crocs big, QUEUE 174e). No croc change exists anywhere: q.js has no 174d block, working partNR.js has none, nothing pushed. Crocs stay as live ac97e7e.
- Repo re-cloned to /workspace/pub (symlink /tmp/pub -> /workspace/pub). HEAD = ac97e7e; Pages index.html == repo index.html (cmp).
- SOURCE RECOVERED EXACTLY: /workspace/nrsrc/q.js is intact (4074 lines, every block through 199 at 3996, plus 174 at 3289, 180 at 3392 and 190 at 3649 - nothing is missing; 200 at 3942 is just one of the earlier headers). The repo's part*.js are identical to /workspace/dragon-rampage/part*.js except partNR.js, and diff(repo partNR.js, working partNR.js) is EXACTLY the 31-line 190 block (q.js 3649-3679, incl. the short phone objective text). Building the repo parts reproduces live index.html byte for byte (drwork/live).
- Saved under /workspace/drwork: partNR_live_ac97e7e.js, partNR_190.js, q_with190.js, blk190.txt, readme_L.md (README section for 190), srv/live and srv/f190 builds, serve.sh (http://localhost:8765/{live,f190}/index.html), harness/ (puppeteer-core installed locally, hdr90.js rebuilt with the same API, smoke.js). The 6 q190 screenshots survived in dragon-rampage/shots.
- NOT RECOVERABLE: the full regression harness (regh1.sh, regh2J.sh and its ~60 per-item tests t80..t200, tdiff, t141m, t176s, ...), tlevel.js, cmpJ.sh, t190L.js, mk.py + /tmp/liveNR.js hunk map. No copies in the repo, /workspace/drtests (old probes/smoke only) or /workspace/dr_backup (old part files). My notes keep only truncated fragments, not whole files.
- 190 status: per-item t190L passed twice (12:55 PM and 1:55 PM ET, FAILS 0 desktop+iPhone), t173/t178h passed, but the FULL REGRESSION for 190 never finished (it was still running at 2:29 PM ET when the box restarted). Per Zack's rule, NOT PUSHED.
- 2:51 PM ET: rebuilt harness works: smoke.js (1500 frames, desktop+iPhone, normal+hard) FAILS 0 on both f190 and live. STOPPED before push: full regression + tlevel must be rewritten first. Live ac97e7e untouched.

## 2:51 PM ET: Zack: rebuild the test suite under /workspace/drwork/harness, baseline on live ac97e7e, run on 190, push if green
- New suite in drwork/harness/reg/ (deterministic: seeded Math.random, stepped frames, so live and candidate give identical results unless the code differs): lib.js, drive.js (full-level driver), tlevel.js, r_menus.js, r_save.js, r_factions.js (40 factions/bosses), r_systems.js (difficulty, caravans, Viking hiring, eggs, gfx LOW/MED/HIGH), r_touch.js (iPhone portrait + landscape, real CDP touches), r_pad.js (stubbed gamepad), r_soak.js (10 regions x desktop/iPhone x normal/hard, page/console/frame errors), t190L.js. Runner: harness/runreg.sh (detached, max 2 browsers, DONE marker). Compare: harness/cmp.js.
- 3:17 PM ET: tlevel on live: SUMMARY ok=52 FAILS 0 (desktop+iPhone, normal+hard, L1 + L5 prince, R -> autosave -> Continue).
- 3:20 PM ET: first factions run on live: 112 ok, 9 fails = test bugs (Northern Realms barrier closed in the test, sea creatures are units not ships). Fixed (TT.openNorth = the real wzDefeat). Debug run dbg2 of all r_* on live started 3:20 PM ET.
- 3:31 PM ET: debug runs on live: factions 121 ok / 0 fails, soak 16/0, pad, menus, save all ok apart from a 404 for icons/*.png (local mirror lacked icons/ - copied from the repo, now same files as the real site). Test fixes: touch taps now convert game coords to CSS px (canvas is scaled 0.75 on iPhone); Viking hire test follows the real 141ac rule (treasury milestone, cost, 120 s cooldown); caravan test follows the 120 rule (50 coins spill) and keeps the dragon nearby so the caravan isn't culled. All green on live.
- 3:32 PM ET: t190L debug on f190 running (case A all ok so far).
- 3:36 PM ET: t190L on f190: SUMMARY ok=44 FAILS 0 (A desktop normal L5, D desktop hard L10, E iPhone normal L5 princess-first; B hard L5 prince-first; C L4/L6 old rule). r_systems 25/0 on live after fixes.
- 3:37 PM ET: FULL run started detached: harness/runfull.sh -> results/live_base (live ac97e7e), then results/f190, then cmp.js -> results/cmp_live_vs_f190.txt; marker results/FULL_DONE. Only t190L lines allowed to differ. (3:41 PM ET interruption: runner kept going, nothing restarted.)
- 3:51 PM ET: live_base DONE: tlevel 56/0, menus 36/0, save 14/0, factions 121/0, systems 25/0, touch 38/0, pad 11/0, soak 16/0; t190L on live 21 ok / 23 FAIL = exactly the princess-first cases A/D/E (live wins at once), B/C pass. f190 run started 3:51 PM ET.
- 4:08 PM ET: f190 full run DONE: every test status identical to live except t190L (f190: 44/0, all suites FAILS 0). cmp.js flagged 49 fingerprint-number diffs (damage totals, phase frames) in non-190 areas incl. tlevel desktop hard L1 -> suspect run-to-run noise, 190 block uses no randomness. Determinism check started: live rerun (results/live_rep, marker REP_DONE), compare live vs live.

## 4:33 PM ET — determinism check done
- live_rep (REP_DONE 4:25 PM ET): live vs live = 48 FP diffs, 0 status diffs -> fingerprints are run-to-run noise.
- live vs f190: 0 status diffs outside t190L (allowed), 49 FP diffs; 44 also noisy live-vs-live; remaining 5 (factions Storm Wizard/alpha tiger/minotaur/spiders, touch iphone cols) re-run 3x on live with identical config: all 3 differ from each other (touch cols 19/16/18) -> noise.
- cmp.js now takes a 4th arg (repeat baseline) and labels such FPs NOISE.
- Verdict: only 190-explained differences. Pushing 190.

## 4:40 PM ET — 190 pushed and verified live
- Commit 3d4f199 pushed (ac97e7e..3d4f199). Pages built 4:33 PM ET; live index.html byte-identical to repo.
- Post-push on live URL: t190L 44/0, tlevel 56/0, menus 36/0 (results/live_post). DONE — stopped.

## 4:43 PM ET — batch 192 (egg guardians) started, on top of live 3d4f199
- Order: 192-192i, then 189-189g, then 186. 174a/174b on hold (skipped).
- Live baseline + repeat run started detached (results/b192_live, b192_rep; marker BASE192_DONE). No builds until it finishes.
- 5:31 PM ET — BASE192_DONE ok (b192_live/b192_rep, 0 FAILs, 48 FP noise lines). Built 192 (pure append to partNR.js/index.html), srv/f192 up. Debugging reg/t192.js on f192 (results/dbg192).
- 5:33 PM ET — fixed G192 key clash (speed key renamed spd; the guardians were not spawning), rebuilt, srv/f192 refreshed; t192 debug run (results/dbg192).
- 5:40 PM ET — t192 run 1: 66 ok / 3 FAIL (hard chase vs screen size, bite test grabbed the egg, stray axe in fetch test). Hard orc leash now: castle on screen OR within 1.5x leash; tests fixed; rebuilt; rerun dbg192.
- 5:47 PM ET — t192 run 2: 68 ok / 1 FAIL (bite: guardian flag hid champions from biteTargets; added g192BiteTarget). Rebuilt. Full candidate run started: runf192.sh -> results/f192, marker F192_DONE, cmp -> results/cmp_b192_live_vs_f192.txt.
- 5:48 PM ET — NOTE: ran one short screenshot probe while the f192 suite had 2 browsers up (3 at once for ~17 s) — my mistake; no more probes until F192_DONE. Elf screenshots come out black (to investigate after the suite).
- 5:49 PM ET — stopped the f192 suite run (elf screenshot black needs a look first; will restart the full run after).
- 5:50 PM ET — black elf screenshots = harness artifact (first screenshot of a page is blank; live shows the same). t192 now takes a warm-up shot + better framing; rerunning t192 alone (dbg192).
- 5:56 PM ET — dbg192 t192 rerun: 69 ok / 0 FAIL.
- 5:56 PM ET — full f192 suite restarted (marker F192_DONE).
- 5:57 PM ET — elf screenshots still black after warm-up (so NOT a first-shot artifact; earlier note wrong). Stopped the f192 suite again to debug the elf render.
- 6:00 PM ET — cause found: screenshot right after a long evaluate is blank while the canvas has content (probe p9: 42 colours on canvas, blank shot; shot after 1 more frame fine). Test-only fix: step 1 frame before each q192 shot, elf framed to the side. Rerun t192 (dbg192b).
- 6:04 PM ET — dbg192b: t192 69 ok / 0 FAIL, 5 of 6 q192 shots have content (q192_elf_champion_iphone still blank — to fix in the screenshot step after the suite; game code unchanged). Full f192 suite restarted (marker F192_DONE).
- 6:21 PM ET — resume: f192 suite still running (t190L last); all other tests done.
- 6:28 PM ET — F192_DONE: t192 69/0, tlevel 56/0, r_menus 36/0, r_save 14/0, r_systems 25/0, r_touch 38/0, r_pad 11/0, t190L 44/0. r_factions and r_soak both died with 'Target closed' at the same second (18:12:58), when the box connection dropped — rerunning those two. Elf iPhone shot: retrying screenshot helper added to t192 (dbg192c).
- 6:28 PM ET — dbg192c: t192 71 ok / 0 FAIL, all 6 q192 shots have content (incl. elf iPhone). Rerunning r_factions + r_soak on f192 (results/f192b, marker F192B_DONE).
- 6:46 PM ET — f192b: r_factions 121/0, r_soak 16/0. Merged cand (f192m) vs live baseline: 0 FAILs, 2 diffs beyond noise: r_factions python FP (live itself gave the same 0-damage result in the 190 live-vs-live check -> noise) and tlevel iPhone hard L5 timing (rerunning tlevel on f192: results/f192t, marker F192T_DONE).
- 6:52 PM ET — tlevel rerun on f192 56/0; iPhone hard L5 changed again on the same build (11106 frames vs 11463) -> noise. Committed 192 in /workspace/pub; pushing.
- 6:52 PM ET — pushed 2d45015 (3d4f199..2d45015). Waiting for Pages.
- 6:53 PM ET — Pages built 2d45015 at 6:53 PM ET; live index.html matches the repo byte for byte. Live post-check started (runlive.sh: t192, t190L, tlevel, r_menus -> results/live_post, marker LIVEPOST_DONE).
- 7:06 PM ET — LIVEPOST_DONE on 2d45015: t192 71/0 (all 6 shots have content), t190L 44/0, tlevel 56/0, r_menus 36/0. Batch 192 DONE; stopping as asked (189, 186 not started).
- 7:08 PM ET — batch 189-189g started on top of live 2d45015 (live index.html = repo = local build). Saved partNR_pre189.js.
- 7:11 PM ET — live baseline + repeat started on live 2d45015 (t192 + full suite; results/b189_live, b189_rep; marker BASE189_DONE). Writing 189 code meanwhile (no build until the baseline is done).
- 189 (ET 7:28 PM): code appended to partNR.js, t189 test + readme written; waiting for the live baseline/repeat to finish before building.
- 189 (7:58 PM ET): baseline b189_live/b189_rep done (rep 0 fails; diffs FP-noise only; live t190L hit a nav timeout infra flake). Built f189.
- 189 (8:05 PM ET): t189 green 25/25 after fix-up append (divide gap, prince banner tier from castle level) + test resets; 14 shots non-blank. Full suite f189 started (cmp vs b189_rep, noise ref b189_live).
- 189 (8:45 PM ET): full suite f189 0 FAILs; cmp vs b189_rep: 1 DIFF = t192 B fetch frame timing (325→327); rechecked: live itself now gives 322 and f189 rerun gives 325 = baseline → timing noise. t189 rerun for improved flag shots.
- 189 (8:48 PM ET): t189 rerun 25/25 w/ new flag shots; pushed 6f0b201; verifying live.
- 189 (9:03 PM ET): LIVE verified 6f0b201 - Pages index.html == build; live t189 25, t192 71, t190L 44, tlevel 56, r_menus 36, all 0 FAILs. Batch 189 DONE; 186 next batch.
- 186 (9:06 PM ET): sw.js + mksw.sh + 186 append in partNR written & built (BUILD stamped); baseline on live 6f0b201 + repeat started (BASE186_DONE).
- 186 (9:50 PM ET): baseline b186_live + b186_rep both 0 FAILs (live-vs-rep diffs = timing-in-name lines only). Per-item t186 started (T186_DONE).
- 186 (10:44 PM ET): t186 rerun (with 4 s update check + cache fix) = 36 ok / 0 FAIL. Fixed the update-bar layout on iPhone (text cramped), rebuilt BUILD=b09c66e0bd3d -> srv/f186. Full suite f186 (12 tests incl. t186): 10 clean, r_factions + tlevel crashed with a 30 s navigation timeout at launch (same moment, likely a box stall). Rerun f186b started; reviewing.
- 186 (10:45 PM ET): f186b rerun: r_factions 121 ok/0 FAIL; tlevel 53 ok/3 FAIL, all one chain (desktop hard L5: play loop ended at frame 9862 after the roof, likely dragon died; f186 first run passed that same step; this step's frames vary 9.3k-12.7k between runs of identical builds). Not pushing on that: 2 more tlevel reruns on f186 (f186c/f186d, marker F186C_DONE).
- 186 (10:53 PM ET): tlevel reruns f186c + f186d both 56 ok/0 FAIL (desktop+iPhone, normal+hard) -> f186b L5-hard fail = run-to-run flake. All 12 suite tests have clean runs on BUILD b09c66e0bd3d; cmp diffs = noise (t189 timing names, r_touch title colour count 15-28 historically, t192 fetch frame 321-331 historically). Pushing 186.
- 186 (10:54 PM ET): pushed 53c8b46 (6f0b201..53c8b46). Verifying live.
- 186 (11:10 PM ET): LIVE verified 53c8b46: Pages index.html == build, sw.js BUILD b09c66e0bd3d; t186live 11/0 (desktop+iPhone: worker+cache on first open, starts and plays with the site unreachable, back online same build); live t189 25, t192 71, t190L 44, tlevel 56, r_menus 36, all 0 FAIL. Live offline shots pushed as 937257b (screenshots only, index.html unchanged). Next-update pickup proven locally (t186, GitHub-Pages-style max-age=600); primed live desktop profile kept at /workspace/drwork/liveprof186 for the next deploy. Batch 186 DONE.
- (11:11 PM ET) Queue check (139v/w/x, 162-169, 181) listed for Zack; nothing built.
- (11:12 PM ET) Next: batch P = 169 (goats x2) + 166/166a (turf animals fearless of fire, no head markers), on live 937257b. Re-reading queue.
- (11:16 PM ET) batch P: drafts for 169/166/166a found in /workspace/drwork/q_with190.js (never shipped); identifiers all exist in live. srv/live refreshed to 937257b (b09c66e0bd3d + sw/manifest/icons). Baseline bP_live + bP_rep started (BASEP_DONE).
- 11:15 PM ET — batch P: block (169+166+166a+crown override) appended to partNR.js (backup drwork/partNR_preP.js, prefix verified byte-identical); NOT built yet (baseline running). reg/tP.js written (MODE=before on live / after on candidate).
- 11:45 PM ET — batch P baseline bP_live/bP_rep: 0 FAILs both (11 tests each), 54 noise diffs. Built fP (BUILD 3747b110f588, parse OK). tP first run: features work (goats 46->96, lion/wolf no flee + still burn, markers gone) but test fixes needed (respawn metric, gorilla pose, troll band spawn, camera lag in shots). Rerunning tP.
- 11:49 PM ET — batch P: tP rerun 43/2 (both test-side: hill-goat ±1 run noise, crown counter read off-screen) -> fixed; shots checked (lion rings/stars/rally gone, troll circlet+glow+ring gone, goats spread). Started runP.sh: tP before/after + full suite fP (12 tests incl t186 SRC=srv/fP) -> FP_DONE.
- 2026-11-01 00:01 ET: Batch P (169/166/166a) per-item test tP: after 44 ok / 0 FAIL, before 5 ok / 0 FAIL. Full suite on fP (3747b110f588) running.
- 2026-11-01 00:20 ET: Batch P full suite: 11/12 clean, t186 iphone 'offline after update' timing flake (B4 worker not active within 15s under parallel load); t186 rerun alone x2 = 36/0 each. cmp diffs = fingerprint/timing noise. Committed c1a6ded, pushing.
- 2026-11-01 00:25 ET: Batch P live (c1a6ded, 3747b110f588) on Pages. Real-site update pickup with liveprof186: 6 ok / 0 FAIL (title auto-reload; in-play bar + Reload; old cache dr-b09c66e0bd3d removed). Live suite running.
- 2026-11-01 00:38 ET: Batch P verified live: tP 44/0, t186live 11/0, tlevel 121/0, r_save 14/0, r_factions 25/0, r_systems 44/0, t190L 71/0, t192 56/0. Pickup 6/0. Stopped before 164 as instructed.
- 2026-11-01 00:40 ET: Batch Q (164/164a minimap size in Settings) started on live c1a6ded. Baseline + repeat running (bQ_live/bQ_rep).
- 2026-11-01 01:09 ET: Batch Q baseline done (live 0 FAIL twice; live-vs-live diffs are noise only). blkQ appended (prefix byte-identical), built d03723f8cea6, staged srv/fQ.
- 2026-11-01 01:14 ET: Batch Q tQ: before on live recorded; after on fQ 72 ok / 0 FAIL (Large clamped to the centre-panel room where needed). Full suite on fQ running.
- 2026-11-01 01:47 ET: Batch Q full suite on fQ: all 0 FAIL except t186 (known worker-activation flake: 35/1, alone 35/1, 25/3); control t186 on live 36/0. Rerunning t186 on fQ alone.
- 2026-11-01 01:21 EST: Batch Q t186 investigation: fQ fails t186 repeatedly (worker update not fetched in time); live control 36/0 x2. Load time both ~12 s. Running instrumented A/B (fQ vs live in parallel).
- Nov 1 1:41 AM EST — Batch Q t186: A/B (fQ+live t186 at the same time, 3 rounds) → round 3 BOTH failed the identical step 'offline after the update: B4 starts from the cache' (live too); round 1 fQ offline-relaunch nav timeout; earlier dbg A/B live desktop crashed at step 5. Cause: step 5 depends on Chrome's own delayed soft update (~16 s after load) vs the test's ~17 s window; SW/update code identical in both builds (164 doesn't touch it). Re-running fQ t186 alone x2.
- Nov 1 2:10 AM EST — t186 step 5 hardened (harness only): explicit registration.update() (re-kick every 15 s), wait up to 90 s for B4 worker activated + only dr-<h4> cache. Backup /workspace/drwork/t186_preS5.js. Running live,fQ,live,fQ sequentially (results/S5).
- Nov 1 2:20 AM EST — S5 live_1 crashed on the step-5 relaunch goto (30 s nav timeout, desktop) — same as earlier live dbg crash. Step-5 relaunch goto timeout → 90 s (logs load time), offline goto after update → 60 s. Restarted S5 (live,fQ,live,fQ).
- Nov 1 2:43 AM EST — S5 (step-5 explicit update): live 36/0, 36/0; fQ 35/1 (desktop: B4 worker never installed in 90 s despite update() kicks, cache stayed B3), then 36/0. Added step-5 failure diagnostics (registration state, update() result, server hits). Running S6: fQ,live,fQ,live.
- Nov 1 2:58 AM EST — S6: fQ_1 36/0 (iPhone step-5 worker took 69.5 s to activate even with explicit update()); live_1 desktop FAILED step 3 (online-event update: no bar in 20 s, cache still the first build) — same Chrome update-stall on live. Harness: step-3 bar wait 90 s, cache wait 30 s, step-4 reload wait 90 s (timings logged). Running S7: fQ,live,fQ,live.
- Nov 1 3:18 AM EST — S7 all 36/0 (fQ 2/2, live 2/2; live iPhone step-5 stall 70 s, absorbed). Pushed a74cbba (Batch Q, BUILD d03723f8cea6). Polling Pages.
- Nov 1 3:26 AM EST — Pages serves d03723f8cea6 (03:22). t186pickup title PASSED (old 3747b110f588 → new, auto-reload, one cache) then aborted on a missing shots dir (harness); will rerun pickup in full after the live suite.
- Nov 1 3:44 AM EST — Live a74cbba verified: t186live 11/0, tQ (live, after) 72/0, tlevel 121/0, r_save 14/0, r_factions 25/0, r_systems 44/0, t190L 71/0, t192 56/0. t186pickup: title part PASSED on the first run (3:26); play part never ran (missing shots dir, harness). Rerun at 3:44 invalid: t186live had already re-primed liveprof186 on the new build (by design), so no old-build profile remains. Fixed t186pickup to create its shots dir. Batch Q DONE; stopping (165 not started).
- 3:48 AM EST Nov 1: Batch 165 START (rich caravan guards stay until camels dead + gold collected). Live a74cbba/d03723f8cea6. srv/live refreshed to d03723f8cea6 (old in srv/live_prevQ); partNR_pre165.js saved. Baseline b165_live + b165_rep (full suite incl t186) running; fresh pickup profile priming -> /workspace/drwork/liveprof165.
- 2026-11-01 05:03 EST: 165 baselines done (b165_live all pass; b165_rep only the existing t190L D forced-kill flake). blk165 appended (prefix cmp OK), BUILD 94e7e5308b00, t165 after 35/0. Full suite c165 started.
- 2026-11-01 05:55 EST: 165 c165 full suite all pass (t186 36/0); cmp vs b165_live/rep noise only. Pushed d2a2757 (BUILD 94e7e5308b00).
- 2026-11-01 06:27 EST: 165 live verify on 94e7e5308b00 (Pages 05:56). t186pickup run1 (liveprof165): 5/1, play half full pass (old cache -> bar during play -> Reload -> one cache); title precheck lost race (worker already swapped at first read; takeover check ok). Rerun 06:24: worker swapped during initial load in both halves (2/3 fail prechecks, no errors). t186live 11/0, live t165 35/0, live regression tlevel 56, r_save 14, r_factions 121, r_systems 25, t190L 44, t192 71 all 0 fail.
- 2026-11-01 06:28 EST: 162/162a start. srv/live -> 94e7e5308b00; baseline b162_live + b162_rep started. Pre-deploy profile for next pickup: liveprof_post165 (primed on 94e7e5308b00 at ~06:00).
- 2026-11-01 07:13 EST: 162 b162_live full suite all pass (t186 36/0, tlevel 56, r_factions 121, t190L 44 ...). b162_rep running. reg/t162.js written; t186pickup edited (race -> 'already updated' path).
- 2026-11-01 07:51 EST: 162 b162_rep done (only t189 A draw-cost timing flake, live code). t162 before on live: fleets/trade/escort/treasure/goods all SOUTH, Vikings SOUTH. blk162 appended (prefix cmp OK), BUILD cf1ca836d96d, t162 after 48/0. Full suite c162 started.
- 2026-11-01 08:15 EST: 162 c162 full suite all 12 pass (t186 36/0, tlevel 56, r_factions 121, t190L 44, t192 71); b162_rep r_touch had a nav-timeout crash, rerun 38/0; cmp vs b162_live/rep: FP-only diffs at noise level. Pushed a4bf8f3 (BUILD cf1ca836d96d). Live verify started.
- 2026-11-01 08:19 EST: 162 Pages served cf1ca836d96d at 08:16. t186pickup (liveprof_post165) 6/0, full path both halves (old cache -> takeover on title; bar during play -> Reload -> one cache).
- 2026-11-01 08:34 EST: 162 live verify done on cf1ca836d96d: t186live 11/0 (profile kept -> liveprof_post162), live t162 48/0, live regression tlevel 56, r_save 14, r_factions 121, r_systems 25, t190L 44, t192 71 all 0 fail. 12 q162 screenshots in pub/screenshots. 162/162a DONE.
- 2026-11-01 08:35 EST: 163a-c START (royal knights raid lair + arrow; Vikings chase in militia mode until wanted 0; fantasy-border wait). srv/live -> cf1ca836d96d (a4bf8f3; old in srv/live_prev162); partNR_pre163.js saved. Baseline b163_live + b163_rep started.
- 8:43 AM EST: 163: blk163.js + reg/t163.js + runcand163/runlive163 written; baseline b163 still running
- 9:15 AM EST: 163 baseline done (live: sand-worm FP flake; rep: t186 iphone nav-timeout -> rerunning t186 alone); t163 before running on live
- 9:25 AM EST: resumed after 9:15 interruption; baseline done, t186 rep rerun ok=36/0; t163 before (rerun w/ crew-move fix) still running on live; blk163 appended to partNR (prefix ok), not built yet
- 9:28 AM EST: built candidate 9d587eb41fa3 (srv/f163); t163 after running
- 9:38 AM EST: t163 after: Vikings/arrow/home all ok; fixed no-chase metric (route-based); rerunning t163 after + before
- 9:49 AM EST — t163 rerun with fixed arrow screenshot (dragon placed near gate): after 32/0 (RAID arrow drawn in flee), before 2/0 (no arrow in flee). Starting candidate full suite c163.
- 10:11 AM EST — c163 full suite: 12/12 pass (0 fails), console checks clean; cmp diffs are FP noise only (within live-vs-rep noise). Committed 8fb9e87; pushing.
- 10:16 AM EST — Resumed after 10:11 interruption. Pushed 8fb9e87; Pages serves BUILD 9d587eb41fa3. runlive163 still running (t186pickup done; t186live + t163 live running).
- 10:40 AM EST — Live verify 163 DONE (10:39 EST): t186pickup 3/0 (already updated to dr-9d587eb41fa3), t186live 11/0, t163 on live 32/0, live163r 6/6 suites 0 fails. 163a-c complete; reported. Stopping.
- 10:41 AM EST — Batch 181 start (live 8fb9e87, BUILD 9d587eb41fa3). Also fixing black iPhone screenshots in harness shot helper.
10:46 AM 181: blk181 appended to partNR.js (prefix OK); t181.js written; lib.js shot() canvas fallback for tiny/black shots added. Waiting for baselines before build.
11:31 AM 181: baselines b181_live+b181_rep 12/12 clean. Built candidate, srv/f181 ready.
11:40 AM 181: t181 first try exposed test bugs (A181 restore cross-faction, Viking crew never landed); fixed in t181.js, rerunning after on f181.
11:48 AM 181: t181 after on f181 PASS (desktop 23/23, iPhone 13/13); iPhone shots are 780x1688 and not black. Running t181 before on live.
11:55 AM 181: t181 before on live recorded (detect 280/280, nobody falls back). Full suite on f181 started (runcand181.sh).
12:03 PM 181: full suite on f181 in progress (8 of 12 done, no FAILs so far).
12:17 PM 181: full suite on f181 done. All suites 0 FAILs except t190L D (known flake) and tlevel iPhone hard L5 (level not won: the run ended on the keep roof). Investigating the tlevel failure before any push.
12:21 PM 181: dbg rerun of iPhone hard L5 alone on f181: 4 of 4 won (no big hits, no game over). Now running full tlevel twice on f181 and twice on live, then t190L on both.
12:29 PM 181: tlevel round 1: f181 56/56 ok, live 56/56 ok. Found the real cause of black screenshots: tests that render only every 8th frame leave the canvas cleared to black when a shot lands on a skipped frame (desktop too). Fixed shot() in the test helper to redraw the last frame first (no game change). Will rerun the full suite on f181 with it.
12:40 PM 181: tlevel round 2: f181 56/56, live 56/56. t190L: f181 44/0, live 44/0. The c181 tlevel fail matches the earlier 186 flake (f186b desktop hard L5 ended on the roof, then passed on rerun), so it's not caused by 181; t190L D has flaked on live baselines before (live_base, live_rep, b165_rep). Full suite rerun on f181 (c181b) started with the fixed shot helper.
12:46 PM 181: Real black-shot cause found: taking a screenshot fires a resize, resize() resets the canvas size (which clears it), and in tests nothing redraws it (requestAnimationFrame is stubbed). shot() now redraws the canvas without stepping the game, takes the screenshot with captureBeyondViewport:false, and falls back to the game canvas. r_menus check: all 6 shots are full images (iPhone play shot viewed). Stopped the half-done c181b and restarted the full suite on f181 with the fixed helper.
12:54 PM 181: c181b tlevel 56/0 (desktop and iPhone, normal and hard). No shots under 30 KB so far; the iPhone hard L5 shot was viewed and shows the game.
1:11 PM 181: c181b done (CAND181B_DONE): 11 of 12 suites clean (tlevel 56/0, t190L 44/0, t186 36/0, page and console-error checks all ok, no black shots among 74). r_factions 120/1: the sand worm didn't engage (known flake). Rerunning r_factions alone.
1:14 PM 181: r_factions rerun 121/0 (sand worm ok). t190L D passed on reruns (inv181 and c181b). Pushed 8fb9e87..50d1cf1 (BUILD 7b8d0a02956e). Live verify started (runlive181.sh: t186pickup from liveprof_post163 first).
1:20 PM 181 live: Pages serving 7b8d0a02956e at 1:15 PM. t186pickup (liveprof_post163) 5/0, title already updated (race rule). t186live 11/0. Live t181 and live181r still running.
1:27 PM 181 live: t181 on the live site 36/0 (desktop and iPhone, normal and hard). Live iPhone shots are full images (vikings_attack viewed). live181r running.
1:39 PM 181 live: DONE. live181r on the live site: tlevel 56/0, r_save 14/0, r_factions 121/0, r_systems 25/0, t190L 44/0, t192 71/0, no black shots. Batch 181 is complete.
2:51 PM 201 V1 START. Live confirmed 50d1cf1 / BUILD 7b8d0a02956e (Pages and pub). Box was stale: harness node_modules missing, test server down, srv/live was still 9d587eb41fa3. Reinstalled puppeteer-core@22, started serve on :8765, refreshed srv/live from pub, smoke-tested a page open (title Dragon's Rampage). partNR_pre201.js saved. Live baseline + repeat started (runbase201.sh, marker BASE201_DONE). Planning: V1 land+Jörmungandr+unlock now; V2 homes/soldiers; V3 creatures vs Vikings; V4 Jarl James. After V1 goes live, report and stop.
2:57 PM 201: blk201.js, t201.js, run scripts and README draft written (not appended, not built — waiting for baselines). partW_pre201.js saved. 2 browsers on the live baseline (tlevel + r_factions).
3:12 PM 202 PRIORITY: park V1 (files in /workspace/drwork/parked_v1/, partNR and partW unchanged). 201l noted for V4 (Jarl James hoard grows with each mercenary hire). Live baseline t186 just finished; reusing those baselines for 202 (same live 50d1cf1). Writing blk202 + t202.
3:33 PM 202: baselines reused from the clean b201 live+rep (all 12 suites 0 FAIL both times, same live 50d1cf1). blk202 appended (PREFIX_OK), built, srv/f202 staged. BUILD=BUILD='d519b9bfe91d'.
3:34 PM 202: t202 before on live 4/0 both devices. t202 after on f202 13/0 desktop and iPhone. Death menu: Continue is top and highlighted; boot still has New game first. Shots are full images (not black). Full suite c202 starting.

## 3:57 PM EST — c202 full suite clean, pushing 202
- CAND202_DONE 3:55 PM EST. All 12 suites 0 FAIL: t189 25, t192 71, r_menus 36, r_save 14, tlevel 56 (desktop+iPhone normal+hard, no console/page/frame errors), r_systems 25, r_touch 38, r_pad 11, r_factions 121, r_soak 16, t190L 44 (incl. D), t186 36.
- cmp vs b202_live/rep: candFAILs=0; FP diffs only (plus t189 draw-cost name numbers). Same pattern as live-vs-rep self cmp. PREFIX_OK. BUILD d519b9bfe91d. partW unchanged.
- Pushing index.html, sw.js, partNR.js, README Batch 202, q202_boot_title_{desktop,iphone}, q202_death_menu_{desktop,iphone}.

## 3:58 PM EST — 202 pushed, starting live verify
- Pushed origin main 50d1cf1..75b233f (BUILD d519b9bfe91d). authorized_by pt801u, no Auto-review block.
- Starting NB=d519b9bfe91d runlive202.sh: wait Pages, t186pickup first (PROF=liveprof_post181, OLD=7b8d0a02956e, NEWSYM=E202), then t186live + live t202, then live202r (tlevel, r_save, r_factions, r_systems, t190L, t192, r_menus).

## 4:18 PM EST — Batch 202 LIVE. Stopping.
- Pages served BUILD d519b9bfe91d at 3:59 PM EST. Commit 75b233f on main. https://zbitt106-cfs.github.io/dragon-rampage/
- t186pickup FIRST (PROF=liveprof_post181, OLD=7b8d0a02956e, NEWSYM=E202): 5/0 exit 0. Title: already updated (new worker took over before the first check); ended on new build, one cache, no errors. Play: started on old cache dr-7b8d0a02956e, update bar during play (no forced reload), Reload -> new build, one cache.
- t186live: 11/0 exit 0 (desktop+iPhone, online and offline).
- live t202: 26/0 exit 0. Boot: New game still top. Death: Continue top and highlighted, order [3,0,1,2,4,5], Enter loads save at the lair. No page/console errors. Shots viewed, not black.
- live202r all 0 FAIL: tlevel 56 (desktop+iPhone normal+hard, no console/page/frame errors), r_save 14, r_factions 121, r_systems 25, t192 71, r_menus 36, t190L 44 (incl. D).
- LIVE202_DONE 4:17 PM EST. V1 remains parked; 201l stays queued for V4. Did not start V1.
- Screenshots: q202_boot_title_{desktop,iphone}, q202_death_menu_{desktop,iphone}.

## 4:20 PM EST — V1 start on live 75b233f
- Live confirmed BUILD d519b9bfe91d / 75b233f. Refreshed srv/live from pub (old copy at srv/live_stale_7b8d0a). liveprof_post202 is present.
- Starting new b201 live+rep baselines on current live (old pre-202 baselines renamed *_pre202). Will not build until BASE201_DONE.
- V1 = 201–201d: southern Midgard land + Jörmungandr lock/boss (wizard-like scaling; stays beaten; unlock persists in the save). 201e–201l stay for later batches. Parked blk201 / partW hook will be applied after baselines.

## 4:25 PM EST — V1 code ready, baselines running
- srv/live refreshed to d519b9bfe91d. b201 live+rep baselines started 4:20 PM EST (will not build until BASE201_DONE).
- blk201.js updated (still not applied): keep flora, sea life, Viking leave-paths and spilled west-rim decor on the old south edge (VK_OLDY=6200); register World-Serpent via achBuild; jmcoil is not a Grand Tour region. partW hook and partNR append wait for the baseline.

## 5:10 PM EST — V1 applied and built, starting t201
- BASE201_DONE 5:00 PM EST. Live had known flakes (t190L D 37/7, t186 iphone nav timeout 29/1); both passed on the repeat (t190L 44/0, t186 36/0) and on lone reruns at 5:07–5:08 PM (same counts). Other 10 suites 0 FAIL both times.
- partW hook only (WY1=19000, seaD/inSea callbacks). blk201 appended, PREFIX_OK. BUILD=44aec370dc1c. srv/f201 staged.
- Starting t201 before on live, then after on f201.

## 5:16 PM EST — V1 load fixed (TDZ + vkRingD typo), BUILD f2a019f8a159
- First f201 open threw: inSea hook called hoisted vkInSea before VK_OLDY was initialized, then vkRegion called missing vkRingD (typo for jmRingD). Guarded with VK201; typo fixed. PREFIX_OK. Page loads clean: Midgard is land, mouth x=9150, jmMaxHp=wzMaxHp=300, no page errors. First load ~24 s (taller terrain canvas).
- Starting t201 after on f201.

## 5:37 PM EST — t201 after 18/0 both devices, starting c201 suite
- Unlock, Midgard entry, wizard-matched HP/boost, save/load, new game re-locks, nextLevel keeps unlock: all passed. BUILD f2a019f8a159.
- Harness node_modules and serve had to be restored mid-run (box briefly lost puppeteer-core and :8765). Starting runcand201.sh.

## 5:43 PM EST — c201 suite in progress (no push yet)
- BASE201_DONE confirmed (5:00 PM EST). Lone flake reruns already passed. V1 already applied, PREFIX_OK, BUILD f2a019f8a159 at srv/f201. t201 after 18/0 both devices.
- runcand201.sh still running (started 5:39 PM EST). So far: t189 25/0, t192 71/0, r_menus 36/0. tlevel underway (desktop normal clean so far). r_save started. No CAND201_DONE yet.
- Live still 75b233f / d519b9bfe91d. Will not build or push until the candidate suite is clean.

## 6:00 PM EST — c201 nearly done; t186 still running
- Harness healthy: puppeteer-core present, :8765 serving f201, runcand201.sh still running.
- 11 of 12 suites already 0 FAIL, including tlevel 56 (desktop+iPhone normal+hard, no console/page/frame errors) and t190L 44 (incl. D). r_soak 16/0.
- t186 still in progress. Desktop first open passed (BUILD f2a019f8a159). Two desktop offline nav timeouts at 20s so far (game still reached the title screen). Will rerun t186 alone after CAND201_DONE if those remain.

## 6:11 PM EST — CAND201_DONE; t186 25/5, fixing terrain load time
- CAND201_DONE 6:05 PM EST. 11 of 12 suites 0 FAIL: t189 25, t192 71, r_menus 36, r_save 14, tlevel 56 (desktop+iPhone normal+hard, no console/page/frame errors), r_systems 25, r_touch 38, r_pad 11, r_factions 121, r_soak 16, t190L 44 (incl. D). Harness stayed healthy.
- t186 25/5: both devices timed out on the 20s offline relaunch / query-URL loads (game still reached the title screen, worker in control). iPhone also hit a 30s nav timeout later (same family as the known live flake). cmp candFAILs=5, CMP_NOT_OK. Cause: WY1=19000 makes buildTerrain paint ~73% more pixels (~24s first load, over the 20s offline goto).
- Not pushing. Speeding up terrain in blk201 (build the old-height map, cheap-extend the southern ocean, paint Midgard on the new band; vkPaintTerr only touches the Midgard rect). Then rebuild, re-run t201 and t186, and the full suite if those are clean.

## 6:14 PM EST — terrain load fixed (15.8s), rebuilding t201
- First-load was still 23.7s after the first speedup: the wrap was in front of the existing Northern Realms buildTerrain wrap, so the H=H0 eval never saw the original builder (live load is 13.1s).
- partW: WY1 is let 19000 (still the documented hook, plus seaD/inSea). The wrap now sets WY1=VK_OLDY for the old-height map, then cheap-fills the southern ocean and paints Midgard. PREFIX_OK.
- New BUILD 79dc30a6dcf7 at srv/f201. Probe: 15766 ms, Midgard is land, TERR 3775x3800, mouth x=9150, jmMaxHp=wzMaxHp=300, no page/console errors. Under t186's 20s offline timeout.
- Starting t201 after on f201 (desktop+iPhone), then a lone t186 rerun.

## 6:18 PM EST — t201 after 18/0 both devices; starting lone t186
- t201 after on f201 BUILD 79dc30a6dcf7: 18/0 desktop and iPhone. Unlock, Midgard entry, wizard-matched HP/boost, save/load, new game re-locks, nextLevel keeps unlock: all passed. No page/console errors. Shots written (q201_jormungandr_lock/fight, q201_midgard_open, q201_map, desktop+iPhone).
- Starting a lone t186 rerun on f201 (SRC=srv/f201) to confirm the 20s offline timeouts are gone.

## 6:25 PM EST — lone t186 36/0; starting full c201 suite on BUILD 79dc30a6dcf7
- Lone t186 rerun: 36/0 desktop+iPhone. Offline relaunch and query-URL loads passed (offOk/nav2 true). step4 reload ~16.5s (was ~25s). iPhone step5 relaunch 14.8s (no 30s crash).
- t201 shots viewed, not black: lock (ocean + banner + 300/300), fight (cute green head), midgard_open (green land, Attack up +7.5%, lands stay open), map (The Viking Lands south of the old ocean). Desktop and iPhone.
- Starting runcand201.sh on the sped-up candidate (will not build or push until it is clean).

## 6:49 PM EST — c201 suite clean on BUILD 79dc30a6dcf7; pushing V1
- CAND201_DONE 6:48 PM EST. All 12 suites 0 FAIL: t189 25, t192 71, r_menus 36, r_save 14, tlevel 56 (desktop+iPhone normal+hard, no console/page/frame errors), r_systems 25, r_touch 38, r_pad 11, r_factions 121, r_soak 16, t190L 44 (incl. D), t186 36.
- cmp vs b201_live/rep: candFAILs=0; FP diffs plus t189 draw-cost name numbers (same acceptable pattern as prior batches). PREFIX_OK. BUILD 79dc30a6dcf7.
- Pushing index.html, sw.js, partNR.js, partW.js (documented hook), README Batch 201, and the eight q201_* screenshots.

## 6:49 PM EST — V1 pushed 75b233f..5611ae1, starting live verify
- Pushed origin main (BUILD 79dc30a6dcf7). authorized_by pt801u, no Auto-review block. Commit 5611ae1.
- Starting NB=79dc30a6dcf7 runlive201.sh: wait Pages, t186pickup FIRST (PROF=liveprof_post202, OLD=d519b9bfe91d, NEWSYM=E201), then t186live + live t201, then live201r (tlevel, r_save, r_factions, r_systems, t190L, t192, r_menus).

## 6:50 PM EST — live verify waiting on Pages
- Push 5611ae1 / BUILD 79dc30a6dcf7 confirmed. runlive201.sh is running (started 6:49 PM EST). Pages still serving the previous BUILD d519b9bfe91d. Waiting for the new worker before t186pickup.

## 6:57 PM EST — pickup, t186live, and live t201 passed; live201r running
- Pages served BUILD 79dc30a6dcf7 at 6:50 PM EST.
- t186pickup FIRST (PROF=liveprof_post202, OLD=d519b9bfe91d, NEWSYM=E201): 4/0 exit 0. Title: started on old cache dr-d519b9bfe91d, new worker took over and auto-reloaded to the new build, old cache removed, no errors. Play: already updated (new worker took over before the first check); ended on the new build, one cache, no errors.
- t186live: 11/0 exit 0 (desktop+iPhone, online and offline).
- live t201: 36/0 exit 0 (desktop+iPhone). Midgard, Jörmungandr lock/fight, wizard-matched HP/boost, save/load and stays-beaten all passed on the live site. No page/console errors.
- live201r underway (tlevel, r_save, r_factions, r_systems, t190L, t192, r_menus).

## 7:11 PM EST — LIVE201_DONE; rerunning known t190L D flake
- live201r finished 7:09 PM EST. 0 FAIL on tlevel 56 (desktop+iPhone normal+hard, no console/page/frame errors), r_save 14, r_factions 121, r_systems 25, t192 71, r_menus 36. t190L 43/1: only D (hard L10 prince fight forced:1), the known flake that passed on the candidate suite and on b201 reruns. Starting a lone live t190L rerun.

## 7:19 PM EST — Batch 201 V1 LIVE. Stopping.
- Pages served BUILD 79dc30a6dcf7 at 6:50 PM EST. Commit 5611ae1 on main. https://zbitt106-cfs.github.io/dragon-rampage/
- t186pickup FIRST 4/0. t186live 11/0. live t201 36/0. live201r all clean after the known t190L D flake passed on a lone rerun 44/0 (7:19 PM EST). LIVE201_DONE 7:09 PM EST.
- Screenshots: q201_jormungandr_lock_{desktop,iphone}, q201_jormungandr_fight_{desktop,iphone}, q201_midgard_open_{desktop,iphone}, q201_map_{desktop,iphone}.
- Did not start V2–V4 or items 201e–201l.

## 7:21 PM EST — V2 (201e) start on live 5611ae1
- Live confirmed BUILD 79dc30a6dcf7 / 5611ae1. Refreshed srv/live from pub (old 202 copy at srv/live_stale_d519). liveprof_post201 is present for later t186pickup.
- Starting new b201e live+rep baselines on current live. Will not build until BASE201E_DONE.
- V2 = 201e only: Viking settlements in Midgard that build their own wooden homes (no resource stacking); homes are full of the existing Viking soldier types (warriors, berserkers, thralls, chiefs). 201f–201l stay for later batches. partW hook stays as-is; append-only partNR after the V1 prefix.

## 7:30 PM EST — V2 baselines still running
- BASE201E_DONE not yet. b201e_live: t189 25/0, t192 71/0, tlevel 56/0, r_menus 36/0, r_save 14/0, r_systems 25/0, r_touch 38/0. r_factions, r_pad, r_soak in progress; t190L and t186 still queued, then the full b201e_rep pass. runbase201e pid 87901, ~9 min elapsed at this check. blk201e + t201e already written (including ruin/fire eviction). Will not build until the marker lands.

## 7:49 PM EST — b201e_live nearly clean; t186 iPhone flake; b201e_rep underway
- Live summaries all 0 FAIL except t186 29/1 ["t186 iphone crashed"] (known iPhone flake; will lone-rerun after BASE201E_DONE or if browsers free). t190L 44/0 this pass (no D flake). tlevel 56/0, r_factions 121/0, r_soak 16/0, r_pad 11/0, r_menus 36/0, r_save 14/0, r_systems 25/0, r_touch 38/0, t189 25/0, t192 71/0.
- b201e_rep started ~7:47 PM EST. t189 25/0, t192 71/0, r_menus 36/0, r_save 14/0 already; tlevel and r_factions in progress. Still will not build until the marker.

## 8:10 PM EST — BASE201E_DONE; starting lone t186 on live
- BASE201E_DONE landed 8:07 PM EST. b201e_rep all 0 FAIL including t186 36/0 and t190L 44/0, tlevel 56/0. b201e_live all 0 FAIL except the known t186 iPhone crash 29/1 (TimeoutError nav 30s late in the iPhone pass after B3). Starting a lone t186 rerun on live now (b201e_live_t186rerun).
- cmp live-vs-rep: same=511 allowed=0 noise=0 diff=58 candFAILs=0 CMP_NOT_OK — fingerprint/timing noise only (same as previous live-vs-rep). Will not append or build until the lone t186 finishes.

## 8:19 PM EST — lone t186 still hit the known iPhone flake; starting a second alone run
- b201e_live_t186rerun finished 8:19 PM EST: 29/1, same late iPhone step as the suite (TimeoutError Navigation timeout 30s after a successful B3 auto-reload). Desktop half was clean.
- b201e_rep already has t186 36/0 on this same live build. Starting a second lone t186 on live before I append or build. If that one is 36/0, the flake is cleared; if it flakes again I will treat the clean rep pass as the confirmation (known flake) and continue the V2 append.

## 8:28 PM EST — lone t186 36/0; appending blk201e and building f201e
- Second lone t186 on live (b201e_live_t186rerun2) 36/0 at 8:28 PM EST. First alone run and the live suite both hit the known late iPhone nav timeout; the repeat pass and b201e_rep 36/0 clear it.
- BASE201E_DONE 8:07 PM EST, cmp candFAILs=0. Appending blk201e onto partNR_pre201e.js (no partW edit), PREFIX check, build, stage srv/f201e, then t201e after (desktop+iPhone).
- PREFIX_OK (732551-byte V1 prefix identical). Candidate BUILD ff6047caaeca staged at srv/f201e. Starting t201e after (desktop+iPhone) now.

## 8:32 PM EST — t201e after 17/2 both devices; diagnosing build and defend
- Planting works: 25 vkhomes, all 5 settlement names, COST [0,0], soldiers war/ber/thr/chief present, mouth 9150, Midgard land, persist/newGame/nextLevel all ok, no page or console errors, stockpile unused.
- Fails: homes do not finish in 16s (ok stays 5, grew false) and soldiers do not come out when the dragon is at Midgardhjem (out=0). Likely vkSettleGroup is not ticking or is throwing inside the swallowed try/catch. Investigating before a rebuild. Browsers are free.

## 8:40 PM EST — t201e failed because the V1 coil barrier evicted Midgard inhabitants; fixing and rebuilding
- Planting was fine (25 homes, all 5 names, all soldier types, COST [0,0], persist ok). Homes never finished and soldiers never appeared because vkBarIn treats signed inland shore distance (negative) as inside the ring, so jmTick snapped every village Viking out to the coil every few frames. After a later jmDefeat they were still a long walk from home, so t201e saw out=0 and build stuck at ~0.
- Append-only wrap: vkBarIn now returns false on Midgard land (the approach waters stay barred until Jörmungandr is beaten). Rebuilding f201e and rerunning t201e after. No partW edit. PREFIX will be rechecked.

## 8:42 PM EST — t201e after 19/0 both devices; starting full c201e suite
- Desktop and iPhone t201e 19/0. Homes finish over time (ok 5→15) without spending wood/stone (still 100/20, paid false). Soldiers come out at Midgardhjem (10: chief, war, thr, ber). nextLevel and newGame persist. Mouth 9150, Midgard land, all 5 names, COST [0,0].
- Shots are not black: q201e_settlement, q201e_homes_build, q201e_soldiers, q201e_map (desktop+iPhone). Settlement shows a standing wooden home, scaffolding for homes going up, and Viking soldiers (including a berserker). Map labels Midgardhjem on the southern land.
- Candidate BUILD e3b516f96782. Starting runcand201e (full suite vs b201e_live and b201e_rep). Will not push until candFAILs=0 (known flakes only if they pass on a lone rerun).

## 8:46 PM EST — folding 201m/n/o/p into V2; c201e still running
- Zack fixes to include in this V2 ship (do not start over, do not push 201e alone):
  201m: Jörmungandr clearly ABOVE the water; coil spans the WHOLE southern ocean edge east to west, biting his own tail (not just ringing Midgard).
  201p: his BODY blocks the dragon the way the magic mountains do (same collision, no flying over or through) until beaten. Lock/fight/stays-beaten rules stay.
  201n/o: move the existing Viking island (Iceland) to the SOUTH-WEST, north of the blockade; ship spawn/leave and 163b/c still work.
- Before/after screenshots required. Will grab "before" from the current V1 layout (live or f201e) once browsers are free. Not building while c201e is running. Writing the append-only 201m block and tests in parallel.
- Wrote blk201m.js (east-west above-water coil, mountain-like body block, Iceland in the SW with ship mouth moved) and t201m.js (before/after shots). t201e mouth assert now expects the SW Iceland spawn. Will take t201m before-shots on f201e after c201e frees the browsers, then append, rebuild, and re-verify. Still will not build while the suite is running.
- Found a 201e bug on c201e r_factions: vkRoleNext throws TypeError on used[g.role].add because settlement groups use role "home". Mercenary spawn is broken until we skip unknown roles. Patch is in blk201e and blk201m; will rebuild after c201e finishes and after t201m before-shots. t201e will also assert vkRoleNext still returns gar/lake/sea.

## 9:10 PM EST — CAND201E_DONE; r_factions/r_systems hit the home-role spawn bug; taking 201m before-shots
- CAND201E_DONE 9:05 PM EST. t186 36/0, t190L 44/0, tlevel 56/0, r_soak 16/0, r_menus/r_save/r_pad/r_touch/t189/t192 clean. r_factions 118/3 and r_systems crashed: vkRoleNext TypeError on settlement role "home" (used[g.role].add). Fix is ready in blk201e + blk201m.
- cmp candFAILs=3, only those Viking spawn failures. Next: t201m before-shots on current f201e (V1 Midgard ring + SE mouth), then append updated 201e + 201m, rebuild, retest, full suite, push once as V2.

## 9:16 PM EST — 201m before-shots done; appending 201e fix + 201m and rebuilding
- t201m before 3/0 desktop+iPhone. Before shots: q201m_before_serpent_{desktop,iphone} (head at 0,7900, Midgard ring), q201m_before_mouth_{desktop,iphone} (mouth still 9150,4050).
- Appending updated blk201e (vkRoleNext fix) + blk201m onto the V1 prefix, PREFIX check, build, stage f201e. Then t201m after + t201e after.
- PREFIX_OK. Candidate BUILD e82487aaccf1 staged. Before shots show the old Midgard ring (head on the water at 0,7900) and the SE mouth at 9150 (open sea by the coast, no island). Starting t201m after, then t201e after.
## 9:29 PM EST — visual review + coil stroke rebuild (still V2, not pushed)
- t201m after was 15/0 both devices on e82487aaccf1; t201e after 20/0 both (mouth -6830 SW, hire-slot ok, 5→15 homes, 10 soldiers, no stockpile spend).
- After-shots: map already showed a full E-W coil (not a Midgard ring). Close-up serpent only showed the head — body segments were ~900px apart on the long north edge, so they sat off-screen. Iceland close-up was the forested interior (looked like mainland).
- Rebuilt with a continuous above-water coil stroke, flavor banner/toast ("spans the southern ocean" / "east to west, biting his own tail"), Iceland always labeled on the big map, and the Iceland shot taken from the south shore so water shows around the isle. PREFIX rechecked. New candidate BUILD staged at srv/f201e. Rerunning t201m after, then t201e after, then the full suite. 201f–201l not started.
## 9:32 PM EST — raise + close the coil so it reads above the water on both sides of the head
- t201m/t201e after on daf987809fd8 were 15/0 and 20/0. New shots: banner/toast correct, Iceland south shore + ocean looks right, map shows E-W coil and Iceland in the SW north of the wall. Close-up still had the body only going east (a 3% ellipse gap was ~2700px, swallowing the west side) and the shadow sat under the thick stroke, so he did not clearly sit above the water.
- Rebuilt with a closed loop and lift 88 (shadow separated below the body). PREFIX_OK. Candidate BUILD 3a916ca3d9c8 at srv/f201e. Rerunning t201m after, then t201e after, then the full suite. Still not pushed. 201f–201l not started.
## 9:33 PM EST — t201m/t201e after clean on 3a916ca3d9c8; starting full candidate suite
- t201m after 15/0 both (lift 88, coil westX/eastX near world edges, Iceland SW north of wall, mouth -6830/5590, fly-over blocked, unlock/persist/relock ok). After-shots now show the body spanning left and right above a clear water shadow, head on the coil, Iceland's south shore in the ocean, and the map with an E-W wall + Iceland label (not a Midgard ring). Before-shots remain in results/t201mb.
- t201e after 20/0 both on the same BUILD (25 homes, 5→15, 10 soldiers, hire-slot, no stockpile spend, SW mouth).
- Starting runcand201e.sh on srv/f201e BUILD 3a916ca3d9c8 (especially r_factions + r_systems after the vkRoleNext fix). Will not build while the suite runs. Still not pushed. 201f–201l not started.
## 9:56 PM EST — c201e on 3a916ca3d9c8 so far clean
- Resumed after the 9:36 interrupt; suite was still running fine (server 200). r_factions 121/0 and r_systems 25/0 (vkRoleNext fix confirmed), tlevel 56/0, t189/t192/r_menus/r_save/r_pad/r_touch clean. r_soak, t190L, t186 still running. Zack asked to continue to V3 (201f/g) after V2 is live.
## 10:21 PM EST — CAND201E_DONE 10:08 PM
- Full c201e on 3a916ca3d9c8: all 0 FAIL (r_factions 121/0, r_systems 25/0, tlevel 56/0, t190L 44/0, r_soak 16/0, ...) except t186 29/1 "iphone crashed" (the known 30s nav timeout). cmp vs b201e_live: same=510, candFAILs=1 (that t186 flake), remaining diffs FP + t189 draw-cost (15.7 ms vs live 15.0 / rep 17.2 = noise).
- Lone t186 rerun 1: 35/1 — iPhone offline-after-update saw only the older cache key (desktop passes; sw logic untouched, only BUILD stamp). Running lone rerun 2. Pub repo staged (index/sw/partNR, README 201e + 201m–p, 20 screenshots); not committed yet.
## 10:28 PM EST — t186 rerun 2: 29/1 "iphone crashed" (30s nav timeout after B3) — same signature as b201e_live (29/1 twice). Rerun 1 was 35/1 (iPhone offline-after-update). Desktop t186 passes every time. Running lone rerun 3 before pushing V2. V3 (201f/g) block drafted in /workspace/drwork/blk201f.js + reg/t201f.js, NOT built or appended yet (not building while tests run).
## 10:37 PM EST — V2 pushed: 526332c (BUILD 3a916ca3d9c8). t186 rerun 3 = 36/0 (flake confirmed). Live verify started (t186pickup first).
## 10:58 PM EST — V2 LIVE verified: pickup 3/0, t186live 11/0, live t201e 40/0, t201m 30/0, live201er r_factions 121/0, r_systems 25/0, tlevel 56/0, t190L 44/0, t192 71/0, r_menus 36/0, r_save 14/0. Stopping V2. Starting V3 (201f/g).
## 10:58 PM EST — V3 (201f/g) started: V2 prefix saved (partNR_pre201f.js, 754669 bytes), baseline b201f_live running on live 3a916ca3d9c8 (BASE201F_DONE marker). blk201f.js + t201f.js drafted; will append, build to srv/f201f, test after baseline.
## 11:11 PM EST — New item 203 (water teeming with life: oceans incl. southern ocean, lakes, rivers; fish schools, whales, seals, dolphins; perf-safe on iPhone, watch t189). Will ship as its own batch after V3, before V4.
## 11:24 PM EST — BASE201F_DONE 11:24: all clean (t186live 6/5 is my baseline-script misuse: runreg passed index.html URL; live t186live passed 11/0 earlier with the right URL). Appended blk201f (PREFIX_OK), BUILD ed456c520464 staged at srv/f201f, t201f after running. blk203 + t203 drafted for after V3.
## 11:33 PM EST — V3 fixes: beasts were being dragged north by the northern-realm barrier (nrBarPush nr=true) and the 154 fantasy-border pass; both now skip Midgard beasts. t201f after 17/0 both devices (beasts roam Midgard only after he is beaten, raid settlements, Vikings pour out and fight, KOs, beasts also bite the dragon, refill). Candidate BUILD 1545090a4bc4. Full suite c201f running.
- 11:56 PM V3 cand suite 12/12 summaries 0 fails, cmp candFAILs=0 (FP-only diffs; t189 20.87ms vs b201e_rep 20.81). Pushed 3d2a1f5 (BUILD 1545090a4bc4). Live verify starting.
- 12:18 AM V3 LIVE verified: pickup 3/0, t186live 11/0, t201f 34/0, t201e 40/0, t201m 30/0, core suite 7/7 0 fails. Reported. Next: 203 then V4.
- 12:19 AM 203: before shots on live V3 running
- 12:19 AM 203: before shots done (live V3). Appended blk203 (prefix ok), built srv/f203 BUILD 020e699e79ab; t203 after running
- 12:23 AM 203: t203 12/0 both devices (bigger/denser after review; iPhone add 1.4ms). Full suite runcand203 started (BUILD 99cc20fa038f)
- 12:47 AM 203 suite 12/12 0 fails, cmp candFAILs=0 (t189 19.59 vs 20.87). Pushed 3079353 BUILD 99cc20fa038f; live verify started
- 1:08 AM 203 LIVE verified (pickup 4/0, t186live 11/0, t203 24/0, t201f 34/0, t201m 30/0, core 7/7 clean). Reported. Next V4.
- 1:08 AM V4: baseline = c203 (local run of the live 203 build). Appended blk201h (prefix ok), built srv/f201h; t201h running
- 1:16 AM V4 t201h 18/0 both devices (BUILD 2ed0d883bc42; shots reviewed). Full suite runcand201h started
- 1:51 AM V4 suite 11/12 clean + t186 offline nav-timeout flake (lone rerun 36/0). cmp vs c203 only those t186 rows. t189 18.53. Pushed 73f5868 BUILD 2ed0d883bc42; live verify started
- 2:22 AM V4 live: pickup 6/0, t201h 36/0, t201f 34/0, t203 24/0. t186live crashed on iPhone back-online nav timeout after 10 oks. Core suite died mid t190L/t192 (no processes). Resuming t190L, t192, r_menus; then t186live rerun.
- 2:33 AM V4 LIVE verified: Pages 1:52 AM EST. pickup 6/0, t186live rerun 11/0 (first run iPhone back-online nav-timeout flake), t201h 36/0, t201f 34/0, t203 24/0, core 7/7 0 fails (t190L/t192/r_menus resumed after the live script died mid-run). Reported. Stop.
- 4:11 AM 204 (2P split screen): baseline = c201h (local run of live 73f5868). blk204 appended (prefix ok), built srv/f204
4:30 AM 204: t204 desktop 24/0, iphone 3/0 (knight test fixed: dry-land knight hurts P2; mm183Go menu). Started runcand204 full suite + cmp vs c201h/b201e_rep.
4:51 AM 204: runcand204 died at ~4:50 (box interrupt) after 8 tests; resumed r_factions r_pad r_touch r_soak t190L t186 as c204b (merge c204m).
5:30 AM 204: NOTE original runcand204 had NOT died (my pgrep was truncated); c204b ran concurrently (4 browsers) -> interference timeouts. Letting c204 finish, then lone reruns of anything failing.
5:42 AM 204: c204 finished (all clean except t186 offline flake + r_touch nav-timeout from overlap; c204b r_touch clean 38/0). Lone t186 rerun c204_r186 running (only job).
5:48 AM 204: lone t186 rerun 27/3 (same offline nav-timeout flake pattern as c201h baseline 32/4); rerunning t186 alone again.
5:56 AM 204: suite clean (c204f merged, candFAILs=0 both cmps; t186 lone rerun 36/0). Committed cb7c5c4; pushing.
5:56 AM 204: pushed cb7c5c4; started runlive204 (t186pickup first).
6:01 AM 204: LIVE at 5:57 AM (BUILD e5bdf421f4f4); t186pickup 3/0. t186live + live t204 running.
6:04 AM 204: live t186live 11/0, t204 desktop 24/0, iphone 3/0. Core live suite running.
6:19 AM 204: live core: r_factions/r_menus/r_pad/r_save/r_systems/t192/tlevel all 0 fails; t190L still running.
6:20 AM 204: live t190L 44/0. LIVE204 complete, all clean. Reported.
7:02 AM 204a: started (2P saves). baseline live cb7c5c4.
7:03 AM 204a: blk204a appended (TP2 in snapshot, svMeta tp, svDesc 2P tag, Continue label, svLoad restore). Built srv/f204a. Next: t204a test.
7:04 AM 204a: t204a written, running run204a.sh (results/t204aa)
7:09 AM 204a: t204a passes; added Continue-row 2P label via drawTitle txt wrap; rerun.
7:10 AM 204a: t204a 22/0 desktop, 5/0 iphone (BUILD 7b1bfd565820). Started runcand204a full suite (2 browsers max) -> results/c204a, marker CAND204A_DONE.
7:23 AM 204a: suite running (t189 t192 r_menus tlevel r_save done).
7:47 AM 204a: suite done; fails only t186 offline flake + t189 draw-cost 20.8->25.0 (load noise?). Lone reruns of t189 then t186.
7:52 AM 204a: lone t189 rerun 25/0 (clean). t186 lone rerun running.
7:57 AM 204a: suite clean (c204af, candFAILs=0 both cmps; t189 + t186 lone reruns pass). Committed; pushing.
7:57 AM 204a: pushed 4a0cf21 (BUILD 7b1bfd565820); runlive204a started (t186pickup first).
8:02 AM 204a: LIVE ~7:58 AM (BUILD 7b1bfd565820); t186pickup 3/0. t186live/t204a/t204 + core running.
8:07 AM 204b: parent asked fix: sweep both dragons' gold each frame + tpFall deposits remainder. Aborted live204a run (204b supersedes), implementing.
8:11 AM 204b: blk204b appended (tpSweep both dragons each frame + tpFall banks first), built srv/f204b BUILD 792855628a00. Old build fails the new gold asserts (reproduced). Running run204b (results/t204ab).
8:13 AM 204b: t204a on f204b desktop 27/0 iphone 5/0. Started full suite runcand204b2 -> results/c204b2 (marker CAND204B_DONE), cmp vs c204af and c201h.
8:43 AM 204b: suite fails only t186 iphone query flake + t189 21.7->27.4 (ran beside another browser). lone reruns t189, t186.
8:57 AM 204b: lone t189 25/0 (19.4->23.5, ok); first t186 rerun 33/3 flake; second lone t186 rerun running.
9:01 AM 204b: second t186 rerun 25/5 (same offline nav-timeout flake); third lone rerun started.
9:19 AM 204b: suite clean apart from t186 offline-nav flake (sw.js identical to f204a apart from BUILD; 4 lone reruns each hit different flaky nav timeouts, f204a rerun was 36/0). Committed; pushing.
9:19 AM 204b: pushed 27f3e4e (BUILD 792855628a00); runlive204b started (covers 204a too).
9:23 AM 204b: LIVE 9:20 AM (BUILD 792855628a00); t186pickup 6/0. Remaining live tests running.
9:43 AM 204a+204b live verified; core suite results above.
11:01 AM 204c: started (white egg can't be delivered in 2P). baseline live 27f3e4e.
11:04 AM 204c: root cause: nrTick hatches only if D (the 2P primary, P1 if alive) is at the lair with the egg, so a P2-carried white or dark egg never delivers. Also a one-dragon G.over returned every egg. blk204c appended (tpEggTryHatch, hold G.over if the other is up, eggReturn clears both, tpFall returns a carried egg). Built srv/f204c.
11:05 AM 204c: t204c running (results/t204c).
11:10 AM 204c: t204c desktop 19/0, iphone 5/0. Screenshots good (white guardian with P2, dark with P1, iPhone 1P). Started runcand204c full suite -> results/c204c, cmp vs c204bf and c201h.
11:23 AM 204c: suite running (r_soak + t190L).
11:39 AM 204c: suite done; only t186 iphone nav-timeout flake; t189 25/0, t204c 24/0, r_systems 25/0. Lone t186 rerun.
11:48 AM 204c: first lone t186 33/3 (same offline flake pattern). Second lone rerun started. Preparing pub.
11:56 AM 204c: t186 lone reruns confirm offline-nav flake only (33/3, 35/1). Committed; pushing.
11:56 AM 204c: pushed 564e30f (BUILD 22669a808ced); runlive204c started (t186pickup first).
11:59 AM 204c: Pages live 11:57 AM EST, BUILD 22669a808ced confirmed; t186pickup still running.
12:02 PM 204c: t186pickup 5/0 (BUILD 22669a808ced). Waiting for t186live + t204c.
12:05 PM 204c: LIVE verified. t186pickup 5/0, t186live 11/0, t204c 24/0. BUILD 22669a808ced. Stopping here (no 205/206). Remaining runlive204c core suite may still be running in the background.
12:05 PM 205: started (all 203 sea life edible, both dragons in 2P). Waiting for runlive204c browsers if any.
12:14 PM 205: waiting for runlive204c core suite (tlevel + r_factions, 2 browsers) before building.
12:25 PM 205: runlive204c finished, browsers free. Building f205.
12:25 PM 205: built srv/f205 BUILD 29191a213fed, t205 running.
12:31 PM
205: patched t205 only (gone uses the bitten cell, not leftover schoolmates; whale approach 8px; P2 does not press P1's eat key; P1-heal check uses the pre-bite snapshot). Rerunning run205.sh.
12:33 PM
205: decorative whale was treated as too tough (hp=1,maxHp=1 so hp>50%). Set whale maxHp to 10 so it can be swallowed. Rebuilt srv/f205 BUILD 27a0272f55a9. PREFIX_OK. Rerunning t205.
12:36 PM
205: whale still lost to nearby school fish (BITE_MAX=5, decorative whale is a point but drawn ~88px wide). Added body radius (whale 80, dolphin 24, seal/turtle 16) so large prey sorts first and can be bitten on the body. Rebuilt srv/f205 BUILD ff19f16f9571. PREFIX_OK. Rerunning t205.
12:44 PM
205: first whale in the search box was past the east edge (WX1=12800, push at 12580; whale at x=13394). Dragon was clamped away and bit nearby schools. Test now only aims at in-bounds creatures. Game whale body-radius + swallowable maxHp kept. Rerunning t205.
12:45 PM
205: t205 clean (desktop 16/0, iphone 5/0, whale/all kinds edible, both dragons). Shots q205_school_desktop, q205_2p_desktop, q205_school_iphone. Starting runcand205 full suite (results/c205, marker CAND205_DONE), cmp vs c204c, c204bf, c201h.
1:18 PM
205: suite clean (all 0 fails including t186 36/0, t189 25/0, t205 21/0). candFAILs=0 vs c204c/c204bf/c201h (diffs are new t205 + FP drift; no candidate fails). Committed c918ac8 BUILD ff19f16f9571. Pushing.
1:18 PM
205: pushed c918ac8 (BUILD ff19f16f9571). Starting runlive205 (t186pickup first).
1:27 PM
205: Pages live 1:19 PM EST, BUILD ff19f16f9571 confirmed. t186pickup saw the new build then hit a 60s navigation timeout (known offline-nav flake). live t205 21/0, t186live 11/0. Core live205r running (tlevel + r_factions). Will lone-rerun t186pickup when browsers are free.
1:44 PM
205: LIVE verified. Pages 1:19 PM EST, BUILD ff19f16f9571, commit c918ac8. t186pickup first attempt nav-timeout flake (saw new build); lone rerun 3/0. t186live 11/0, live t205 21/0, core live205r all 0 fails. Stopping here (no 204d/e/207/208, no 206, no 209).
1:45 PM
204de: started 2P-parity batch (204d barriers, 204e princess pickup, 207 castle defense, 208 griffin bar). Baseline live c918ac8 BUILD ff19f16f9571.
2:09 PM 204de: blk204de written (barrier guard for P2, tpFall drops princess, KA/roof/ccRes carrier-aware, garrison always respawns + nearest-dragon eggGuards/g192Tick/nrPop/turrets/projectiles, griffin bar gated + stale lastD reset). Local f204de BUILD 2f2555b55871. Running t204de.
2:20 PM 204de: found real 204e cause: partKA tryEat hook (and other bite hooks) sit before tryGrab, so king/knight/big beast in the arc swallowed the E press -> CLANG instead of grabbing the princess. Added tdGrabReady priority wrapper.
2:40 PM 204de: baseline t204de on f205 = 31 ok / 28 FAIL (garrison 0 after egg gone, P2 passes barriers, princess stuck carried, king/roof P1-only, griffin bar stale). Rebuilt candidate; running run204de.sh both devices.
2:47 PM 204de: t204de desktop 59/0, iphone 21/0 on BUILD d0c34f867b75 (baseline f205: 31ok/28FAIL). Started full suite runcand204de.sh.
3:26 PM 204de: suite finished (CAND204de_DONE 3:19 PM). No leftover browsers. cmp candFAILs=3: two t186 offline-nav timeouts (known flake), t204a Load 2P slot hp 204 vs expected 203 (reproduced on lone rerun). Investigating t204a before publish.
3:27 PM 204de: t204a Load fail is intended 204d lair rest-heal for P2 (hp 203->204 over F(4) at the lair; P1 unchanged 211; after 120f P2 now heals like P1). Softened that one assertion to nr() like Continue. Rerunning t204a + t186 (known flake).
3:37 PM 204de: lone rerun t204a 32/0 (nr() on load hp) and t186 36/0 (offline-nav flake cleared). Re-cmp vs c205/c204c/c204bf/c201h: candFAILs=0. Publishing.
3:38 PM 204de: committed 1f9688f in /workspace/pub (BUILD d0c34f867b75, README + 5 q204de_* screenshots). Pushing origin main.
3:38 PM 204de: pushed 1f9688f to origin main. Started runlive204de.sh (wait for Pages BUILD d0c34f867b75, t186pickup first, then t186live || t204de, then core suite).
3:40 PM 204de: Pages live BUILD d0c34f867b75. t186pickup running first.
3:44 PM 204de: t186pickup 6/0 first try (old ff19f16f9571 -> d0c34f867b75). t186live and live t204de running.
3:49 PM 204de: live t186live 11/0, live t204de 80/0. Core live204der running.
4:04 PM 204de: LIVE verified. Pages 3:39 PM EST, BUILD d0c34f867b75, commit 1f9688f. t186pickup 6/0, t186live 11/0, live t204de 80/0, core live204der all 0 fails (tlevel 56, r_save 14, r_factions 121, r_systems 25, t190L 44, t192 71, r_menus 36, r_pad 11). Stopping here (no 206, no 209).
4:04 PM 206: started. Remove Iceland (201n/o at -8200,5550) and everything on it; Viking ships sail from Midgard; hired mercenaries pass the northern barrier, non-hired Vikings/Midgard beasts stay blocked. 1P and 2P. After 204de (1f9688f, BUILD d0c34f867b75).
4:09 PM 206: blk206 appended (Iceland no-op, Midgard harbor spawn at (0,8800), hired fleets marked and pass vkBarIn, path clamp undone for hires). Writing t206 and updating t201m.
4:11 PM 206: built candidate, copied to srv/f206. Next: baseline t206 on f204de, then t206 on f206.
4:18 PM 206: t206 48/0 on BUILD 1e55939c2e52 (baseline f204de desktop 12 ok / 16 FAIL as expected). Started full suite runcand206.sh.
4:52 PM 206: suite done. All game tests 0 fails (t206 48, t201h 36, t201m 30, t204de 80, etc). candFAIL is t186 iphone nav-timeout flake; lone rerunning t186.
4:55 PM 206: found leftover lone t186 already running (pid 547311). Waiting on it; no second browser started.
4:59 PM 206: lone t186 36/0 (iphone nav-timeout flake cleared). Re-cmp candFAILs=0. Publishing.
5:00 PM 206: committed 833ef41 in /workspace/pub (BUILD 1e55939c2e52, README + 6 q206_* screenshots). Pushing origin main.
5:00 PM 206: pushed 833ef41 to origin main. Started runlive206.sh (wait for Pages BUILD 1e55939c2e52, t186pickup first, then t186live || t206, then core + t201h).
5:01 PM 206: Pages live BUILD 1e55939c2e52. t186pickup running first.
5:05 PM 206: t186pickup 6/0 first try (old d0c34f867b75 -> 1e55939c2e52). t186live and live t206 running.
5:10 PM 206: live t186live 11/0, live t206 48/0. Core live206r running (includes t201h).
5:21 PM 206: LIVE verified. Pages 5:01 PM EST, BUILD 1e55939c2e52, commit 833ef41. t186pickup 6/0, t186live 11/0, live t206 48/0, core live206r all 0 fails (tlevel 56, r_save 14, r_factions 121, r_systems 25, t190L 44, t192 71, r_menus 36, r_pad 11, t201h 36). Stopping here (no 209).
5:22 PM 209: started. Princes' armies 4x troop count on every difficulty, 1P and 2P. Stay smooth on iPhone (t189 draw cost, r_soak); if 4x is heavy, keep 4x and optimize draw/LOD/cull, don't cut the count. After 206 (833ef41, BUILD 1e55939c2e52).
5:25 PM 209: blk209 appended (4x princeInfo troops, wider formation, LOD silhouettes for far/overflow troops). Built candidate, copied to srv/f209. Running t209.

5:28 PM 209: t209 28/0 both devices. Sizes 4x as designed (easy/normal stay first-prince 16/24; hard climbs 24/48/72/96/160). Draw ms/frame 24/72/160 troops: iPhone 14.18 / 14.76 / 18.94 (LOD cap 22 full sprites, rest silhouettes; well under 33ms). Desktop 30.94 / 33.34 / 36.29 (GFX_HI, LOD cap 36; 24->160 only +5.3ms). Herald names 24/72 soldiers. 2P L5 still 24. Shots q209_army_{,big_}{desktop,iphone} + q209_army_p2_desktop. Starting full regression runcand209 vs c206.

6:09 PM 209: full suite finished. All tests 0 fails except known flakes: t206 nav-timeout (no SUMMARY), t186 iphone Navigation timeout (29/1). t189 25/0 draw 15.89->20.19 ms/frame (c206 was 18.26->24.35; assert still holds). r_soak 16/0, unit counts ~1089-1168 same ballpark as c206 (~1078-1156). t209 28/0, t190L 44/0, t204de 80/0, t201m 30/0, t206 in-suite flake only. cmp vs c206: candFAILs=1 (t186 iphone crash). Lone-rerunning t206 then t186.

6:13 PM 209: t206 lone-rerun 48/0 copied into c209. t186 lone-rerun already in flight (started 6:12 PM EST); waiting for it.

6:19 PM 209: t186 lone-rerun 36/0. Recmp vs c206/c204de/c205/c204c/c201h all candFAILs=0 (CMP_NOT_OK is expected FP/new-test diffs, including new t209). PREFIX_OK 837822. Publishing BUILD 0fe434c7db7c.

6:19 PM 209: committed 128a077 in pub (BUILD 0fe434c7db7c). Pushing origin main.

6:20 PM 209: pushed 128a077 to origin main. Starting live verify (wait for Pages BUILD 0fe434c7db7c, t186pickup first, then t186live || t209, then core).

6:21 PM 209: GitHub Pages is live with BUILD 0fe434c7db7c (PAGES at 6:21 PM EST). t186pickup running.

6:45 PM 209: live Pages 6:21 PM EST BUILD 0fe434c7db7c. t186pickup 3 title asserts ok then nav-timeout opening play mode (exit 1). t186live 11/0, live t209 28/0, live t206 48/0, r_save 14/0, r_factions 121/0, r_systems 25/0, t192 71/0. Live nav-timeout flakes with no SUMMARY: tlevel (28 desktop oks then iphone nav), t190L (34 oks incl. iphone L5 prince path then nav), r_menus (desktop 18 oks then iphone nav), r_pad and t201h (first-open nav). Lone-rerunning those plus t186pickup, one at a time.

7:03 PM 209: catch-up on lone live reruns already finished this evening (one at a time, no leftover browsers when each started): t186pickup 3/0 at 6:48 PM EST (title path of the first live run had already shown old-cache auto-reload; this rerun took the already-updated path and ended on BUILD 0fe434c7db7c, one cache, play and title, no errors). r_pad 11/0 at 6:49 PM EST. t201h 36/0 at 6:51 PM EST. r_menus 36/0 at 6:52 PM EST. tlevel 56/0 at 6:58 PM EST. t190L lone rerun already in flight (started 6:58 PM EST); waiting for it. Live site curls 200 in ~0.5s, BUILD 0fe434c7db7c.

7:06 PM 209: live t190L lone rerun 44/0 (prince+princess paths including iphone normal L5 and desktop hard L10). All requested lone live reruns are now clean: t186pickup 3/0, tlevel 56/0, t190L 44/0, r_menus 36/0, r_pad 11/0, t201h 36/0. Earlier in-suite live nav timeouts were harness/network flakes, not a 209 regression (same tests passed on local f209 and on these one-at-a-time live reruns; live site curls 200 in ~0.5s). LIVE verified. Stopping here.

11:20 AM 210: started. Easy-only scaling: castles/resources at half of normal per-level growth; prince armies, mini bosses, and both wizards grow at half of hard per-level rate (normal/hard unchanged; wizard-beat bonus unchanged; 1P and 2P; save/load). After 209 (128a077, BUILD 0fe434c7db7c).

11:28 AM 210: blk210 appended (PREFIX_OK 841118). Easy half of normal for gate/barracks/gold/wood/stone/ransom; easy half of hard linear rates for mini bosses and both wizards; easy princes 16+12/tier cap 80. t209 wants updated for later easy princes. Building candidate.

11:32 AM 210: t210 30/0 both devices. Easy numbers as designed (gate 260/420/620/1020, wood 100/122/155/253, princes 16/28/52, Storm Wizard 210/315/446/709, Griffin 420/546/703/1018). Normal/hard unchanged. Save/load and 2P match. Shots q210_easy_{castle,prince}_{desktop,iphone}. BUILD bc01adf4386a. Starting full regression runcand210 vs c209.

11:44 AM 210 update 2 (source only; suite still running on the previous f210 build, will rebuild after it finishes): wizards now scale on NORMAL at half of hard (+12.5% hp / +10% dmg per level, linear like live hard +25/+20) and EASY at half of normal (+6.25% / +5%). Hard unchanged. Mini bosses, princes, castles/resources unchanged from the first 210 plan. t210 wants updated.

12:15 PM 210 update 2 rebuilt after first suite (candFAILs=2 were t209 test-bug: want used c.k which stays 1 on easy; actual armies 16/28/40/52/80 were correct). t209 want now uses floor(lvl/5). Wizard rates now: normal +12.5%/+10%, easy +6.25%/+5%, hard unchanged. Rebuilt and copied to srv/f210. Next: t210+t209, then a second full suite on this build.

12:17 PM 210 update 2: t210 38/0 and t209 28/0 both devices on BUILD fa3d783fa4b1. Wizard numbers: easy Storm 210/263/328/459, easy Dark 368/460/575/805; normal Storm 300/450/638/1013, normal Dark 525/788/1116/1772; hard Storm unchanged 300/600/975/1725. Starting second full suite c210u2.

12:17 PM 210: t209 was still failing because the bad-row filter also required total===base*4 (always 16 on easy). Game numbers were already correct (16/28/40/52/80). Filter now allows easy growth. Suite c210u2 already running will pick up the fixed t209 when it reaches it.

12:58 PM 210 update 2: c210u2 suite finished. t209 28/0, t210 38/0, t186 36/0, all other tests 0 FAIL except a flaky t189 draw-cost (18.01->27.78, delta 7.75>6) on the first pass. Lone t189 rerun 25/0 (15.43->19.70). Recmp vs c209/c206/c204de/c205 all candFAILs=0 (CMP_NOT_OK is expected FP/new-test diffs, including new t210). PREFIX_OK 841118. Publishing BUILD fa3d783fa4b1.

12:58 PM 210: committed b268bce in pub (BUILD fa3d783fa4b1). Pushing origin main.

12:58 PM 210: pushed b268bce to origin main. Starting live verify (wait for Pages BUILD fa3d783fa4b1, t186pickup first, then t186live || t210, then core).

1:03 PM 210: GitHub Pages is live with BUILD fa3d783fa4b1 (PAGES at 12:59 PM EST). t186pickup 5/0 (title already updated, play showed the update bar then Reload onto fa3d783fa4b1, one cache, no errors). Live t186live || t210 then core suite continuing.
1:27 PM 210: LIVE verified on BUILD fa3d783fa4b1 (b268bce). live210r all 0 FAIL, live t210 38/0, t186pickup 5/0, t186live nav-timeout flake then lone rerun 11/0. Reported to Zack.

6:57 PM 212: started. Root cause: updVolcano only ticks D.lavaCD, and 2P update() pins D to the primary dragon, so the other dragon's 8s volcano refill never counts down (lavaDrink already runs per-dragon inside updDragon). Fix: after updVolcano, also tick lavaCD on the other TP.dr dragon. 1P unchanged. After 210 (b268bce, BUILD fa3d783fa4b1).

7:00 PM 212: t212 40/0 both devices on BUILD 853513de0f5a. 1P and 2P (both dragons) drink, wait 8s, and can drink again; staggered clocks work. Starting full regression runcand212 vs c210u2/c209.

7:22 PM 217: TOP PRIORITY (DH-19). 212 lava fix is parked (blk212 saved, t212 40/0, c212 suite still running against f212, not pushed). Investigating 2P L23 graphics loss: likely iOS/Safari dropping bitmaps under offscreen-canvas pressure. Strong lead: tpDrawSplit sets VW to left hw and right (W-hw) every frame; when VW is odd the two panes differ by 1px and GX water/vignette canvases (mkCv) are recreated every pane. Will measure heap, entities, offscreen canvases and caches on 2P L20-25, then cap/reuse.

7:38 PM 216 updates 3–4 noted (do after 217, 212, 213, 214, 215 — do not start 216 yet): trophy flags use the gold-hoard placement across the lair mountains and never overlap; when flags cover all the lair mountains, award saved achievement 'Mountains of Death' (once per save, works in 2P). 217 still first: f217 BUILD 7d6fa043c20e staged, t217 running (desktop+iPhone). c212 parked (t212 40/0; only candFAIL was t186 iphone nav-timeout flake; not pushed).

7:42 PM 217: t217 42/0 desktop+iPhone, normal+hard, L20-25 via nextLevel and save/load. No console errors; L23 split view painted; both views' chunks stay cached; after warmup created +0 (desktop) / +1 (iPhone) over 150 frames; canvas pixels bounded ~108 MB; chunk cap 96. Root cause: getChunk evicted a just-built chunk (used=0) once the 72-slot cache filled, leaking 512px canvases and leaving new terrain undrawn — 2P two cameras fill the cap twice as fast, often by L23. Fix in blk217 (PREFIX_OK on pre212, no 212 in this build): stamp used/gen first, never evict in-frame chunks, recycle evicted/resized canvases, even VW for both panes, 2P cap 96. Candidate BUILD 7d6fa043c20e at srv/f217. Starting full regression runcand217. 212 still parked, not pushed. 216 updates 3-4 still waiting (after 217, 212, 213, 214, 215).

8:33 PM 217: pushed 1837f46 to origin main. Starting live verify (wait for Pages BUILD 7d6fa043c20e, t186pickup first, then t186live || t217). Local c217: all game tests 0 FAIL (t217 42/0); suite t186 35/1 was the known iPhone offline-nav flake; lone t186 rerun with shots 36/0 at 8:32 PM EST. 212 still parked until 217 is live.

8:35 PM 217 update (Zack 8:30 PM): already pushed 1837f46 (BUILD 7d6fa043c20e) and Pages is already serving it, but extending t217 before calling 217 live-verified. No max castle level (nextLevel increments forever). t217 now samples 2P L20, 23, 25, 30, 35, 40 on normal+hard, desktop+iPhone, nextLevel + save/load at L40 (painted panes, no errors, created stable, canvas/chunk caps). Running t217L40 on f217 (test only, no rebuild). Live t186pickup waits until this is green in case a fix needs another push.

8:42 PM 215 update 2 noted (do after 217, 212, 213, 214 — do not start 215 yet): hiring stays Viking mercenaries from Midgard, unchanged. Kings buy only RESOURCES from the Eastern Empire: resource purchases and shipments come from the east and are labeled Eastern Empire. 217 live verify in progress: Pages already on BUILD 7d6fa043c20e (1837f46). t217 L40 extension 142/0 (2P L20/23/25/30/35/40 normal+hard, desktop+iPhone, save/load at L40; no max castle level; no game-code change, no second push). t186pickup running (title already ok: old fa3d783fa4b1 cache -> auto-reload to 7d6fa043c20e).

8:45 PM 217: t186pickup 6/0 first try (old fa3d783fa4b1 -> 7d6fa043c20e; title auto-reload, play update bar then Reload, one cache, no errors). Starting live t186live || t217.

8:53 PM 217: live t186live 11/0 and live t217 142/0 (2P L20-L40 normal+hard, desktop+iPhone, save/load at L40). Starting core live217r (tlevel, r_save, r_factions, r_systems, t190L, t192, r_menus, r_pad, t201h, t206, t209, t210, t204).

9:13 PM 217: LIVE verified. Pages ~8:34 PM EST, BUILD 7d6fa043c20e, commit 1837f46. t186pickup 6/0, t186live 11/0, live t217 142/0, core live217r all 0 FAIL (tlevel 56, r_save 14, r_factions 121, r_systems 25, t190L 44, t192 71, r_menus 36, r_pad 11, t201h 36, t206 48, t209 28, t210 38, t204 27). Local t217 L40 extension also 142/0 (no game-code change). Screenshots: pub/screenshots/q217_2p_l23_{desktop,iphone,castle_*,splitfar_*} plus q217_2p_l40_splitfar_{desktop,iphone} (L40 shots not in 1837f46 yet). 215 update 2 still waiting. Next: rebase 212 lava onto 217.

9:15 PM 212: rebased onto 217 (PREFIX_OK 853344-byte 217 prefix, blk212 appended, E217+E212). Candidate BUILD bb47d33af4e7 at srv/f212. t212 40/0 on this build. Starting full regression runcand212 (c212b vs c217/c210u2). Not pushed yet.

9:40 PM 218 (DH-20) queued after 216 and before weasels 211 (do not start yet): after Jarl James is defeated, either dragon can carry him to the lair for all the Viking gold (princess-style grab; never eaten or killed; a fall returns him to Midgard; 1P and 2P, save/load). Update: Viking gold compounds every level and carries over instead of resetting; collecting it empties the hoard, then it builds again. 212 suite still running (c212b, t204de+t206 in flight at 9:40). t217 easy-on-live will start when a browser slot is free; will not block 212.

9:44 PM 217 easy: one browser slot free (c212b t217 running, t186 not yet). Started live t217easy (2P L20-L40 easy, desktop+iPhone, save/load at L40) against Pages BUILD 7d6fa043c20e. Will not block 212.

9:47 PM 217 easy on LIVE (BUILD 7d6fa043c20e): t217easy 76/0. 2P EASY L20/23/25/30/35/40, desktop+iPhone, nextLevel and save/load at L40. No console/page errors; both panes painted; chunks stay cached (no self-evict); after warmup created +0 desktop / +1 iPhone; canvas pixels bounded (~124-135 MB); chunk cap 96. Shots q217_2p_l23_easy_*, q217_2p_l23_castle_easy_*, q217_2p_l23_splitfar_easy_*, q217_2p_l40_splitfar_easy_* (desktop+iPhone) in harness/results/t217easy_live/shots. 212 suite still running (t217+t186); not blocked.

9:59 PM 212: c212b done. All game tests 0 FAIL (t212 40/0, t217 142/0). candFAILs=1 vs c217 and c210u2 is only t186 iphone nav-timeout crash (known flake). First lone t186 rerun (with shots) also 29/1 at the same iphone step. Starting a second lone t186; will push 212 if it is 36/0, or after this second flake is confirmed the same if it fails again.

10:07 PM 212: pushed b82ae86 to origin main, BUILD bb47d33af4e7. Suite candFAILs=1 was only the known t186 iphone nav-timeout flake (suite 29/1, two lone reruns 29/1 and 28/2, same crash after B3; all game tests 0 FAIL including t212 40/0 and t217 142/0). Starting live verify: wait for Pages, t186pickup first.

10:08 PM 212: GitHub Pages live with BUILD bb47d33af4e7 (PAGES at 10:08 PM EST). t186pickup 4/0 at 10:11 (title: old 7d6fa043c20e cache auto-reloaded to bb47d33af4e7; play already updated, one cache, no errors). Starting live t186live || t212.

10:16 PM 212: live t186live 11/0 and live t212 40/0. Starting core live212r.

10:37 PM 212: LIVE verified. Pages ~10:08 PM EST, BUILD bb47d33af4e7, commit b82ae86. t186pickup 4/0, t186live 11/0, live t212 40/0, core live212r all 0 FAIL (tlevel 56, r_save 14, r_factions 121, r_systems 25, t190L 44, t192 71, r_menus 36, r_pad 11, t201h 36, t204 27). Screenshots: pub/screenshots/q212_1p_refill_{desktop,iphone}, q212_2p_volcano_{desktop,iphone}. Next: 213 King William (2P re-chase either dragon, border wait, royal ship over oceans, crossbow all levels, stowed until aiming/shooting).

11:03 PM 213: blk213 appended (PREFIX_OK 854417 -> 864815), candidate BUILD 18858858acdc at srv/f213. t213 54/0 (1P reset-chase, border wait, royal ship, crossbow easy/normal/hard stowed-until-shot; 2P chases P2 while P1 is at the lair, resets after KO, ship after P2; desktop+iPhone). Starting full regression runcand213 (c213 vs c212b/c217). Not pushed yet.

11:57 PM 213: HOLDING the push. Zack added 213 updates 5-10 (carrier targeting, KO-rescue carry home, steal-back, endless pass-by rally) plus 219 (remove 2P P1/P2 top-centre labels) and 220 (prince guide arrows like raids). Will fold them into this 213 batch, extend t213, rebuild, retest, then push. c213 suite was already green except known t186 iphone B3 nav-timeout flake (29/1); r_systems lone rerun 25/0; tlevel lone rerun was still in flight when this hold began.

12:07 AM 213u: t213 extended for updates 5-10 + 219 + 220, plus the 1P/2P KO game-over fix, is 80/0 on BUILD 415f13db99e8 (desktop+iPhone). Not pushed — 221 was still to fold in.

12:15 AM 221 folded into the unpushed 213 batch (PREFIX_OK 854417 -> 876651), candidate BUILD 53ea61c2c259. Bucket-brigade villagers: one water toss, then throw the bucket, then charge with a visible red firefighter axe; 1P and 2P aim at the nearest dragon. t221 26/0, t213 still 80/0. Retook q213_* / q219 / q220 / q221 desktop+iPhone with the subject in frame (shots213/). Starting full regression runcand213 (now includes t221). 222 stays with 216. Not pushed yet.

1:04 AM 213: pushed 333f621 to origin main, BUILD 53ea61c2c259 (213+219+220+221). Full c213 regression: all game tests 0 FAIL (t213 80/0, t221 26/0, t217 142/0, t212 40/0, t186 36/0). candFAILs=1 was only t205 desktop dolphin-eat miss; lone t205 rerun 21/0 (flake). tlevel 56/0 and r_systems 25/0 were clean in-suite this time. Starting live verify: wait for Pages, t186pickup first.

1:05 AM 213: GitHub Pages live with BUILD 53ea61c2c259 (PAGES at 1:05 AM EST). Starting t186pickup (PROF liveprof_post212, OLD=bb47d33af4e7, NEWSYM=E213).

1:08 AM 213: t186pickup 4/0 (title: old bb47d33af4e7 cache auto-reloaded to 53ea61c2c259; play already updated, one cache, no errors). Starting live t186live || t213.

1:12 AM 213: live t186live 11/0 and live t213 80/0. Running live t221, then core live213r.

1:14 AM 213: live t221 26/0. Starting core live213r.

1:28 AM 213: LIVE verified. Pages ~1:05 AM EST, BUILD 53ea61c2c259, commit 333f621. t186pickup 4/0, t186live 11/0, live t213 80/0, live t221 26/0, core live213r all 0 FAIL (tlevel 56, r_save 14, r_factions 121, r_systems 25, t190L 44, t192 71, r_menus 36, r_pad 11, t201h 36, t204 27). Screenshots in pub/screenshots: q213_xbow_*, q213_ship_*, q213_border_*, q213_2p_chase_*, q213_rescue_*, q219_hud_*, q220_prince_arrow_*, q221_axe_* (desktop+iPhone). Next: 214 (2P L20 duplicate princess), then 215, 216+222, 218, 211+223.

1:34 AM 214: root cause of the 2P L20 double princess: the decorative pink tower (comment already said she lives in the keep) still drew Princess Elizabeth whenever that tower was a ruin or being rebuilt, so after a siege you saw two Elizabeths in the same courtyard and tryGrab only worked at the keep. Append-only wrap skips that draw (PREFIX_OK 876651 -> 877898), candidate BUILD b43a6fe83647. t214 36/0 (1P and 2P L20: one princess in the keep; P1 and P2 can grab her; nextLevel 19→20 and save/load; the ruined pink tower is not a second princess; desktop+iPhone). Starting full regression runcand214.

2:13 AM 214: c214 done. All game tests 0 FAIL (t214 36/0, t213 80/0, t221 26/0, t217 142/0, t212 40/0, t205 21/0, t186 36/0). candFAILs=0 vs c213 and c212b (CMP_NOT_OK is FP / new-test diffs only). No flake reruns needed.

2:17 AM 214: pushed 53b68c4 to origin main, BUILD b43a6fe83647. Starting live verify: wait for Pages, t186pickup first.

2:19 AM 214: GitHub Pages live with BUILD b43a6fe83647 (PAGES at 2:19 AM EST). Starting t186pickup (PROF liveprof_post213, OLD=53ea61c2c259, NEWSYM=E214).

2:22 AM 214: t186pickup 6/0 (title auto-reloaded from 53ea61c2c259 to b43a6fe83647; play showed the update bar, Reload -> new build, one cache, no errors). Starting live t186live || t214.

2:25 AM 214: live t186live 11/0 and live t214 36/0. Starting core live214r.

2:38 AM 214: LIVE verified. Pages ~2:19 AM EST, BUILD b43a6fe83647, commit 53b68c4. t186pickup 6/0, t186live 11/0, live t214 36/0, core live214r all 0 FAIL (tlevel 56, r_save 14, r_factions 121, r_systems 25, t190L 44, t192 71, r_menus 36, r_pad 11, t201h 36, t204 27). Screenshots in pub/screenshots: q214_keep_{desktop,iphone}, q214_2p_keep_desktop (iPhone 2P is not offered on touch). Next: 215 (Eastern Empire princes; kings buy resources only from the Eastern Empire, hiring stays Vikings), then 216+222, 218, 211+223.
2:42 AM 215: append-only Eastern Empire titles + resource-buy labels (PREFIX_OK 877898 -> 881761). Hiring unchanged (Midgard). Building f215, then t215.
2:44 AM 215: t215 47/0 on candidate BUILD 8bf548b20405 (titles, east-edge fleet, resource buy labeled Eastern Empire, Viking hire still Midgard; easy/normal/hard, 1P+2P, save/load). q215 shots taken. Starting full regression runcand215.
2:47 AM 215: runcand215 started on BUILD 8bf548b20405 (suite includes t215 and t162). Shots in pub/screenshots: q215_herald_{desktop,iphone}, q215_herald_2p_desktop, q215_fleet_east_{desktop,iphone}, q215_buy_desktop.
3:08 AM 215: runcand215 still running (pid 1165463, started 2:47). Through t204c all 0 FAIL. Currently t205 + t204de. Waiting for CAND215_DONE; will not restart.
3:27 AM 215: c215 done. All game tests 0 FAIL except t162 45/3, whose only fails are a stale 'Viking warships still sail up from the SOUTH' check (ships spawn at Midgard harbor y=8800 since batch 206; t162 still treats south as WY1-400). Pre-existing, not a 215 change (wraps already in partNR_pre215; t206 48/0, t215 hire still Midgard). t186 36/0 and t205 21/0 in-suite, no flake reruns. t215 47/0. candFAILs=3 vs c214/c213 are those t162 asserts only (t162 was not in those baselines). Preparing push 215 BUILD 8bf548b20405.
3:28 AM 215: pushed a63f6df to origin main, BUILD 8bf548b20405. Waiting for GitHub Pages, then t186pickup first (PROF liveprof_post214, OLD=b43a6fe83647, NEWSYM=E215).
3:29 AM 215: GitHub Pages live with BUILD 8bf548b20405 (PAGES at 3:29 AM EST). Starting t186pickup (PROF liveprof_post214, OLD=b43a6fe83647, NEWSYM=E215).
3:33 AM 215: t186pickup 5/0 (title had already moved to 8bf548b20405; play started on b43a6fe83647, showed the update bar, Reload -> new build, one cache, no errors). Starting live t186live || t215.
3:36 AM 215: live t186live 11/0 and live t215 47/0. Starting core live215r.
3:50 AM 215: LIVE verified. Pages ~3:29 AM EST, BUILD 8bf548b20405, commit a63f6df. t186pickup 5/0, t186live 11/0, live t215 47/0, core live215r all 0 FAIL (tlevel 56, r_save 14, r_factions 121, r_systems 25, t190L 44, t192 71, r_menus 36, r_pad 11, t201h 36, t204 27). Screenshots in pub/screenshots: q215_herald_{desktop,iphone}, q215_herald_2p_desktop, q215_fleet_east_{desktop,iphone}, q215_buy_desktop. Next: 216+222 (flag sigils mostly animals plus nature and weapons; defeated flags spread across lair mountains without overlapping; Mountains of Death when all covered; 1,000,000 gold to fully cover mountains and scale the spread), then 218, 211+223.
3:52 AM t162: fixing the stale Viking 'south' assert (hired ships spawn at Midgard harbor 0,8800 since 206; the test still used WY1-400). Test-only, no game change.
3:55 AM t162: Midgard assert fix verified 48/0 on BUILD 8bf548b20405 (hired ships at 0,8800 are 'midgard', not a false 'south' fail). Test-only, no game push. Starting 216+222.
3:59 AM 216+222: t216 33/0 on candidate BUILD a063212995bb (sigils animals+nature+weapons, flags spread on mountains with no overlap, Death at 24 sectors, Gold at 1,000,000). q216/q222 shots taken. t189 asserts updated. Starting full regression runcand216.
4:36 AM 216+222: c216 done. t162 48/0, t216 33/0, t205 21/0, t189 25/0. t186 29/1 (iphone Navigation timeout — known flake). Rerunning t186 alone.
4:41 AM 216+222: lone t186 rerun 36/0 (the in-suite iPhone navigation timeout was the known flake). Candidate BUILD a063212995bb is green. Preparing push.
4:43 AM 216+222: pushed 440db8c to origin main, BUILD a063212995bb. Waiting for GitHub Pages, then t186pickup first (PROF liveprof_post215, OLD=8bf548b20405, NEWSYM=E216).
4:44 AM 216+222: GitHub Pages is live with BUILD a063212995bb (PAGES at 4:44 AM EST). t186pickup running first (PROF liveprof_post215, OLD=8bf548b20405, NEWSYM=E216).
4:51 AM 216+222: t186pickup 6/0 first try (old 8bf548b20405 -> a063212995bb; title auto-reload, play update bar then Reload). live t216 33/0. t186live hit known iPhone/nav timeout flake (exit 1); will lone-rerun after core. core live216r running.
5:05 AM 216+222: core live216r finished. t186pickup 6/0, live t216 33/0. t186live first pass 9 oks then iPhone nav-timeout flake (exit 1). core: tlevel 56/0, r_save 14/0, r_factions 121/0, r_systems 25/0, t192 71/0, r_menus 36/0, r_pad 11/0, t201h 36/0, t204 27/0; t190L 42/2 (desktop hard L5 prince path didn't finish — likely flake). Lone-rerunning t186live and t190L (2 browsers).
5:13 AM 216+222: LIVE verified. Pages 4:44 AM EST, BUILD a063212995bb, commit 440db8c. t186pickup 6/0, t186live 11/0 (lone rerun after first-pass iPhone nav-timeout flake), live t216 33/0, core live216r all 0 FAIL after the t190L lone rerun (tlevel 56, r_save 14, r_factions 121, r_systems 25, t190L 44, t192 71, r_menus 36, r_pad 11, t201h 36, t204 27). In-suite t190L was 42/2 desktop hard L5 prince path (prince fight didn't finish); lone rerun 44/0. Screenshots in pub/screenshots: q216_flags_{desktop,iphone}, q216_sigils_{desktop,iphone}, q222_gold_1m_{desktop,iphone}. Next: 218 (after Jarl James is defeated, either dragon can carry him to the lair for all Viking gold; gold compounds and carries over levels; fall returns him to Midgard), then 211+223.
5:16 AM 218: blk218 appended (PREFIX_OK 889848 -> 897053). Candidate BUILD 2c9b7b1f8368 at srv/f218. Starting t218 (then t201h, then full regression). Gold no longer spills on KO; carry the defeated Jarl to the lair for the hoard; gold compounds across levels.
5:20 AM 218: t218 33/0 on candidate BUILD 1b5a2391f020 (grab/carry/lair payout, no spill on KO, fall back to Midgard, gold compounds across levels, save/load, 2P P2 grab+deliver+fall). q218 shots taken. Running t201h then full regression runcand218.
5:22 AM 218: t201h 36/0 on BUILD 1b5a2391f020 (spill assert updated: knockout leaves the hoard intact). Starting full regression runcand218 (vs c216).
6:01 AM 218: c218 done. All 31 tests 0 FAIL including t186 36/0, t218 33/0, t201h 36/0, t205 21/0, t190L 44/0, t162 48/0. cmp vs c216: candFAILs=0, CMP_NOT_OK is expected (new t218, t201h spill-assert renamed, r_factions FP noise). Candidate BUILD 1b5a2391f020. Preparing push.
6:01 AM 218: pushed 75c45bb to origin main, BUILD 1b5a2391f020. Waiting for GitHub Pages, then t186pickup first (PROF liveprof_post216, OLD=a063212995bb, NEWSYM=E218).
6:03 AM 218: GitHub Pages is live with BUILD 1b5a2391f020 (PAGES at 6:03 AM EST). t186pickup running first (PROF liveprof_post216, OLD=a063212995bb, NEWSYM=E218).
6:06 AM 218: t186pickup 4/0 first try (old a063212995bb -> 1b5a2391f020; title auto-reload, play already on the new build). t186live || t218 running.
6:09 AM 218: t186live 11/0, live t218 33/0. core live218r running.
6:24 AM 218: LIVE verified. Pages 6:03 AM EST, BUILD 1b5a2391f020, commit 75c45bb. t186pickup 4/0, t186live 11/0, live t218 33/0, core live218r all 0 FAIL (tlevel 56, r_save 14, r_factions 121, r_systems 25, t190L 44, t192 71, r_menus 36, r_pad 11, t201h 36, t204 27). Screenshots in pub/screenshots: q218_dizzy_{desktop,iphone}, q218_carry_{desktop,iphone}, q218_lair_{desktop,iphone}, q218_2p_desktop. QUEUE has new item 224 (flags should stay colorful — each trophy keeps its raider/prince colour and trim). Next: 211+223+224 (weasels; every predator hunts; colorful trophy flags), then done with the current queue.
8:39 AM 225: pushed f63b8d4 to origin main, BUILD 453a85d068c2. Waiting for GitHub Pages, then t186pickup first (PROF liveprof_post218, OLD=1b5a2391f020, NEWSYM=E225).
8:40 AM 225: GitHub Pages is live with BUILD 453a85d068c2 (PAGES at 8:40 AM EST). t186pickup running first (PROF liveprof_post218, OLD=1b5a2391f020, NEWSYM=E225).
8:43 AM 225: t186pickup 6/0 first try (old 1b5a2391f020 -> 453a85d068c2; title auto-reload, play update bar then Reload, one cache, no errors). t186live || t225 running.
8:47 AM 225: t186live 10/1 (known iPhone nav-timeout flake on the offline-cache check), live t225 13/0. core live225r running. Will lone-rerun t186live after core.
9:23 AM 225: LIVE verified. Pages 8:40 AM EST, BUILD 453a85d068c2, commit f63b8d4. t186pickup 6/0, t186live 11/0 (lone rerun after first-pass 10/1 iPhone nav-timeout flake), live t225 13/0, core live225r all 0 FAIL after the t201h lone rerun (tlevel 56, r_save 14, r_factions 121, r_systems 25, t190L 44, t192 71, r_menus 36, r_pad 11, t201h 36, t204 27). In-suite t201h desktop passed then iPhone open hit a Navigation timeout (exit 1); lone rerun 36/0. Screenshots in pub/screenshots: q225_ships_{desktop,iphone}, q225_ships_2p_desktop. Next: 224+226+227+228+230 (colorful flags, 40 lair then 3 per mountain peak/west/east FIFO, 2P per-pane map, princes every level from 26, named-knight/prince crossbows, Jarl James 30s grab / hold / ransom / green-snake flag / short Return to lair prompt), then 211+223+229.
10:16 AM 224+226+227+228+230: candidate BUILD 9e74e7916f7c at srv/f224, PREFIX_OK vs partNR_pre224.js (905542 -> 921871). Targeted tests green: t224 24/0 (color + 40 lair FIFO + 3 per mountain peak/west/east on-slope + Mountains of Death + cull/perf), t226 8/0 (1P map unchanged; 2P per-pane, no pause, independent), t227 12/0 (prince every level from 26, all difficulties, save/load, 2P, win rule kept), t228 14/0 (named knights single, princes double, KW triple, all difficulties, 2P aims at nearest dragon), t230 26/0 (longhouse burn/smash, 30s KO grab window, hold until lair or defeat, no retreat, ransom all Viking gold + green-snake-on-black flag only at lair, "Return to lair" prompt, 2P). runcand224 (pid 1519735, started 9:45 AM EST) is still running vs c225 — not restarting. In-suite so far the only fails are expected test-drift: t189 still asserted the old 24-sector Death model (tests already updated for 40-lair FIFO + every-mountain Death; will lone-rerun after c224), and t201h still asserted Jarl flees to heal (tests already updated for 230 never-retreats; will lone-rerun). origin/main is still f63b8d4 / 453a85d068c2 (225 live). QUEUE tail still ends at 230 update 12. After c224: cmp vs c225, lone-rerun flakes + the updated t189/t201h, then push, Pages, t186pickup first (PROF liveprof_post225, OLD=453a85d068c2, NEWSYM=E224). Next after live: 211+223+229.
10:46 AM 224+226+227+228+230: c224 finished (CAND224_DONE 10:29 AM EST). cmp vs c225: candFAILs=24, CMP_NOT_OK expected. The 24 were t186 iPhone nav-timeout flake (2), plus stale t189 (7) / t201h (2) / t216 (13) asserts still written for the old 24-sector Death model and Jarl fleeing to heal. Lone-reruns of the updated tests: t189 25/0, t201h 36/0, t216 33/0. t186 first lone 29/1 (iPhone Navigation timeout on the last B4 relaunch after all cache/offline/update checks passed), second lone 36/0. In-suite batch tests already green: t224 24/0, t226 8/0, t227 12/0, t228 14/0, t230 26/0, t225 13/0, t218 33/0. Candidate BUILD 9e74e7916f7c. Preparing push.
10:47 AM 224+226+227+228+230: pushed f5cf2d2 to origin main, BUILD 9e74e7916f7c. Waiting for GitHub Pages, then t186pickup first (PROF liveprof_post225, OLD=453a85d068c2, NEWSYM=E224).
10:48 AM 224+226+227+228+230: GitHub Pages is live with BUILD 9e74e7916f7c (PAGES at 10:48 AM EST). t186pickup running first (PROF liveprof_post225, OLD=453a85d068c2, NEWSYM=E224).
10:53 AM 224+226+227+228+230: t186pickup 5/0 first try (old 453a85d068c2 -> 9e74e7916f7c; title already auto-reloaded, play update bar then Reload, one cache, no errors). t186live || t224 running.
10:58 AM 224-batch live batch tests all green (t186live 11/0, t224 24/0, t226 8/0, t227 12/0, t228 14/0, t230 26/0, t225 13/0). Core live224r started (tlevel||r_save). liveprof_post224 written.
11:16 AM 224+226+227+228+230 LIVE verified. commit f5cf2d2, BUILD 9e74e7916f7c, Pages 10:48 AM EST. t186pickup 5/0 (10:52 AM EST; old 453a85d068c2 -> 9e74e7916f7c). t186live 11/0. Live batch: t224 24/0, t226 8/0, t227 12/0, t228 14/0, t230 26/0, t225 13/0. Core live224r all first-try green: tlevel 56/0, r_save 14/0, r_factions 121/0, r_systems 25/0, t190L 44/0, t192 71/0, r_menus 36/0, r_pad 11/0, t201h 36/0, t204 27/0. No flake reruns needed. liveprof_post224 written. Screenshots in pub/screenshots: q224_flags_{desktop,iphone}, q224_lair_{desktop,iphone}, q224_mountains_{desktop,iphone}, q226_map_{desktop,iphone}, q226_map_2p_desktop, q227_prince_{desktop,iphone}, q228_xbow_{desktop,iphone}, q228_xbow_2p_desktop, q230_hall_{desktop,iphone}, q230_carry_{desktop,iphone}, q230_flag_{desktop,iphone}, q230_2p_desktop. Next: 231 (carry subtitle, lair-flag placement, Death banner, xbow shots), then 211+223+229.
11:17 AM 224-batch LIVE verified (see 11:16 line). Starting 231 from QUEUE tail (carry subtitles, lair flags off the mound, short Death banner, clear xbow bolt shots). PREFIX partNR_pre231.js (921871, live 224 tree). Then 211+223+229.
11:35 AM 231 updates 1-2 (QUEUE tail): flags ON the lair mound are OK if they don't block the cave mouth, pit, or dragon rest spot — only move the blockers. Also enforce a minimum flag spacing so clusters don't glitch, check desktop+iPhone. Adjusting placement (carry/Death/xbow work stands). t189 lone-rerun of the previous f231 is still running — not restarting, will rebuild after it finishes.
11:40 AM 231 u1+u2: lair flags stay on the mound except those that blocked the cave mouth, pit/hoard, or dragon rest (those are pushed out). Min spacing 40px. t231 28/0, t224 24/0, t189 25/0 (gilded peaks restored after removing a parse-time m189Build). Candidate BUILD 83a05cd434fd. runcand231 started vs c224 — not restarting.
12:26 PM 231: c231 finished (CAND231_DONE 12:26 PM EST). cmp vs c224: candFAILs=1, CMP_NOT_OK expected (new t231 tests + FP timing). The 1 candFAIL is the known t186 iPhone Navigation timeout flake. Lone-rerunning t186. BUILD 83a05cd434fd.

12:37 PM 231: t186 lone-rerun 36/0 (known iPhone nav-timeout flake cleared). cmp candFAILs was only that flake. Candidate BUILD 83a05cd434fd. Preparing push.

12:38 PM 231: pushed 0fd4192 to origin main, BUILD 83a05cd434fd. Waiting for GitHub Pages, then t186pickup first (PROF liveprof_post224, OLD=9e74e7916f7c, NEWSYM=E231).

12:39 PM 231: GitHub Pages is live with BUILD 83a05cd434fd (PAGES at 12:39 PM EST). t186pickup running first (PROF liveprof_post224, OLD=9e74e7916f7c, NEWSYM=E231).

12:42 PM 231: t186pickup 4/0 first try (old 9e74e7916f7c -> 83a05cd434fd; title auto-reload, play already on the new build, one cache, no errors). t186live || t231 running.

12:46 PM 231: t186live 11/0, live t231 28/0. liveprof_post231 written. t224 || t228 running.

12:46 PM 231: live t224 24/0, t228 14/0. Core live231r started (tlevel||r_save first).

1:02 PM 231 LIVE verified. commit 0fd4192, BUILD 83a05cd434fd, Pages 12:39 PM EST. t186pickup 4/0 (12:42 PM EST; old 9e74e7916f7c -> 83a05cd434fd; title auto-reload, play already on the new build). t186live 11/0. Live batch: t231 28/0, t224 24/0, t228 14/0. Core live231r all first-try green: tlevel 56/0, r_save 14/0, r_factions 121/0, r_systems 25/0, t190L 44/0, t192 71/0, r_menus 36/0, r_pad 11/0, t201h 36/0, t204 27/0. No flake reruns needed. liveprof_post231 written. Screenshots in pub/screenshots: q231_carry_{desktop,iphone}, q231_flags_{desktop,iphone}, q231_lair_{desktop,iphone}, q231_death_{desktop,iphone}, q231_xbow_kw_{desktop,iphone}, q231_xbow_prince_{desktop,iphone}, q231_xbow_2p_desktop. Next: 211+223+229 (weasels; every predator hunts; megalodon mini boss in deep water).

1:03 PM 231 LIVE verified (see 1:02 PM line). QUEUE tail re-read: still ends at 231 update 2, nothing newer. Starting 211+223+229 (weasels; every predator hunts; megalodon deep-water mini boss). PREFIX partNR_pre229.js (926236, live 231 tree).

1:12 PM 211+223+229: appended to live-231 PREFIX (926236 -> 942758). Candidate staged at srv/f229 BUILD d01c50fbdbe0. QUEUE tail unchanged (still ends at 231 update 2). Starting targeted t211 || t229, then t223.

1:13 PM 211+223+229: targeted tests green on BUILD d01c50fbdbe0 — t211 16/0, t223 10/0 (32 predators all hunt, including weasel/vulture/megalodon), t229 24/0. Starting runcand229 vs c231.

1:16 PM 211+223+229: retaken shots (clear megalodon mid-burst beside the dragon, no leftover beaten toast; shallows-safe coast; weasel pack). Starting runcand229 vs c231, BUILD d01c50fbdbe0. Do not restart.

2:00 PM 211+223+229: c229 finished (CAND229_DONE 2:00 PM EST). cmp vs c231: candFAILs=0, CMP_NOT_OK expected (new t211/t223/t229 tests + FP timing). All 41 in-suite tests 0 FAIL, including t186 36/0, t211 16/0, t223 10/0, t229 24/0, t231 28/0, t189 25/0, t190L 44/0, t201h 36/0. No flake reruns needed. BUILD d01c50fbdbe0. QUEUE tail still ends at 231 update 2. Preparing push.

2:02 PM 211+223+229: pushed b1109bd to origin main, BUILD d01c50fbdbe0. Waiting for GitHub Pages, then t186pickup first (PROF liveprof_post231, OLD=83a05cd434fd, NEWSYM=E211).

2:04 PM 211+223+229: GitHub Pages is live with BUILD d01c50fbdbe0 (PAGES at 2:04 PM EST). t186pickup running first (PROF liveprof_post231, OLD=83a05cd434fd, NEWSYM=E211).

2:07 PM 211+223+229: t186pickup 4/0 first try (old 83a05cd434fd -> d01c50fbdbe0; title auto-reload, play already on the new build, one cache, no errors). t186live || t211 running.

2:10 PM 211+223+229: t186live 11/0, live t211 16/0. liveprof_post229 written. t223 || t229 running.

2:11 PM 211+223+229: live t223 10/0, t229 24/0. Core live229r started.

2:27 PM 211+223+229 LIVE verified. commit b1109bd, BUILD d01c50fbdbe0, Pages 2:04 PM EST. t186pickup 4/0 (2:07 PM EST; old 83a05cd434fd -> d01c50fbdbe0; title auto-reload, play already on the new build). t186live 11/0. Live batch: t211 16/0, t223 10/0, t229 24/0. Core live229r all first-try green: tlevel 56/0, r_save 14/0, r_factions 121/0, r_systems 25/0, t190L 44/0, t192 71/0, r_menus 36/0, r_pad 11/0, t201h 36/0, t204 27/0. No flake reruns needed. liveprof_post229 written. Screenshots in pub/screenshots: q211_weasels_{desktop,iphone}, q223_hunt_{desktop,iphone}, q229_mega_{desktop,iphone}, q229_shallow_{desktop,iphone}, q229_2p_desktop. QUEUE tail still ends at 231 update 2 (nothing newer).

3:57 PM 232: starting batch A (geography + wide sea crossing with background streaming, 3 curtain walls, scorpion towers, packed city + fortress + harbor). Teddy boss, 1,000,000 gold ransom, trade/prince origin, and carry-chase are batch B. PREFIX partNR_pre232.js (942758, live 211+223+229 tree). QUEUE re-read: through update 13 (3:56 PM EST). Will re-check the tail before build and before push.

4:08 PM 232A: targeted t232 28/0 desktop+iPhone. Candidate BUILD 2ce94db850dd at srv/f232. PREFIX_OK vs partNR_pre232.js. QUEUE through update 14 (L5 crossing lock). Starting full regression vs c229.

5:49 PM 232A LIVE verified. commit 49f8d98, BUILD 2ce94db850dd, Pages 5:21 PM EST. u14 (L5 crossing lock, gentle turn-back, 2P) is in this build (e232Open/e232LockX in index hash 2ce94db850dd). PREFIX_OK vs partNR_pre232.js.
Candidate t232 28/0. Full regression vs c229: in-suite nav-timeouts and t186 iphone / t229 iphone burst flakes; all lone-rerun green (t186 36/0, t229 24/0, t204 27/0, t204a 32/0 on second lone, t204c 24/0, t212 40/0, t224 24/0, t226 8/0, t211 16/0, t223 10/0). t232 28/0 in-suite.
t186pickup FIRST (PROF liveprof_post229, OLD=d01c50fbdbe0, NEWSYM=E232) 5/0 (title already updated, counted ok). t186live 11/0, PROFKEEP liveprof_post232a. Live t232 28/0. Core live232r all green (r_pad nav-timeout lone-rerun 11/0; others first-try including tlevel 56/0, t190L 44/0, t204 27/0).
Screenshots: /workspace/pub/screenshots/q232_cross_{desktop,iphone}, q232_city_{desktop,iphone}, q232_harbor_{desktop,iphone}, q232_lock_{desktop,iphone}, q232_2p_desktop.
QUEUE through update 14 (no newer tail). Updates 12-13 (soldier boat chase, princes from Empire) and Teddy boss / 1,000,000 ransom / trade origin are Batch B, not in this push.

5:50 PM 232B: starting on live 49f8d98 / 2ce94db850dd. PREFIX partNR_pre232b.js (961096). QUEUE through update 14. Teddy boss, 1e6 ransom, carry-chase boats, prince+trade origin from the Empire harbor.

## 232B candidate built 5:53 PM EST — BUILD ebd9262f8b32 at srv/f232b, PREFIX_OK vs partNR_pre232b.js (17107 bytes added). QUEUE still ends at u14. Starting targeted t232b.

## 232B targeted t232b 28/0 desktop+iPhone at 5:55 PM EST — BUILD 5a3478d56883, PREFIX_OK. Starting full regression vs c232 (runcand232b.sh). QUEUE still ends at u14.

## 232B u15-23 appended at 6:50 PM EST — BUILD 45a988262663, PREFIX_OK. QUEUE still ends at u23. Load OK. Running targeted t232b+t232 then t162/t215/t204.

## 232B pushed 7:01 PM EST — commit 9263b7a, BUILD 23cb0b35b848. Waiting for GitHub Pages, then t186pickup FIRST (PROF liveprof_post232a, OLD=2ce94db850dd, NEWSYM=e232Paved).

## 232B GitHub Pages live 7:02 PM EST with BUILD 23cb0b35b848. t186pickup running FIRST (PROF liveprof_post232a, OLD=2ce94db850dd, NEWSYM=e232Paved). t232b final 30/0.

## 232B t186pickup 3/0 at 7:05 PM EST (old 2ce94db850dd -> 23cb0b35b848; title and play already updated by the new worker). Starting t186live + live t232.

## 232B t186live 11/0, live t232 28/0 at 7:08 PM EST. Running live t232b then core live232br.

## 232B live t232b done; starting core live232br.

## 232B 7:28 PM EST: core live232br still running (t190L + t201h; r_pad 11/0 already). Do not restart. NOTE: the only full regression (runcand232b) was on pre-u15 BUILD 5a3478d56883. After u15-23 (final BUILD 23cb0b35b848) only targeted t232/t232b/t162/t215/t204 were run before push. After core finishes, run the FULL suite against the live URL.

## 232B core live232br finished 7:32 PM EST, all first-try green: tlevel 56/0, r_save 14/0, r_factions 121/0, r_systems 25/0, t190L 44/0, t192 71/0, r_menus 36/0, r_pad 11/0, t201h 36/0, t204 27/0. Starting FULL live regression of final BUILD 23cb0b35b848 against Pages (the pre-push full suite was only on pre-u15 5a3478d56883).

## 232B 8:19 PM EST: live232bfull STILL RUNNING (t162 + t186, started 7:33 PM EST). Do not restart. In-suite so far 23 green; known open() nav-timeout crashes to lone-rerun after: t204, t204a, t210, t212, t217. No assertion FAILs yet.

## 232B live232bfull finished 8:31 PM EST. 37/43 tests first-try green including t162 48/0, t186 36/0, t215 47/0, t232 28/0, t232b 30/0. 6 known open() nav-timeout crashes (no SUMMARY): t204, t204a, t210, t212, t217, t228. No assertion FAILs. Starting lone reruns.

## 232B LIVE verified 8:58 PM EST — commit 9263b7a, BUILD 23cb0b35b848, Pages 7:02 PM EST. No fix push (no real failures).
t186pickup 3/0 (7:05 PM EST; old 2ce94db850dd -> 23cb0b35b848). t186live 11/0. Live t232 28/0, live t232b 30/0.
Core live232br all first-try green 7:32 PM EST: tlevel 56/0, r_save 14/0, r_factions 121/0, r_systems 25/0, t190L 44/0, t192 71/0, r_menus 36/0, r_pad 11/0, t201h 36/0, t204 27/0.
Full live regression live232bfull vs Pages finished 8:31 PM EST (do not restart): 37/43 first-try green including t162 48/0, t186 36/0, t215 47/0, t232 28/0, t232b 30/0, t211 16/0, t223 10/0, t229 24/0, t227 12/0, t230 26/0, t231 28/0. cmp vs c232 candFAILs=0. 6 known open() nav-timeout crashes (no SUMMARY, no assertion FAILs): t204, t204a, t210, t212, t217, t228.
Lone reruns all first-try green against the live URL (8:36–8:44 PM EST): t204 27/0, t204a 32/0, t210 38/0, t212 40/0, t217 142/0, t228 14/0.
u15-23 visually confirmed in q232b_* desktop+iPhone (taken 8:50–8:56 PM EST against live Pages): true peninsula off the EAST edge with rounded west tip and harbor; nested sideways-U walls smaller inward; paved plazas, fountains, impressive walls and castle; Teddy in black armor with gold sword, shield, crown and crossbow, 5 bolts mid-flight; civilians bucket-running from fountains to burning buildings; carry (Teddy on the back); ransom actually paid (HUD 1m / 1000000 gold stashed, Teddy off the back, unharmed); Empire boat chase; 2P split-screen. Paths: /workspace/pub/screenshots/q232b_map_{desktop,iphone}, q232b_city_*, q232b_teddy_*, q232b_fire_*, q232b_carry_*, q232b_ransom_*, q232b_boats_*, q232b_2p_desktop. Did not overwrite 232A q232_2p / lock / cross / city / harbor.
QUEUE still ends at 232 update 23 (Zack 6:31 PM EST). No game-code change after 9263b7a.

## 233 starting 9:02 PM EST — FIX live 232B map: water strip east of the peninsula (screen x~1028 is WX1; zoomed-out camera sees past the world edge, which drawWorld fills as ocean). PREFIX partNR_pre233.js (997823, live 232B). Append-only. QUEUE ends at 233.

## 233 targeted t233 26/0 at 9:14 PM EST — BUILD 5ee28895b43c at srv/f233, PREFIX_OK. Land runs off the east edge (no water strip); U walls to WX1; paved city + gardens/markets/crowds; fade-off-edge haze. 234 is a new Viking-life item; will be the next batch after 233 (not folded into this push). Running t232+t232b, then FULL regression on this final build before push.


## 233 pre-push (09:21 PM EST)
- t233 26/0, t232 28/0, t232b 30/0 on f233 BUILD 5ee28895b43c (u1-u4 in; t232b nested now uses wr radii + armsToEdge).
- 234 deferred to next batch (not folded).
- FULL regression started on final BUILD 5ee28895b43c vs c232 (suite includes t233). No push until green.


## 233 full suite done (10:47 PM EST)
- c233full on BUILD 5ee28895b43c finished 10:37 PM EST. All SUMMARY files FAILS 0 (incl t233 26/0, t232 28/0, t232b 30/0, t186 36/0, t217 142/0). candFAILs=0.
- CMP_NOT_OK is not a regression: no S-line ok→FAIL; diffs are FP numeric noise, new t233/t232b lines, title-renames with matching new_ok, t229 FAIL→ok, t186 iPhone crash flake absent, and 3 known open() nav-timeouts (r_soak iPhone after green desktop tours; t201m and t211 at open).
- Lone reruns c233full_lone: t201m already 30/0. r_soak still running (desktop normal tour already green). t211 lone started after interrupt. No push until those are green.


## 233 pushing (10:59 PM EST)
- Lone reruns all green: r_soak 16/0, t201m 30/0, t211 16/0. Cmp has 0 S-line regressions; CMP_NOT_OK was new t233 lines, 232B title/harbor renames, FP noise, t229 FAIL→ok, and the three nav-timeouts now cleared on lone rerun.
- Pushing BUILD 5ee28895b43c to main with untracked q232_*, q232b_*, and q233_map before/after shots. Tracked 232A q232_2p/lock/cross/city/harbor left untouched.


## 233 pushed (11:00 PM EST)
- commit 1feb3bd, BUILD 5ee28895b43c, origin/main. Lone reruns green (r_soak 16/0, t201m 30/0, t211 16/0). Includes q232_*, q232b_*, q233_map before/after shots. 232A tracked shots untouched.
- Waiting for GitHub Pages, then t186pickup FIRST (PROF liveprof_post232b, OLD=23cb0b35b848, NEWSYM=E233).


## 233 Pages live (11:01 PM EST)
- GitHub Pages serving BUILD 5ee28895b43c (last-modified 11:01 PM EST). t186pickup running FIRST (PROF liveprof_post232b, OLD=23cb0b35b848, NEWSYM=E233).


## 233 t186pickup 4/0 (11:04 PM EST)
- t186pickup 4/0 first try (old 23cb0b35b848 -> 5ee28895b43c; title auto-reload, play already on the new build). Starting t186live + live t233 (then t232/t232b, then core live233r).


## 233 live targeted green (11:14 PM EST)
- t186pickup 4/0, t186live 11/0, live t233 26/0, live t232 28/0, live t232b 30/0, all first try. Taking q233_city_* from live Pages, then starting core live233r.


## 233 city shots + core started (11:16 PM EST)
- q233_city_{desktop,iphone} taken from live Pages and pushed in 6976827. Visually confirmed: paved plazas, fountains, markets/awnings, gardens, crowds, banners, walls and the imperial fortress; thin beach only at the waterline; no PAUSED overlay.
- core live233r running against Pages (tlevel, r_save, r_factions, r_systems, t190L, t192, r_menus, r_pad, t201h, t204). Will lone-rerun known flakes if needed, then report 233 LIVE and start 234.


## 233 core leftover (11:37 PM EST)
- 233 already reported to Zack (1feb3bd + 6976827, BUILD 5ee28895b43c). Not re-alerting.
- live233r runner was still active (not restarted): tlevel 56/0, r_save 14/0, r_factions 121/0, r_systems 25/0, t192 71/0, r_menus 36/0, r_pad 11/0. t190L and t201h were mid-run with no SUMMARY yet (desktop portions already green). t204 still queued. Letting them finish; will lone-rerun only if a real fail or nav-timeout remains. Then 234.


## 233 core complete / 234 start (11:46 PM EST)
- live233r finished 11:44 PM EST, all first-try green including the leftover tests: t190L 44/0, t201h 36/0, t204 27/0 (plus earlier tlevel 56/0, r_save 14/0, r_factions 121/0, r_systems 25/0, t192 71/0, r_menus 36/0, r_pad 11/0). No lone reruns needed. 233 already reported; not re-alerting.
- Starting 234 as its own batch: more life of every type in the Viking lands (Vikings, villagers, livestock, wildlife, birds, fish), append-only, iPhone caps, 2P, full regression, live verify (t186pickup FIRST, OLD=5ee28895b43c).


## 234 candidate (11:52 PM EST)
- BUILD 5354e03bd168 at srv/f234. PREFIX_OK vs partNR_pre234.js. t234 26/0 after two append-only fixes (livestock pens, no raptor birds, fish spawn from the Midgard shore, ZONES.midgard for prey).
- Running t201e/f/h (and t201m) next, then FULL regression on this final BUILD before push. 233 already reported; not re-alerting.


## 234 full suite start (12:10 AM EST)
- Final candidate BUILD 734e0d67e381 at srv/f234. PREFIX_OK. Targeted: t234 26/0, t201f 34/0, t201h 36/0, t201m 30/0. t201e 38/2 is the pre-existing stale Iceland-mouth assert (206 moved hires to Midgard harbor, mouth.x=0); not a 234 regression and t201e is not in the standard suite.
- Starting FULL regression c234full vs c233full (includes t234). No push until green. 233 already reported; not re-alerting.


## 234 suite still running (12:28 AM EST)
- runcand234 / c234full was still in flight after the 12:27 AM interrupt (not restarted). Early green: t189 25/0, t192 71/0, tlevel 56/0, r_menus 36/0, r_save 14/0. r_factions + r_systems mid-run. Final BUILD 734e0d67e381. 233 already reported; not re-alerting.


## 234 suite done (01:36 AM EST)
- c234full finished 1:31 AM EST on BUILD 734e0d67e381. All SUMMARY files FAILS 0 including t234 26/0, t233 26/0, t232 28/0, t232b 30/0, t186 36/0, t217 142/0. candFAILs=0.
- CMP_NOT_OK is not a regression: 0 S-line ok→FAIL; diffs are new t234 tests, FP noise, draw/MB title-renames, and 3 known open() nav-timeouts (t201m, t211, t223). Lone reruns started.


## 234 pushing (01:42 AM EST)
- Lone reruns green: t201m 30/0, t211 16/0, t223 10/0. Cmp has 0 S-line regressions. Pushing BUILD 734e0d67e381 to main. Live shots will be taken after Pages and committed separately.


## 234 pushed (01:43 AM EST)
- commit af61858, BUILD 734e0d67e381, origin/main. Waiting for GitHub Pages, then t186pickup FIRST (PROF liveprof_post233, OLD=5ee28895b43c, NEWSYM=E234).


## 234 Pages live (01:44 AM EST)
- GitHub Pages serving BUILD 734e0d67e381 (last-modified 1:44 AM EST). t186pickup running FIRST (PROF liveprof_post233, OLD=5ee28895b43c, NEWSYM=E234).


## 234 t186pickup 4/0 (01:47 AM EST)
- t186pickup 4/0 first try (old 5ee28895b43c -> 734e0d67e381; title auto-reload, play already on the new build). Starting t186live + live t234 (shots from Pages), then t233, then core live234r.


## 234 live t234 26/0, live t233 26/0 (02:06 AM EST)
- t186pickup 4/0 first try. live t234 26/0 and live t233 26/0 first try against Pages. Official q234_village_{desktop,iphone} and q234_fjord_{desktop,iphone} taken from live Pages (busy Midgardhjem with Vikings/villagers/livestock/wildlife/birds; fjord fish schools, turtles, gulls). t186live hit the known iPhone setViewport/nav-timeout flake on four passes (desktop always 6/0; last pass reached 10 oks then iPhone back-online launch timed out). Starting core live234r; will lone-rerun t186live after core.


## 234 live shots committed (02:08 AM EST)
- q234_village_{desktop,iphone} and q234_fjord_{desktop,iphone} committed and pushed: 9770563 (af61858..9770563). 234 already reported; not re-alerting. core live234r still running (started 2:06 AM EST); will not restart. t186live lone rerun after core.


## 234 core live234r complete (02:55 AM EST)
- core live234r finished 2:27 AM EST, not restarted. First-try green: tlevel 56/0, r_save 14/0, r_factions 121/0, r_systems 25/0, t192 71/0, r_menus 36/0, r_pad 11/0, t201h 36/0, t204 27/0. In-suite t190L had a no-SUMMARY open() Navigation timeout after 34 oks (iPhone hard open, known flake); lone rerun 44/0 at 2:48 AM EST.
- t186live 11/0 on a fresh-browser lone rerun after core (earlier passes hit the known iPhone setViewport/nav-timeout flake; desktop was 6/0 each time). PROFKEEP=/workspace/drwork/liveprof_post234.
- Live verify complete: t186pickup 4/0, t186live 11/0, live t234 26/0, live t233 26/0, core live234r all 0 FAIL after the t190L lone rerun.
- q234 shots already pushed: 9770563. Paths: /workspace/pub/screenshots/q234_village_{desktop,iphone}.png, q234_fjord_{desktop,iphone}.png. Game commit af61858, BUILD 734e0d67e381, Pages 1:44 AM EST. 234 already reported; not re-alerting.


## 235 started (07:13 AM EST)
- Live is af61858/9770563, BUILD 734e0d67e381. PREFIX snapshot /workspace/drwork/partNR_pre235.js (1025910, live 234 tree). pre234 left untouched. Taking q235_*_before shots from live Pages, then append-only 235 (castle east, no castle fountains, William-style keep, wider U districts).


## 235 folding 236–238 (07:28 AM EST)
- 235 targeted all green on BUILD 108b9fa1d847: t235 31/0, t232 28/0, t232b 30/0, t233 26/0. PREFIX_OK vs pre235. QUEUE now has 236 (Jarl James wooden castle, weaker and flammable), 237 (more life across ALL of Midgard, not just Midgardhjem), 238 (more giant moray eels). Folding them into this 235 batch (separate regions/systems, append-only). Taking before shots from live 234, then append 236–238, targeted tests, then one FULL regression on the final combined build before push.


## 235+236+237+238 candidate ready, full regression started (07:40 AM EST)
- Folded 236–238 into the 235 batch (append-only on PREFIX pre235 1025910; now 1055424, PREFIX_OK). Final combined BUILD 16d060afe432 at /workspace/drwork/srv/f235. No further code changes; not rebuilding while the suite runs.
- Targeted: t235 31/0, t232 28/0, t232b 30/0, t233 26/0, t236 12/0, t237 12/0 after e237Redistribute (vil at all five settlements), t238 8/0 after e238CullToCap (1P n=36 under 36; desktop 2P n=27 under 27). First t238 pass had failed desktop 2P (n=36 vs mx=27) before the cull wrap.
- Candidate shots visually confirmed: q235_map/castle/districts (castle east in innermost U, three distinct packed districts, William-style grey keep, no bailey fountains, arms to east edge with haze); q236_castle (wooden William-shaped keep, towers, battlements, south gate); q237_skogvik/ravnfjord (life at distant Midgard settlements); q238_moray (giant eels on reefs). Official live shots after push.
- Starting FULL regression runcand235.sh / c235full (c234full suite + t235 t236 t237 t238) vs c234full. Live still 234 (734e0d67e381). Will lone-rerun known flakes (open() nav timeout: t201m, t211, t223, historically t186 iPhone / t190L). Push only if green.


## 235 full regression c235full done; t230 ruin fix (08:33 AM EST)
- c235full finished 8:31 AM EST on BUILD 16d060afe432 (started 7:39, not restarted). Only failure: t230 20/6 desktop+iPhone — smash/burn brought the wooden castle to hp=0 but left state==='ok' (E230.ruined stayed 0). All other tests 0 FAIL, including t235 31/0, t236 12/0, t237 12/0, t238 8/0, t201h, t232/t232b/t233/t234, t186, t190L. Cmp CMP_NOT_OK solely from those t230 ok→FAIL lines (plus usual FP noise).
- Cause: the first E236 hurtStruct wrap applied wood HP damage and called onRuin, short-circuiting E230's ruin path that sets state='ruin'. Appended blk236_fix.js (E236.fix1) so hp<=0 finishes the ruin (state, fire, E230.ruined++, kick James out if he was inside). No second onRuin. PREFIX_OK vs pre235 (now 1056332). Rebuilt BUILD bf161b4a8267 to srv/f235 (f234 untouched). Rerunning t230 + t236 + t201h on the new build; will run a fresh FULL regression on this final BUILD before any push.


## 235+236+237+238 final full regression started (08:36 AM EST)
- After E236.fix1 (BUILD bf161b4a8267): t230 26/0 (smash+burn now state=ruin, ruined=1, James alive), t236 12/0, t201h 36/0. PREFIX_OK. No further code changes; not rebuilding while the suite runs.
- Starting FULL regression runcand235b.sh / c235fullb (same suite + t235–t238) vs c234full. Push only if green (lone-rerun known open() nav flakes if they appear).


## 235+236+237+238 final full regression green; pushing (09:27 AM EST)
- c235fullb finished 9:26 AM EST on final BUILD bf161b4a8267 (started 8:36, not restarted). Every SUMMARY 0 FAIL, including t230 26/0, t235 31/0, t236 12/0, t237 12/0, t238 8/0, t186 36/0, t190L 44/0, t201h 36/0, t201m 30/0, t211 16/0, t223 10/0, t232 28/0, t232b 30/0, t233 26/0, t234 26/0. No lone flake reruns needed (t201m/t211/t223 were exit 1 in c234full and green in this run).
- cmp vs c234full: candFAILs=0, 0 S-line ok→FAIL. CMP_NOT_OK is only new t235–t238 tests, FP noise, draw/MB title-renames, and the previously incomplete flake tests now present as oks. PREFIX_OK. QUEUE still ends at 238. Pushing to main.


## 235–238 pushed (09:28 AM EST)
- commit d898d65, BUILD bf161b4a8267, origin/main. Waiting for GitHub Pages, then t186pickup FIRST (PROF liveprof_post234, OLD=734e0d67e381, NEWSYM=E235).


## 235–238 Pages live (09:29 AM EST)
- GitHub Pages serving BUILD bf161b4a8267 (last-modified 9:28 AM EST). t186pickup running FIRST (PROF liveprof_post234, OLD=734e0d67e381, NEWSYM=E235).


## 235–238 t186pickup 5/0 (09:33 AM EST)
- t186pickup 5/0 first try (old 734e0d67e381 -> bf161b4a8267; title already updated by the new worker; play started on the old cache, update bar showed, Reload -> new build, one cache, E235 live). Starting t186live + live t235 (shots from Pages), then t230/t236–t238/t232/t232b/t233, then core live235r.


## 235–238 live tests green; official shots committed (09:43 AM EST)
- t186pickup 5/0, t186live 11/0 first try (PROFKEEP=/workspace/drwork/liveprof_post235). Live: t235 31/0, t236 12/0, t237 12/0, t238 8/0, t230 26/0, t232 28/0, t232b 30/0, t233 26/0, all first try against Pages.
- Official live shots visually confirmed and committed (did not overwrite 232A tracked files). Shot follow-up commit after d898d65. Paths: /workspace/pub/screenshots/q235_map_{desktop,iphone}.png, q235_castle_{desktop,iphone}.png, q235_districts_{desktop,iphone}.png, q236_castle_{desktop,iphone}.png, q236_castle_burning_{desktop,iphone}.png, q237_skogvik_{desktop,iphone}.png, q237_ravnfjord_{desktop,iphone}.png, q238_moray_{desktop,iphone}.png.
- core live235r started 9:43 AM EST (tlevel, r_save, r_factions, r_systems, t190L, t192, r_menus, r_pad, t201h, t204). Will lone-rerun known flakes if needed, then report final core results.


## 235–238 core live235r complete (10:01 AM EST)
- core live235r finished 10:00 AM EST, not restarted (started 9:43). All first-try green: tlevel 56/0, r_save 14/0, r_factions 121/0, r_systems 25/0, t190L 44/0, t192 71/0, r_menus 36/0, r_pad 11/0, t201h 36/0, t204 27/0. No no-SUMMARY flakes and no real failures; no lone reruns needed.
- Live verify complete: t186pickup 5/0, t186live 11/0, live t235 31/0, t236 12/0, t237 12/0, t238 8/0, t230 26/0, t232 28/0, t232b 30/0, t233 26/0, core live235r all 0 FAIL first try. PROFKEEP=/workspace/drwork/liveprof_post235.
- Game commit d898d65, shot follow-up 41079ab, BUILD bf161b4a8267, Pages 9:28 AM EST. Official shots already pushed. 235–238 already reported; not re-alerting.


## 239 started (10:46 AM EST)
- Live is d898d65/41079ab, BUILD bf161b4a8267. PREFIX /workspace/drwork/partNR_pre239.js (live 235–238 tree). Earlier PREFIX snapshots left untouched.
- 239: no on-screen words about districts or wards; the region is named just "Eastern Empire". Keep Emperor Teddy and his castle name. No gameplay changes. Official shots q239_empire_{desktop,iphone} with a plain "Eastern Empire" caption (no district/ward wording).
- QUEUE also has 240 (remove dotted paving-stone streets; innermost curtain wall hugs the castle; adjust the middle wall for even roomy gaps) with "fold into 239". Holding 240: 239 says don't change gameplay, and paving was explicitly on hold pending Zack — will not fold layout/paving into this naming batch.
- In-game "district/ward" strings are only in comments and test shot banners (the q235 "three imperial districts / wards" captions Zack saw). On-screen sub-area label found: "Imperial Harbor" (world nameplate + prince-fleet toast). Region name, big map, and entry banner already say "Eastern Empire". Taking before shots from live Pages, then append-only 239.


## 239 candidate ready, full regression started (10:50 AM EST)
- PREFIX_OK vs pre239 (now 1058052). BUILD 2ef3fc912329 at srv/f239 (f235 untouched). Targeted: t239 12/0 (region name Eastern Empire; Imperial Harbor nameplate hidden; prince-fleet toast says Eastern Empire; three U walls, east castle, Teddy unchanged), t235 31/0 with shot captions now "Eastern Empire" / no district or ward wording. Candidate q239_empire visually confirmed. Paving not touched. No further code changes.
- Starting FULL regression runcand239.sh / c239full (c235fullb suite + t239) vs c235fullb. Push only if green.

## 239+240 fold (11:00 AM EST Dec 1)
Stopped non-final c239full (~10:55 AM EST) so QUEUE 240 could land on the same batch. PREFIX pre239 intact. Appended E240 after E239. Candidate BUILD 720ee62e6a3e at srv/f239 (f235/f234 untouched). Inner curtain wall hugs the castle (center E235.cx, wr=[640,420,200], even 220px bands, arms to WX1). Dotted 16/48 paving-stone streets replaced with solid cobble (ground stays paved). In-game wording: curtain walls. Targeted tests starting; full regression will run on this BUILD only if targeted is green. Official hi-res shots after live Pages.

## 239+240 final candidate (11:09 AM EST Dec 1)
BUILD a09f2674a247 at srv/f239 (PREFIX_OK vs pre239; f235/f234 untouched). Targeted: t239 16/0, t235 31/0, t232 28/0 (after ready-when-capped fix), t232b 30/0, t233 26/0. Inner curtain wall hugs the castle (wr=[640,420,200], even 220px bands, arms to WX1). Dotted 16/48 paving-stone streets replaced with solid cobble; ground stays paved. Region text is Eastern Empire; walls called curtain walls. Candidate hi-res shots in /workspace/drwork/shots239b_cand (desktop dsf 2 = 2560x1600, iPhone dsf 3 = 1170x2532, wide map 3840x2160). Starting FULL regression runcand239b.sh / c239bfull vs c235fullb. No further game-code changes.

## 239+240 final candidate (11:56 AM EST Dec 1)
Stopped non-final c239bfull at 11:43 AM EST (had reached ~t212) after Zack's correction: REMOVE dotted streets, not cobble paths. The pale dotted paths were merlons/banners stamped on the OPEN east arc of each U. Fixed those onto the west curtain-wall arc; paved ground is now a plain field (no street/cobble-path overlay). Off-edge fill now continues walls, merlons and buildings into haze instead of a flat grey slab. BUILD 16296b44e957 at srv/f239 (PREFIX_OK vs pre239; f235/f234 untouched). Targeted: t239 18/0 (includes no-street-overlay assert), t235 31/0, t232 28/0, t232b 30/0, t233 26/0. Candidate hi-res shots in /workspace/drwork/shots239c_cand. Starting FULL regression runcand239c.sh / c239cfull vs c235fullb. No further game-code changes.

## 239+240 pushed and Pages live (12:50 PM EST Dec 1)

c239cfull finished 12:47:42 EST: all 50 SUMMARY lines FAILS 0, candFAILs=0, 0 ok→FAIL S-lines. cmp vs c235fullb: same=1867 allowed=0 noise=0 diff=120 CMP_NOT_OK — FP fingerprints (93), new t239 S-lines (19), and draw-ms title renames still ok (t189/t204/t209). No flake lone-reruns needed. Pushed BUILD 16296b44e957 as commit d51c155 (game + README). Pages served 16296b44e957 at 12:50:57 EST. Starting live verify: t186pickup FIRST (OLD=bf161b4a8267, PROF=liveprof_post235, NEWSYM=E239), then t186live + t239/t235/t232/t232b/t233, then core live239r. Official hi-res q239_* from live Pages after t239.

## 239+240 live shots committed (12:59 PM EST Dec 1)

Live Pages served BUILD 16296b44e957 at 12:50:57 EST. Game commit d51c155 (12:49:33 EST). Shot follow-up 4b5ae1a (12:59:33 EST).

Live verification (first try unless noted):
- t186pickup FIRST: 6/0 exit 0 (old bf161b4a8267 → new 16296b44e957; title auto-reload; play update bar then Reload).
- t239 live: 18/0.
- t235 live: 31/0; t232: 28/0; t232b: 30/0; t233: 26/0.
- t186live first try: all desktop ok, iphone open/online/offline/play ok, then known flake — TimeoutError at setViewport/navigation (30s) on iphone back-online. No SUMMARY (threw). PROFKEEP=/workspace/drwork/liveprof_post239 written from the desktop pass. Lone rerun is queued to start after LIVE239_DONE (runlive239_t186rerun.sh).
- Core live239r started 12:58:45 EST and is still running; do not restart it.

Official hi-res shots from live Pages (captions only “Eastern Empire”; visually confirmed: streets gone, inner curtain wall hugs the castle, even bands, walls/buildings fade into haze):
- /workspace/pub/screenshots/q239_empire_desktop.png (2560×1600, dsf 2)
- /workspace/pub/screenshots/q239_empire_iphone.png (1170×2532, dsf 3)
- /workspace/pub/screenshots/q239_empire_map_hi_desktop.png (3840×2160)
- /workspace/pub/screenshots/q239_empire_map_hi_iphone.png (1170×2532)

QUEUE 241 is next (Kingdom-vs-Empire detail); not started. Do not start 241 until this ship is reported.

## 239+240 live verification complete (1:20 PM EST Dec 1)

- Core live239r (started 12:58:45 EST, not restarted) finished 1:17:08 PM EST: all 10 first-try green — tlevel 121/0, r_save 36/0, r_factions 11/0, r_systems 14/0, t190L 25/0, t192 44/0, r_menus 71/0, r_pad 36/0, t201h 27/0, t204 56/0.
- t186live lone rerun (after core; known iPhone setViewport nav-timeout flake on the first try) 1:17:13–1:20:03 PM EST: 11/0 exit 0. PROFKEEP=/workspace/drwork/liveprof_post239.
- 239+240 is fully live-verified: commits d51c155 (game) + 4b5ae1a (shots), BUILD 16296b44e957.

## 241+242 started (1:05 PM EST Dec 1)

PREFIX snapshot /workspace/drwork/partNR_pre241.js (1077440 bytes = live 239+240 tree). blk241.js + blk241_fix1.js appended (PREFIX_OK). QUEUE gained a 242 entry (parent relay 1:00 PM: no pale veil over the water past the east edge).

## 243–247 folded into 241 (1:24 PM steer) — candidate built (2:03 PM EST Dec 1)

- blk243.js appended after blk241+fix1 (PREFIX_OK vs partNR_pre241.js). Minimal edits: partW.js (WX1 and inDeep become let), part6.js (terrain draw clamps to TERR width; map hooks mapEast/mapEastFog).
- 243: concentric walls wr [825,585,345], gaps 240/240, inner→castle 240 on W/N/S (e243Gaps even, spread 0); e240Hugs now false (intentional; t239/t241/t235 asserts updated).
- 244–247: Empire is a new area at C=24240, cy 3920 (rx 945, ry 880), WX1 12800→25540; ~14,650 units of open sea from the coast. TERR keeps 3775 px width; legacy builders/spawners wrapped to the old edge (E243.OLD). Empire ground lazily painted into its own 359×329 canvas (~140–180 ms, once, over open sea); city streams ~3,700 units before the tip. Band YA -2000..YB 6400 (north wind wall / Jormungandr), closed before L5 on every route, trade winds = no flight stamina drain on the crossing (~31 s at cruise). Map shows the new ocean + Empire with its own fog.
- Targeted green on candidate 6e0fb84a1ab1: t241 24/0, t243 22/0, t239 18/0, t235 31/0, t232 28/0, t232b 30/0, t233 26/0. Test-only updates: t233 iPhone cam uses E232.cx, t235 castle-at-centre, t239/t241 even-gaps.
- FULL regression c241full started 2:03:23 PM EST (runcand241.sh, now includes t243).

## 248 folded in (2:25 PM steer) — new candidate BUILD 82ded9b3cfc2 (2:50 PM EST Dec 1)

- c241full was stopped at 2:25 PM EST (candidate changed). blk243_fix1.js appended: tailwind removed (normal flight drain); dragons land in the sea and swim; crossing-zone hunger floor (4) so a long swim can't starve; no stuck cases (t243 desktop: 4 sea landings, 47 s, arrives alive; empty-stamina+empty-hunger dragon mid-ocean swims, regains stamina, takes off). Probe: the only deaths came from the Empire's archers at the west shore (expected combat), not the crossing.
- QUEUE 249+250 (ground/swim cruise sprint) noted for the NEXT batch; not in this candidate.

## Final candidate BUILD 6ab66b29f0a4 (3:53 PM EST Dec 1)

- First full run on 82ded9b3cfc2 (2:50–3:46 PM EST): only t162 (8 fails: ships' lanes ended at the old edge) and t201m (4 fails: asserts compared against the new WX1; Jormungandr correctly keeps the old edge). Everything else green; FP diffs same noise level as earlier batches (r_factions ~34).
- blk243_fix2.js: ships/princes/treasure ship keep their old lane timing via a sea gate at the old Imperial Harbor spot (E243.gate); the dragon's crossing is the only long trip. Tests updated: t162 side() uses the gate, t201m uses E243.OLD for the coil edge. t162 48/0, t201m 30/0.
- FULL regression c241full relaunched 3:53 PM EST on 6ab66b29f0a4.

## 241–248 pushed (5:07 PM EST Dec 1)

- Final full regression c241full on 6ab66b29f0a4 (3:53–5:06 PM EST): green except t232b (2, test-only: ships originate at the sea gate; lone rerun 30/0) and one iPhone draw-ms timing flake in t241 under 2-browser load (20 vs 9.9 ms; two lone reruns 13.8/9.4 and 14.6/10.1 ms green). FP diffs same noise as earlier batches.
- Game commit 4fe0cda pushed to main (author zbitt106-cfs). Pages served BUILD 6ab66b29f0a4 at 5:08:50 PM EST. runlive241.sh started (t186pickup first, OLD=16296b44e957).

## 241–248 live verification complete (6:06 PM EST Dec 1)

- Pages served BUILD 6ab66b29f0a4 at 5:08:50 PM EST. t186pickup (OLD=16296b44e957) 4/0 first. t241 24/0, t243 26/0, t239 18/0, t235 31/0, t232 28/0, t232b 30/0, t233 26/0, t162 48/0. Core live241r: tlevel 56/0, r_save 14/0, r_factions 121/0, r_systems 25/0, t190L 44/0, r_pad 11/0, t201h 36/0, t204 27/0.
- Known nav-timeout flakes (TimeoutError at setViewport/navigation, no SUMMARY) rerun: t186live 2nd lone rerun 11/0 (PROFKEEP=/workspace/drwork/liveprof_post241); t201m 30/0, r_menus 36/0, t192 71/0 (live241rr 6:02–6:05 PM EST).
- Shots commit 25626b0 (pushed 6:06 PM EST): /workspace/pub/screenshots/q241_empire_{desktop,iphone}, q241_empire_close_{desktop,iphone}, q241_empire_map_hi_{desktop,iphone}, q241_kingdom_close_{desktop,iphone}, q241_kingdom_vs_empire_desktop (5144×1720), q243_walls_{desktop,iphone}, q243_walls_close_{desktop,iphone}, q243_crossing_{desktop,iphone}, q243_map_{desktop,iphone}, q243_map_hi_desktop (3840×2160). q241_2p left out (it carries the "Emperor Teddy" banner).

## 241b started (6:06 PM EST): Empire as a big landmass; clean world map (parent 6:01 PM)
- 6:5x: landmass enlarged to ~104M (Kingdom named regions 58M; map Kingdom strip ~comparable), BUILD ce970fcc5fca; t241b 26/0; targeted green (t241,t239,t235,t233,t232,t232b,t243,t162,t201m,t205,t224,t204de); t163 fails identically on baseline 6ab66b29f0a4 (pre-existing, not in full suite); t181 test nPt/farPt now use E243.OLD. Full regression c241bfull launched  7:11 PM EST (runcand241b.sh).

- (8:20 PM EST) QUEUE 251-255 arrived (named Empire regions; Teddy knock-out/carry + 1M ransom; unlimited Empire rebuilds; existing trade stays, Empire never runs out). They are the NEXT batch after 241b ships, then 249+250. Not in the current candidate. Full regression c241bfull still running (started 7:11 PM EST).
- 9:26 PM EST: c241bfull (ce970fcc5fca) finished; t209/t210/t217/t162 reruns green; t229 24/0 and tlevel 56/0 lone reruns green (the earlier no-SUMMARY runs were navigation timeouts at the second browser open under load; t229 iPhone passes in 18 s on both baseline and candidate). Pushing.
