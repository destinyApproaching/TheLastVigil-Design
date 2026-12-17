# Approved decisions — Character Identity Revision R01–R12

Project Owner approved the complete Design Freeze including F01–F09 on 2026-12-17 and authorized documentation synchronization only. [Design](docs/CHARACTER_IDENTITY_DESIGN.md) and [plan](docs/CHARACTER_IDENTITY_IMPLEMENTATION_PLAN.md) are normative; historical consultation and audit are rationale, not execution instructions.

| Stage | Approved decision |
|---|---|
| R01 | C04 conditional trade-offs, C08 persistent identity, C10 controlled complexity. |
| R02 | Pure Bastion: fixed 5s recharge near 3m, one shield, .75s shared immunity, no damage penalty. |
| R03 | Marked Prey: 8/10m hysteresis, +35% target vulnerability, no hunt reward/penalty. |
| R04 | Pure Resonance: .8s alternate Burn/Poison, innate-only reaction, 2s target ICD, radius2m, no consumption; D11 simple formula. |
| R05 | Pure Network: 5m displacement, two nodes, 1m full width, +20% for3s, creation/entry, no outside penalty. |
| R06 | Blood Recovery: actual heal 1:1, cost6/cap12, +30% for4s, no diversion. |
| R07 | Treasure Hunter: one cache at30%, radius1.4m, cumulative .8s, next market free Reroll, ordinary stipend. |
| R08 | Pure Ascension: two slots, tier multipliers, direct Gold IV+N, unlimited design rank, D12. |
| R09 | Pure Divided Soul: eight slots, two free starters, ×.78 damage, ordinary frequency, Silent Forge legal. |
| R09.1 | Add Wanderer ID8, no innate or penalty, update C01/C03/C04/C10. |
| R10 | Wanderer +8 Vitality/+10 Power, retain other gifts; Artificer Turret/Mines/Mortar; Penitent Maul/Sniper Rifle/Laser; Revenant Automatic Rifle/Chain Lightning/Sticky Slime; unlocks 0/0/0/1/2/3/6/10/15 in display order. |
| R11 | Incremental validation, G0/G1/G2, recover framework, 27+16 human runs, early physical Android, single agent, Focused/Core and final Full. |
| R12 | Consolidated design and F01–F09 approved; documentation only, no runtime changes authorized. |
| Post-R12 / Strategy B | Owner approved early technical combat pacing/spawn diagnostics and separately authorized bounded foundational correction if warranted; remove mandatory G0 human runs, retain G1 technical gate with optional human session, consolidate principal 27+16 human screening at .6. No character mechanic or global balance change. |

F01 defense order/common immunity; F02 independent multiplicative vulnerabilities; F03 status/refresh/reaction ordering; F04 Network geometry and discontinuities; F05 actual-heal observation; F06 free Reroll atomicity; F07 Gold tempering/Discount/Hex scaling; F08 stable identity/save migration; F09 documentation refresh. Exact contracts in frozen design. Initial tuning not final balance. Implementation and playtests remain pending.

**Post-R12 / Windows-only amendment (2026-12-17):** Owner-approved temporary Windows-only development policy (2026-12-17): build and execute only Windows x64 players until explicit owner reauthorization; no APK/Android or WebGL builds, device/browser execution, or platform switches for routine validation. Keep cross-platform source, existing settings, build tooling, platform-neutral EditMode/PlayMode tests, historical artifacts and Android-oriented design constraints intact. G2 retains Windows structural/performance and allocation-positive-control checks; Android physical/performance and WebGL persistence remain DEFERRED/NOT RUN, never inferred from Windows. 0.9.5 technical acceptance is Windows-scoped under this policy; cross-platform/release acceptance requires separate later validation. Prefer borderless fullscreen for owner-facing Windows players using supported launch/settings behavior, with a windowed option for diagnostics/AI capture; no mandatory new display subsystem. Verify isolated test saves before launching.

**G0.3 owner decision (2026-12-18).** G0 closed by Project Owner on 2026-12-18: recovery PASS, G0.1 audit accepted with limitations, G0.2 investigation completed / candidate rejected / original gameplay retained, G0.3 residual risks explicitly accepted. W5 +3 s reduced longest gaps 40.9%/43.5% but worsened target access and pickup windows, exceeded income tolerance in matched completions (replay variance prevents full causal attribution), and failed two of 13 Focused cases. Restored baseline Core reported 570/570 (255 EditMode, 315 PlayMode). Long-run strict replay repeatability unconfirmed; comparable rendered Windows Player p99 NOT RUN. W4/W6 sparse pacing, W7 pressure, W8 cap monitoring and longer replay variance remain open for subsequent validation/0.10. No claim pacing fixed or human fun accepted. Isolated standard Windows profile and borderless menu launch verified; windowed visual test NOT RUN. Windows-only policy remains. Next 0.9.4.1 framework adaptation; preserve recovered work. No new hero abilities in .1.

**0.9.4.1 technical acceptance (2026-12-18).** 0.9.4.1 accepted by Project Owner on 2026-12-18 after independent review. Stable IDs 0–8 and optional innate source delivered; legacy gameplay unchanged, Wanderer reserved until .2. Reported Focused 52/52, Core 590/590 (570 prior cases retained), Windows x64 persistence 3/3; no independent test execution. Next .2 implements complete Wanderer/Gatekeeper/Poacher profiles. Preserve legacy decoding and verified previous unlocks; distinguish pre-D09 journals from newly written profiles and resolve ambiguous zero-best/no-verified-journal cases without inventing history. Full/G2/human and Android/WebGL remain deferred.
