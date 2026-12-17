# 0.9 Character Identity — Revised implementation and acceptance plan

**Owner approved R11 and R12, 2026-12-17.** [Frozen design](CHARACTER_IDENTITY_DESIGN.md) supersedes original eight-calling plan. Six implementation tasks, three checkpoints and one final integrated technical gate. Separate owner authorization per task; no automatic queue or new agent infrastructure. No game code change implied by this document.

## Schedule

| Gate/task | Scope | Effort | Dependency |
|---|---|---|---|
| R12 | Design Freeze | documentation | Approved |
| G0 | CLOSED — recovery and pacing investigation; candidate rejected, residual risks accepted | High / diagnostic | Owner accepted 2026-12-18 |
| 0.9.4.1 | Character Framework Revised — ACCEPTED | High / C | Owner accepted 2026-12-18 |
| 0.9.4.2 | Wanderer, Gatekeeper & Poacher — ACCEPTED | High / C | Owner accepted 2026-12-18 |
| G1 | ACCEPTED — First Character Technical Check | focused / optional human | Owner accepted 2026-12-18 |
| 0.9.4.3 | Arcanist & Artificer — NEXT | High / C | G1 accepted |
| 0.9.4.4 | Blood Knight & Grave Robber | High / C | .3 accepted |
| 0.9.4.5 | Penitent & Revenant | High / C | .4 accepted |
| G2 | Windows Structural & Performance Gate | diagnostic/human | .5 accepted |
| 0.9.4.6 | Character UX & Roster Playtest | Medium / B | G2 decision |
| 0.9.5 | Final Regression & Technical Acceptance | High / C | .6 accepted |
| 0.10 | Global Balance & Extensive Gameplay Testing | separate | 0.9 accepted |

## G0 — Recovery & Combat Pacing / Spawn Diagnostics

A previously developed framework was recovered locally and a focused Unity smoke check passed (reported, not independently reviewed). The framework is not deployed or technically accepted. Remaining work includes nine-ID adaptation, save compatibility and platform persistence validation. Recovery does not accept .1.

**Owner-approved post-freeze amendment — Strategy B (2026-12-17).** Early technical correction of combat pacing before character implementation; substantial human playtesting moves to the functional nine-character alpha at 0.9.4.6. Prior owner observations and uneven historical density justify investigation without requiring three new owner runs. This supersedes the earlier G0 mandatory human baseline and G1 mandatory human session, not C01–C11, D01–D13, F01–F09 gameplay rules or approved tuning.

### G0.1 — Combat Pacing & Spawn Diagnostics (completed)

Owner-approved temporary Windows-only development policy (2026-12-17): build and execute only Windows x64 players until explicit owner reauthorization; no APK/Android or WebGL builds, device/browser execution, or platform switches for routine validation. Keep cross-platform source, existing settings, build tooling, platform-neutral EditMode/PlayMode tests, historical artifacts and Android-oriented design constraints intact. G2 retains Windows structural/performance and allocation-positive-control checks; Android physical/performance and WebGL persistence remain DEFERRED/NOT RUN, never inferred from Windows. 0.9.5 technical acceptance is Windows-scoped under this policy; cross-platform/release acceptance requires separate later validation. Prefer borderless fullscreen for owner-facing Windows players using supported launch/settings behavior, with a windowed option for diagnostics/AI capture; no mandatory new display subsystem. Verify isolated test saves before launching.
Use accepted 0.8.9.1 source and verified existing Windows build/evidence if available. Audit all 20 campaign waves, ten archetypes and representative Endless schedules; distinguish planned opportunities/units, attempted and admitted lives, failed admissions/placement/reservations, cap saturation, kill throughput/lifetime, exposure and combat downtime. Inspect accepted schedule and population contracts, formations, threat composition, wave duration, HP/speed, economy, progression and performance. Compare weak/typical/strong representative legal builds using existing controlled fixtures or automated input, matching seeds/settings/build state when possible; distinguish natural runs, staged data, static estimates and historical mixed-revision evidence. Prior wave5 mean .76 vs wave8 21.30 is not causal proof. Use the existing production Vigil diagnostics only where verified; historical Arena mode is not automatically equivalent. Reuse artifacts and bounded focused checks; no new telemetry service, simulator, permanent instrumentation or mandatory owner play. Missing metrics are NOT RUN/BLOCKED, not estimates presented as observations. Preserve real saves and delivered builds. Deliver a cause/evidence matrix, prioritized candidate fixes, proposed acceptance measures and tradeoffs, including resource and load consequences. No gameplay or configuration changes during G0.1.

