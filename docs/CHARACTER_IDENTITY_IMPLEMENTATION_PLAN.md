# 0.9 Character Identity — Revised implementation and acceptance plan

**Owner approved R11 and R12, 2026-12-17.** [Frozen design](CHARACTER_IDENTITY_DESIGN.md) supersedes original eight-calling plan. Six implementation tasks, three checkpoints and one final integrated technical gate. Separate owner authorization per task; no automatic queue or new agent infrastructure. No game code change implied by this document.

## Schedule

| Gate/task | Scope | Effort | Dependency |
|---|---|---|---|
| R12 | Design Freeze | documentation | Approved |
| G0 | Recovery & Density/Gameplay Baseline | diagnostic | R12 |
| 0.9.4.1 | Character Framework Revised | High / C | G0 decision |
| 0.9.4.2 | Wanderer, Gatekeeper & Poacher | High / C | .1 accepted |
| G1 | First Character Playtest | human | .2 accepted |
| 0.9.4.3 | Arcanist & Artificer | High / C | G1 decision |
| 0.9.4.4 | Blood Knight & Grave Robber | High / C | .3 accepted |
| 0.9.4.5 | Penitent & Revenant | High / C | .4 accepted |
| G2 | Android & Structural Gate | diagnostic/human | .5 accepted |
| 0.9.4.6 | Character UX & Roster Playtest | Medium / B | G2 decision |
| 0.9.5 | Final Regression & Technical Acceptance | High / C | .6 accepted |
| 0.10 | Global Balance & Extensive Gameplay Testing | separate | 0.9 accepted |

## G0 — Recovery and density baseline

A previously developed framework was recovered locally and a focused Unity smoke check passed (reported, not independently reviewed). The framework is not deployed or technically accepted. Remaining work includes nine-ID adaptation, save compatibility and platform persistence validation. Recovery does not accept .1.

Remaining G0: use verified accepted 0.8.9.1 Windows build where available; three human attempts (Falchion, Automatic Rifle, Laser; valid legacy starter/calling), waves 1–8, extend one successful run toward campaign clear. Record seed/build, movement/pressure/feel and per-wave spawn opportunities/admissions/failure reasons, live mean/median/peak, time without enemies/available targets, paid kills/lifetime, actual XP/coins/missed resources. Reuse existing ArenaCombatEvidence/diagnostics; no telemetry service or simulation engine. Historical wave5 mean .76 vs wave8 21.30 is one automated-input run, not causal proof. Separate kill throughput from spawn/admission constraints. If poor tempo confirmed, propose bounded reversible experiment on existing wave parameters alone, matched seeds/builds and income/difficulty/load checks, separate owner authorization for code/config changes; no global balance. G0 owner decision before specialized implementation, not a requirement to prove final fun.

## 0.9.4.1 — Framework revised

Reuse recovered framework, verify compatibility against approved design and preserve earlier work. Adapt stable IDs 0–8, Arcanist legacy ID2, no-op/absent innate source valid incl empty inventory. Preserve legacy gameplay until each complete identity lands; ID8 architecture support only, playable D09 Wanderer in .2. No concrete abilities/gifts/unlock/capacity rebalance here. Trace SC01 actual-heal seam read-only.

Save V2: verify recognized incompatible 88401 vs recovered 90401 payload, select explicit discriminator only if actual layout requires it. Preserve A/B publication/predecessor/terminal/uncertain reset safety and exact current-compatible pending rewards/market/RNG/retry. Verified meta/settings and prior unlocks retained; investigate legacy Arcanist/Artificer migration distinction, report missing reliable evidence. No fake meta, no destructive or ambiguous overwrite. Update SAVE_FORMAT only to actual delivered format. Targeted stable IDs/legacy adapter/no innate/lifecycle tests, old/new mixed A/B and terminal/corrupt/unknown/interrupted cases, PlayerPrefs isolation and actual browser persistent recovery if affected. Focused/Core and risk-based targeted builds; no routine Full, 914 baseline historical. Report tested SHA, counts, exact head, source findings and limitations; independent review and owner acceptance.

## 0.9.4.2 — Wanderer, Gatekeeper & Poacher

Implement complete D01/D02/D09 profiles and Wanderer ID8; initial/default selection and new-profile unlock progression without relocking confirmed old access; remaining legacy identities stay functional pending their complete replacements. Minimal cards and feedback now, not final UX. SC02/03/06: Dodge/shield/shared immunity/actual-loss events, recharge bounds, K02 and R08/R13; mark acquire/retain/reacquire/life reuse, boss/elite, D/S/P and K12 composition, no targeting changes. Three starter options each, check initial profile and opening.

## G1 — First Character Playtest

