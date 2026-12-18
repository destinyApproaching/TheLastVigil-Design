# 0.10 — Global Balance & Gameplay Design

**Draft 0.1 · 2026-12-18 · design consultation only.** Owner accepted 0.9.5 with residual risks and authorized design of 0.10. None of the candidate mechanics, thresholds, phase breakdown or experiments below is yet approved. Existing rules remain binding until explicitly superseded. No execution, runtime change, task launch or balance freeze.

## 1. Product direction

Preserve the movement-only arena roguelite, automatic independent weapon copies, meaningful shop choices, distinct nine callings and build synergies. Aim for satisfying repeated farming and deep build construction, with success driven mainly by build choice, positioning and progression rather than fast manual aiming or twitch execution. A strong build should visibly earn its power. Avoid making combat trivial by waiting out timers, but evasion remains a legitimate survival strategy. Persistent rare rewards and long-horizon metaprogression belong to the separate 1.0 design; do not promise or add them in 0.10. The current 20-wave campaign, optional Endless, elite/boss identities, stable catalog and save contracts are the starting constraints, not authority to change them. Platform policy remains Windows-only for execution, Android as product target, Web secondary.

## 2. Evidence carried from 0.9

- Accepted Full 999/999; technical correctness does not demonstrate fun. All nine callings, 25 weapons, 82 catalog entries and 27 starter profiles covered.
- Owner survived seven waves using only Orbit Blades by evasive movement; later confirmed corrected close-range contact. Base contact 0/36 to 36/36 in controlled probes; H14 automated opening 7 kills/defeat to 31 kills/43 coins. High Reach/small Area may reopen a gap, R13 inconsistent, both corrected combat-oriented long runs died W4. One fixed-step opening still earned just 13 coins.
- Across .6, 176 automated attempts, 435 wave rows, 52 defeats. All 43 matrix scenarios attempted before/after; 131 early W2+ damage rows unavailable, multi-wave cases repeated. No formal human credit. Combat and evasion policies are not representative human skill; compare distributions, not best seeds.
- On completed .6 repeat combat-oriented W4–8 windows (small selected cohort), mean empty seconds 22.57/18.87/26.92/0.23/0.03; W4/5/6 durations 30/35/35 s. W7/8 can saturate the 32-active cap. Formation timing, lane safety and quick clears explain gaps; no unintended admission failure established. Evasion can also survive dense waves with poor collection. Do not equate density alone with challenge.
- Mines, Mortar and Sniper survival risk; single-target overkill, delayed attacks and routing can reduce realized value. Natural recharge/reactions and cache excavation observed in some automated cases, not guaranteed every opening. Readability and natural IV+ affordability unresolved.
- G2 and final integration provide bounded capped Windows timing; ordinary-player allocation bytes BLOCKED. No claim of spare mobile performance, leak-free execution or unlimited enemy count.

## 3. Proposed core loop and design principles

Choose calling/starter → fight and collect → earn resources and XP → make consequential market/build choices → face a new encounter with visible growth → finish campaign or opt into Endless. Reward combat without making every kill mandatory or forcing contact damage. Strong builds may clear quickly; use encounter pacing and safe pickup opportunities rather than invisible punishment for effective builds. Give weaker builds credible recovery choices without guaranteeing victory. Preserve interesting archetype differences; balance effective output and total utility, not identical raw DPS. Avoid dominant compulsory stats, rare-drop dependence in a baseline opening, and mandatory micro-intensive movement for ordinary difficulty.

## 4. First decision: encounter pressure model (unapproved)

A — Tune existing fixed schedule. Adjust intervals and composition one archetype at a time; lowest change risk but may leave structural empty stretches.

B — Recommended hypothesis: authored wave identity + deterministic background pressure. Maintain specialist timing, fixed per-wave offered budgets, bounded background batches or explicitly authored replenishment rules, safe spawn lanes and caps. Tune baseline pressure for standard difficulty rather than measuring player DPS and rubber-banding against strong builds. A fast clear should still be rewarding; quiet pickup windows are deliberate. Elite/Boss fights retain distinct mechanics and readable support windows. For W5 evaluate early successful end after paid elite defeat and a defined pickup grace period separately. No catch-up flood or forced unsafe placement. The exact schedule/budget/completion semantics, cap and reward accounting are open design decisions. Test the simpler A candidate against B before choosing.

C — Runtime power-adaptive difficulty. Would scale opponents or rewards against estimated current build strength. Not recommended as default: obscures power growth, risks penalizing good builds and complicates deterministic comparisons. Requires separate owner approval if explored.

Do not increase the active cap above 32 without a separate measured performance and gameplay decision. No automatic economy increase from more births: reconcile paid lives, actual pickups, bank, stipend, XP, prices and market options. No global HP or damage multiplier as a substitute for pacing.

## 5. Candidate evaluation contract (proposed, not an SLA)