### G0.2 — Bounded correction (completed; candidate rejected)
If evidence supports a foundational defect, propose a small reversible correction to existing scheduling/spawn/admission parameters or a directly implicated defect; do not silently alter difficulty, progression, catalog, character mechanics, population caps or economy. Preserve wave identity, intentional quiet windows, elite/boss peaks and strong-build advantage; no automatic DPS-compensating spawn scaling. Compare baseline and candidate under matched scenarios, inspect resource flow and workload, and verify existing safety/settlement invariants. Agree numerical criteria and implementation scope with owner before changes; use a separate issue/branch and independent review if production code/configuration changes. Do not equate constant enemy count with good pacing or assume every low-density wave is broken. If evidence does not justify a correction, record the reason.

### G0.3 — Owner gate (closed)

G0 closed by Project Owner on 2026-12-18: recovery PASS, G0.1 audit accepted with limitations, G0.2 investigation completed / candidate rejected / original gameplay retained, G0.3 residual risks explicitly accepted. W5 +3 s reduced longest gaps 40.9%/43.5% but worsened target access and pickup windows, exceeded income tolerance in matched completions (replay variance prevents full causal attribution), and failed two of 13 Focused cases. Restored baseline Core reported 570/570 (255 EditMode, 315 PlayMode). Long-run strict replay repeatability unconfirmed; comparable rendered Windows Player p99 NOT RUN. W4/W6 sparse pacing, W7 pressure, W8 cap monitoring and longer replay variance remain open for subsequent validation/0.10. No claim pacing fixed or human fun accepted. Isolated standard Windows profile and borderless menu launch verified; windowed visual test NOT RUN. Windows-only policy remains. Framework accepted; no new hero abilities in .1.
Owner accepted the diagnostic evidence and residual risks before framework launch. No mandatory fresh human playtest at G0. Human fun remains NOT RUN for the new baseline until actually tested. Global balance remains 0.10. Preserve recovery work; if an approved G0 correction lands before .1, incorporate the new accepted base without rewriting recovered commits and update the issue pin before launch.

## 0.9.4.1 — Framework revised

Reuse recovered framework, verify compatibility against approved design and preserve earlier work. Adapt stable IDs 0–8, Arcanist legacy ID2, no-op/absent innate source valid incl empty inventory. Preserve legacy gameplay until each complete identity lands; ID8 architecture support only, playable D09 Wanderer in .2. No concrete abilities/gifts/unlock/capacity rebalance here. Trace SC01 actual-heal seam read-only.

Save V2: verify recognized incompatible 88401 vs recovered 90401 payload, select explicit discriminator only if actual layout requires it. Preserve A/B publication/predecessor/terminal/uncertain reset safety and exact current-compatible pending rewards/market/RNG/retry. Verified meta/settings and prior unlocks retained; investigate legacy Arcanist/Artificer migration distinction, report missing reliable evidence. No fake meta, no destructive or ambiguous overwrite. Update SAVE_FORMAT only to actual delivered format. Targeted stable IDs/legacy adapter/no innate/lifecycle tests, old/new mixed A/B and terminal/corrupt/unknown/interrupted cases, Windows PlayerPrefs isolation; browser persistent recovery deferred until platform reauthorization. Focused/Core and risk-based targeted builds; no routine Full, 914 baseline historical. Report tested SHA, counts, exact head, source findings and limitations; independent review and owner acceptance.