Human compare first three identities at same seeds and common weapon where possible (Falchion Wanderer/Gatekeeper; Revolver Wanderer/Poacher). Record actual movement, mark access/uptime, shield recharge and effect visibility, decisions and first-market viability. Owner evaluates whether rules feel distinct; surface major blockers before .3, no automatic redesign.

## 0.9.4.3 — Arcanist & Artificer

Implement D03/D04/D11 + D09. Test single-weapon D/S/P admission, Hex intrinsic S/Slime P, ordinary relic-first status ordering, expiry TR01, stronger/weaker refresh, global and per-life ICD, lethal/stale rejection, one non-consuming reaction, no recursion/double scaling. Network threshold/capsule, creation overlap, swept entry, no synthetic replacement/warp crossings, mark retention, K12, no device events, bounded performance. Minimal feedback; prioritize actual Mines/Mortar and Frost Lantern starts here. R25–R28/status and device conflicts.

## 0.9.4.4 — Blood Knight & Grave Robber

Implement D05/D06/D13 + D09. Actual HP observation, Leech budget/fractions, full HP, R12/K09/K11/B01/B02/I33/R05, expiry and snapshot, no diversion. Cache reachable deterministic placement/contact/early completion, one successful reward only, no physical procs; exact free Reroll entitlement through reward/market restore, locks, sold gaps, disabled refresh, first successful count advance, RNG/transaction failure/retry, Finish/Continue. Version actual incompatible payload changes, preserve .1 reset policy. Minimal feedback and opening checks.

## 0.9.4.5 — Penitent & Revenant

Implement D07/D08/D12 + D09. Shared applicable intrinsic strength, five archetypes and all 25 definitions audited, Hex base/cap/storage distinctions, no double scaling, fixed clocks/common budgets, K04/K05/K06/K08 and Silent Forge. Atomic per-copy IV rank/Gold/Discount/restore, safe representable bounds, no smelt or point residue, no paid-basis rank increase, free dual copies merge/sale. Stable legal capacity and full eight-slot UI usability. Test both low-tier starts and representative Endless, no global balance. Version incompatible payload changes. Minimal readable rank/slot feedback.

## G2 — Android & structural

Physical Android attempt moved forward from 0.10, optional baseline installation at G0 if available. Identify actual device/OS/build and compare six-slot Wanderer control with Revenant eight rapid fire, devices, statuses, K08/other proc workloads, Hungry Crowd, Silent Forge, high density and sustained Endless. Existing staged checkpoints for controlled load; real sustained 15–30 min for thermals/memory. Record p50/p95/p99 frame times, CPU/GPU, active counts, GC, memory, thermals, UI/touch/save durability. 30 FPS minimum and 60 preferred are provisional targets, not certified device requirements. Revalidate allocation instrument with positive control (old 4096-byte control returned zero); no claim allocation-free from GC. If blocked mark BLOCKED/NOT RUN and seek explicit owner deferral, never fake PASS. Optimize measured hotspots; no hidden gameplay changes by FPS or unapproved caps.

## 0.9.4.6 — UX and roster playtest

Nine cards, correct D09 unlocks/gifts/slots, clear 2–3 lines, readable mobile passive indicators, rank UI and eight slots. No production art. Structural checks all 27 selections at final revision, one human first-wave/first-market screen each; eight high-risk selections get two additional seeds through waves1–3 (Gatekeeper Maul; Arcanist Frost Lantern; Artificer Mines/Mortar; Blood Knight Orbit Blades; Penitent Sniper Rifle; Revenant Chain Lightning/Sticky Slime). 27+16=43 initial short runs, staged across implementation; reuse only still-applicable evidence. Address further risk incl Penitent Maul/Grave Robber Boomerang as needed. Record seed, SHA, kills, resources, HP, realization of ability, readability, input/feel, failures. Surviving by only running is not enough; viable opening and economy without mandatory rare drop. No heavy 27-opening balance simulator. Human experience vs automatic contract evidence separate. Candidate replacements require owner approval; no silent swap. Check campaign, boss and representative late/Endless.

## 0.9.5 — Final technical acceptance

One integrated Full on final tested revision; retain 914 historical baseline case identities except explicitly documented intentional legacy replacements with equivalent invariant coverage. Reconcile names not just counts, test SC01–SC06 and targeted catalog conflicts, five archetypes, 27 profiles, deterministic persistence. Windows x64, Android ARM64, WebGL builds; Windows process restart, isolated real Chrome persistent restoration, mobile viewport, final Android regression as available. Physical Android and allocations not passed by build alone; G2 blocker deferral only explicit owner decision. No gameplay-critical unresolved defects; owner gameplay screening separate, global balance and release acceptance remain open. No routine repeated Full; earlier Full only when justified by risk and separately authorized.

## Workflow and evidence

Each implementation task needs separate owner authorization, independent review and acceptance. Report exact tested revision, actual checks and limitations; historical baseline is not a new pass. No code change or implementation launch is authorized by this public document.