Reuse accepted data and exact 0.9.5 baseline rather than rerunning the whole historical audit. Identify missing metrics, choose small legal paired scenario sets and retain all failures. Start with W1–3 openings and W4–8 pressure windows; representative weak/typical/strong earned builds; same declared seeds/difficulty and comparable policies, plus disjoint holdout seeds and real human checks. Use normal-speed rendered runs for experience signals and focused fixed-step cases for causality. Stage fixtures only when labeled, do not claim natural progression from them. Compare C combat/collection and E avoidance plus weapon-appropriate policies; neither replaces humans. Record outcomes, uncertainty and setup/stalls. Predeclare candidate comparisons and bands after measuring baseline, before testing candidates.

| Dimension | Metrics / questions |
| --- | --- |
| Engagement | Empty seconds and longest gap, time with attackable reachable targets, threat proximity, route variety, purposeful pickup windows, phase transitions. |
| Pressure | Offered/attempted/admitted lives, cap/placement denials, mean/peak active, kill throughput, actual incoming loss/minimum HP/deaths, evade-only vs combat outcomes; distinguish ranged/terrain risk. |
| Progression | Paid kills, pickup and bank, earned XP/coins, wallet and legal offers, next-wave purchasing decisions, copy/tier/rank milestones and failure/recovery. |
| Weapons and callings | Realized hits/HP loss, overkill, missed contact, uptime/cooldowns, clear vs single-target/utility, proc opportunity and actual use, distinct archetype roles. |
| Human experience | Ability discovery, clarity, perceived control, boredom/pressure, meaningful choices, desire for another run. Retain all 43 pending matrix IDs; map new final-candidate evidence, no automated human credit or blanket waiver. |
| Technical guardrails | Correctness and economic conservation, stable identities, transactional save compatibility, bounded work/cleanup, measured Windows frame tails/allocations with valid controls. No inferred mobile result. |

Candidate objectives: reduce unintended long idle stretches without turning every wave into W8; preserve readable specialist/boss identity and safe routes; make active combat and collection materially improve progression; allow different viable builds and earned power spikes; avoid worsening ordinary opening survivability or economy beyond agreed tolerances. Numerical acceptance bands are **TBD**, not universal kills/FPS targets or forced parity. Confirm with owner comparisons. A candidate may be rejected and baseline restored without rewriting history.

## 6. Proposed sequence (each step separately authorized)

| Step | Scope | Deliverable / gate |
| --- | --- | --- |
| 0.10.1 Global Gameplay Audit & design freeze | Reuse 0.9 evidence; close only priority evidence gaps, model combat/economy dependency, agree pressure model, difficulty and run goals. | Baseline ledger, prioritized hypotheses, measurable candidate bands, design decisions and experiment matrix approved by owner. |
| 0.10.2 Combat & Enemy Pressure | Compare A/B in isolated reversible experiments, maintain safe admission and role identities. | Matched W1–8 metrics plus downstream income/exposure and owner feel check; reject or approve candidate. |
| 0.10.3 Economy & Progression | Tune earned resource flow, prices, shop choices and tier progression in conjunction with accepted pressure changes. | Legal natural progression samples, no economy exploit or forced rare drop; revisit pacing if tradeoff fails. |
| 0.10.4 Weapon & Character Balance | Prioritize Orbit Reach/Area, Mines/Mortar/Sniper, review 25 weapons × roles and nine identities across starter and later build scenarios. | Preserve identities and distinctive strengths; compare actual output, risk and economy; targeted regressions. |
| 0.10.5 Build Diversity | Review 20 main stats, specialized stats, 82 entries, synergies and meaningful opportunity costs. | Viable contrasting builds; no compulsory one-stat or dominant universal path; preserve atomic contracts. |
| 0.10.6 Campaign & Endless Scaling | Evaluate all campaign waves, elites/bosses, danger and Endless curve. | Consistent learning and challenge, earned progression, representative bounded sustained workload. |
| 0.10.7 Extensive Gameplay Testing | Final paired/holdout automated trials and risk-prioritized genuine human screening; iterate with owner decisions. | Explicit human evidence disposition, balance acceptance separate from technical validation; integrated regression on final approved source. |

Steps 2–5 are iterative: do not freeze economy or weapon tuning in isolation if feedback invalidates it. Preserve baseline, compact reports, case names and legal test profiles; use Focused/Core by risk and Full at integrated final gate, not after every minor parameter trial. If an intentional balance change alters a pinned numeric test, document owner-approved rule and retain equivalent invariant; do not weaken safety assertions. No scope creep into production art, engine changes, Android/WebGL execution or 1.0. No automatic next-task launch.

## 7. Owner decisions pending

First choose the desired pressure philosophy A/B/C (recommend B with A as simpler comparison). Then agree standard-difficulty target experience, run/session length, acceptable evasion vs active-farming tradeoff, degree of build disparity, economic milestones and higher-difficulty philosophy. Current numerical values are evidence, not proposed final values. Finalize only after owner discussion, optional independent design critique and baseline review. Do not generate implementation issue until relevant design scope is approved.