## 0.9.4.2 — Wanderer, Gatekeeper & Poacher

0.9.4.1 accepted by Project Owner on 2026-12-18 after independent review. Stable IDs 0–8 and optional innate source delivered; legacy gameplay unchanged, Wanderer reserved until .2. Reported Focused 52/52, Core 590/590 (570 prior cases retained), Windows x64 persistence 3/3; no independent test execution. Next .2 implements complete Wanderer/Gatekeeper/Poacher profiles. Preserve legacy decoding and verified previous unlocks; distinguish pre-D09 journals from newly written profiles and resolve ambiguous zero-best/no-verified-journal cases without inventing history. Full/G2/human and Android/WebGL remain deferred.

Implement complete D01/D02/D09 profiles and Wanderer ID8; initial/default selection and new-profile unlock progression without relocking confirmed old access; remaining legacy identities stay functional pending their complete replacements. Minimal cards and feedback now, not final UX. SC02/03/06: Dodge/shield/shared immunity/actual-loss events, recharge bounds, K02 and R08/R13; mark acquire/retain/reacquire/life reuse, boss/elite, D/S/P and K12 composition, no targeting changes. Three starter options each, check initial profile and opening.

## G1 — First Character Technical Check (accepted)

G1 technical PASS accepted by Project Owner on 2026-12-18 with residual risks. All 12 matched starts reached market three, 36/36 waves, 5 natural shield absorptions, 0 natural refills, Poacher mark uptime 62.1%, minimum exit 7 HP. Controlled recharge and mark delivery reported PASS; clean Focused PlayMode 3/3. Fixed-step matrix combines completed observations before NUnit timeout and continuation from a verified checkpoint; not one uninterrupted green run. Runtime unchanged; no independent Unity execution. No natural recharge or Poacher S/P observation; controlled tests supplement. Carry natural recharge opportunity, low-HP Poacher case and human fun/feedback in motion to .6. G0 pacing and replay variance remain open; G2, Full, Android/WebGL deferred. No balance change. Next .3 Arcanist & Artificer.

0.9.4.2 accepted by Project Owner on 2026-12-18 after independent review. Wanderer, Gatekeeper and Poacher complete within approved scope; remaining six retain legacy gameplay. Reported Focused 277/277, Core 602/602, nine starter openings to first market at one controlled seed, Windows x64 persistence/mark smoke 5/5. No independent Unity execution or human acceptance. Save V2 90402 preserves verified pre-D09 access; owner chose D09 without verified legacy evidence (returning zero-best players without journal may lose immediate ID2/3 access). Later catalog changes must preserve historical decoding and verified access. G1 is the next required technical gate; human play optional, no automatic .3 launch. Full, G2, Android and WebGL remain deferred. Global balance 0.10.

Retain the gate after .2: use existing automated/controlled scenarios to compare first three identities at matching seeds/common weapons where feasible (Falchion Wanderer/Gatekeeper; Revolver Wanderer/Poacher). Record actual movement, mark access/uptime, shield recharge, effect visibility and opening/market viability where observable. Short owner playtest is optional, not a blocking prerequisite; if skipped mark subjective experience NOT RUN and explicitly carry risk to .6. Review technical evidence and major blockers before .3; no automatic redesign.

## 0.9.4.3 — Arcanist & Artificer

Implement D03/D04/D11 + D09. Test single-weapon D/S/P admission, Hex intrinsic S/Slime P, ordinary relic-first status ordering, expiry TR01, stronger/weaker refresh, global and per-life ICD, lethal/stale rejection, one non-consuming reaction, no recursion/double scaling. Network threshold/capsule, creation overlap, swept entry, no synthetic replacement/warp crossings, mark retention, K12, no device events, bounded performance. Minimal feedback; prioritize actual Mines/Mortar and Frost Lantern starts here. R25–R28/status and device conflicts.

## 0.9.4.4 — Blood Knight & Grave Robber

Implement D05/D06/D13 + D09. Actual HP observation, Leech budget/fractions, full HP, R12/K09/K11/B01/B02/I33/R05, expiry and snapshot, no diversion. Cache reachable deterministic placement/contact/early completion, one successful reward only, no physical procs; exact free Reroll entitlement through reward/market restore, locks, sold gaps, disabled refresh, first successful count advance, RNG/transaction failure/retry, Finish/Continue. Version actual incompatible payload changes, preserve .1 reset policy. Minimal feedback and opening checks.

## 0.9.4.5 — Penitent & Revenant

Implement D07/D08/D12 + D09. Shared applicable intrinsic strength, five archetypes and all 25 definitions audited, Hex base/cap/storage distinctions, no double scaling, fixed clocks/common budgets, K04/K05/K06/K08 and Silent Forge. Atomic per-copy IV rank/Gold/Discount/restore, safe representable bounds, no smelt or point residue, no paid-basis rank increase, free dual copies merge/sale. Stable legal capacity and full eight-slot UI usability. Test both low-tier starts and representative Endless, no global balance. Version incompatible payload changes. Minimal readable rank/slot feedback.

## G2 — Windows structural & performance

Under the Windows-only policy, compare six-slot Wanderer control with Revenant eight rapid fire, devices, statuses, proc workloads, Hungry Crowd, Silent Forge, high density and sustained Endless on Windows. Reuse staged checkpoints for controlled load; sustained real runs for memory/thermal evidence where available. Record hardware, build, FPS cap, p50/p95/p99 frame times, CPU/GPU, active counts, GC, memory and UI. Revalidate the allocation instrument with a positive control (old 4096-byte control returned zero); no allocation-free claim from GC. Optimize measured hotspots; no hidden gameplay changes by FPS or unapproved caps. Android device checks and WebGL runtime checks are deferred, not passed; Windows measurements are not mobile evidence.

## 0.9.4.6 — UX and roster playtest

Nine cards, correct D09 unlocks/gifts/slots, clear 2–3 lines, readable mobile passive indicators, rank UI and eight slots. No production art. Structural checks all 27 selections at final revision, one human first-wave/first-market screen each; eight high-risk selections get two additional seeds through waves1–3 (Gatekeeper Maul; Arcanist Frost Lantern; Artificer Mines/Mortar; Blood Knight Orbit Blades; Penitent Sniper Rifle; Revenant Chain Lightning/Sticky Slime). 27+16=43 initial human screening runs remain the approved target; consolidate at .6 (functional nine-character alpha), earlier human runs optional and reusable only if still applicable. Operator allocation can be agreed later; not a requirement for the owner personally to perform all 43. Automated structural checks do not substitute for human evidence. Address further risk incl Penitent Maul/Grave Robber Boomerang as needed. Record seed, SHA, kills, resources, HP, realization of ability, readability, input/feel, failures. Surviving by only running is not enough; viable opening and economy without mandatory rare drop. No heavy 27-opening balance simulator. Human experience vs automatic contract evidence separate. Candidate replacements require owner approval; no silent swap. Check campaign, boss and representative late/Endless.

## 0.9.5 — Final technical acceptance

One integrated Full on final tested revision; retain 914 historical baseline case identities except explicitly documented intentional legacy replacements with equivalent invariant coverage. Reconcile names not just counts, test SC01–SC06 and targeted catalog conflicts, five archetypes, 27 profiles, deterministic persistence. Windows x64 build and isolated process restart, viewport/UX checks on Windows, G2 Windows performance/allocations. Android ARM64 and WebGL builds and device/browser checks deferred until owner reauthorization; not passed by Windows. Any remaining allocation blocker requires explicit disposition. No gameplay-critical unresolved defects; owner gameplay screening separate, global balance and release acceptance remain open. No routine repeated Full; earlier Full only when justified by risk and separately authorized.

## Workflow and evidence

Each implementation task needs separate owner authorization, independent review and acceptance. Report exact tested revision, actual checks and limitations; historical baseline is not a new pass. No code change or implementation launch is authorized by this public document.
