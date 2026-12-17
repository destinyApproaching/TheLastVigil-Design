# 0.9 Character Identity — implementation and acceptance plan

> Public consultation export, 2026-12-17. Gameplay/design content from the source snapshot; unavailable internal links are replaced with textual references. The 0.9 mechanics are approved design, not implemented gameplay. This consultation may challenge them; it does not authorize implementation. For current 0.8 runtime status and newer tuning see [CURRENT_BASELINE.md](CURRENT_BASELINE.md).

**Owner-approved scope, 2026-12-17.** [0.9.1 audit](../Reports/CharacterIdentity/CHARACTER_IDENTITY_AUDIT_0_9_1.md) accepted; [0.9.2 philosophy and 0.9.3 consolidated design](CHARACTER_IDENTITY_DESIGN.md) approved (C01–C11 and D01–D13). No runtime change or new validation is implied by approval. Follow AGENTS.md (reference outside public snapshot), workflow (reference outside public snapshot) and testing (reference outside public snapshot). Use one Astra 6.3 session per task, no subagents or CLI helpers. No experiment or model switching is part of 0.9.

## Schedule and gates

| Task | Scope | Recommended effort | Required earlier gate |
|---|---|---|---|
| 0.9.4.1 | Character Framework | High | 0.9.3 approved |
| 0.9.4.2 | Gatekeeper & Poacher | Medium | .1 accepted |
| 0.9.4.3 | Arcanist & Artificer | High | .2 accepted |
| 0.9.4.4 | Blood Knight & Grave Robber | High | .3 accepted |
| 0.9.4.5 | Penitent & Revenant | High | .4 accepted |
| 0.9.4.6 | Character UX & Early Playtest | Medium | .5 accepted |
| 0.9.5 | Final Regression & Technical Acceptance | High | .6 accepted |

Each task requires its own owner authorization, versioned Issue, clean verified base and dedicated branch/PR. The first is ready for preparation/owner launch; later issues are not authorized. Only Technical Director may record small authorized documentation changes directly on main. Astra never pushes main or merges. One independent review and owner decision per PR; fix and re-review within the same branch if necessary. No .4.7: integrated Full regression is scheduled once at 0.9.5, not duplicated in 0.9.4.

### 0.9.4.1 — Character Framework

Risk C. Foundation only; no concrete hero mechanics, no new player-facing balance or incomplete stat/slot/starting-pool changes. Existing callings remain playable with their legacy behavior until each complete identity is integrated as a coherent unit. Define stable identity and presentation mapping including Arcanist = existing Pyromancer ID 2; retain all weapon ordinals and legacy adapters. A name-only presentation transition is not a requirement for this task; no serializable renumbering. Approved new catalog values remain documented until their owning task.

- Trace current calling lookup, production and legacy inventory creation/restore, actual modifiers and event ordering, wave admission, pause/end/abandon/restore, relic gating, healing and Save V2 codec, journal and WebGL storage. Report source conflicts before changing affected behavior.
- Introduce the minimum distinct innate calling source/lifecycle (InnateCallingEffect or equivalent existing architecture). Reuse appropriate execution seams, typed source/life/copy identities and bounded event order. Establish a neutral/no-op path even with zero relics, no effect leakage across run or wave lifecycles, no relic inventory/slots/sale/reward entries or relic-count changes. Do not pre-build hypothetical generic systems, implement any of the eight abilities or modify SC01 healing behavior. Record the SC01 Leech/diversion integration seam and unresolved conflicts read-only.
- Version the active-run schema; distinguish valid recognized prior-schema active data from corrupt/unknown/ambiguous data. Incompatible active run is non-resumable and returns to a safe hub/new-run flow with committed metaprogression (including highest verified clear and unlocks), preferences and unrelated/legacy data preserved. A/B publication, predecessor continuity, terminal suppression, reset/retry reconciliation and interruption safety remain intact. Neither stale A nor B can resurrect an incompatible run; do not blindly delete files, reinterpret old bytes, fabricate unverified progression, overwrite ambiguous state or bypass required confirmation or persistent callback. New schema preserves exact market/pending reward/RNG data and safe pre-wave retry. Follow existing native and WebGL persistent-data verification, including errors and explicit recovery paths. Update SAVE_FORMAT.md to reflect actual implemented behavior. Keep the existing journal format where possible; use a clear schema discriminator, not a global metadata reset.
- Compact targeted tests: stable calling/weapon identity and legacy adapters; neutral innate execution with empty relic inventory; run/wave lifecycle isolation and reset/restore; known old active and terminal, mixed A/B versions, unrelated metadata preservation, stale-copy prevention, interrupted/error/uncertain transitions, malformed/unknown inputs and existing integrity/RNG/transaction regression; new-schema round-trip including pending shop/reward. WebGL-specific logic tests and a focused real browser persistence check if affected, using isolated profiles. No physical device requirement. Evidence must distinguish mock vs browser/native execution.
- Non-goals: Bastion, Hunt, Resonance, Network, Blood Reserve, Treasure, Ascension and Divided Soul, balance constants, shop smelting, new art, UI overhaul, infrastructure experiments, packages/project settings, serialized GUID migrations, active-combat serialization. Do not alter unrelated old gameplay to make new tests pass.

Deliver one PR plus sanitized task report (reference outside public snapshot) when created, with tested SHA, actual checks, counts, limitations, compatibility matrix and unresolved follow-up; stop before merge. Use the existing runner and the smallest adequate Focused/Core and targeted player checks. Do not routinely run Full at this step; if the actual change makes the standing Full rule necessary or evidence insufficient, report the reason and seek explicit authorization for additional Full instead of silently expanding the plan.

### 0.9.4.2 — Gatekeeper & Poacher

Implement D01/D02 and the two corresponding D09 entries together, with SC02/SC03 boundaries. Validate shield charge/pausing, shared immunity and dodge order, Iron Tithe, actual-hit callbacks; reachable target, boss thresholds, legal target preferences, non-recursive and exact kill credit. Deterministic short fixtures plus actual mechanic feedback check. Resolve precise remaining trigger policies in issue before change.

### 0.9.4.3 — Arcanist & Artificer

Close D03/D04/D11 open strength, consumption, source eligibility and mark-composition details against actual source; then integrate both D09 entries. Test single-weapon innate application, D/S/P, Bleed normalization, existing snapshot strength, cooldown and recursion limits; two-node bounds, swept crossing, legal replacement, no synthetic device event, universal weapon access and bounded Android-friendly feedback. Check status and device conflict groups and representative weapon cases.

### 0.9.4.4 — Blood Knight & Grave Robber

Implement D05/D06/D13 and D09 entries after confirming source findings from .1. Test source budget, cap, full-HP handling, overflow ordering, actual healing, fractional diversion and no stacking; cache spawn timing, contact, no Magnet/drone interaction, exactly-once success/abandon/restore, deterministic rounding/placement and payout. Close active buff/threshold and final timing semantics before implementation.

### 0.9.4.5 — Penitent & Revenant

Implement D07/D08/D12 and D09 entries. Preserve full inventory and market transaction guarantees: per-copy IV+ tempering rank/residue/save, no extra slot, tier value independent of price, no resale exploit, frozen stock and locks, free starter basis on sale/merge, slot/family/vow compatibility, fixed clocks and budgets. Test five weapon archetypes, no double scaling, utility exclusions and representative Endless progress. This is not a global balance change. If later payload revisions are incompatible, version and preserve the .1 reset policy.

### 0.9.4.6 — Character UX & Early Playtest

Integrate and check the eight player-facing names/descriptions, capacity and starts, short rule/price card, passive indicators and mobile-safe layout; use temporary minimal readable indicators, not final character models. Check all 24 starter choices manually for wave-one viability (two copies for Revenant); log seed, build, result and observations, including failures, not just win rate. Check representative normal, boss and late/Endless scenarios; compare actual movement/choices, shield window, target access, reaction frequency, node placement, cache routing, reserve use, temper progress, Revenant tempo and shop interactions. A targeted automated contract or staged fixture may assist, but do not build a heavy 24-opening PlayMode simulation or synthetic balance engine. Distinguish manual operator checks from subjective Project Owner acceptance. Raise substantial blockers; tune only authorized prototype defects, don't silently redesign or start 0.10.

### 0.9.5 — Final Regression & Technical Acceptance

Run one integrated Full at exact final tested revision, retaining the 914 baseline identities except explicitly documented intentional legacy-contract replacements with equivalent invariant coverage. Reconcile test names and failures, not just counts; record new tests and any substitutions. Verify integrated SC01–SC06 and targeted catalog conflicts, five archetypes, deterministic persistence and new-schema checkpoint compatibility. Build Windows x64, Android ARM64, WebGL; Windows process restart and actual persistent Chrome/WebGL restoration with isolated profiles. Check basic mobile viewport readability, no hidden blocking defects; physical Android and allocation measurement remain deferred (NOT RUN/BLOCKED as applicable) to 0.10, not passed. Document actual build paths/results; rerun only for a technical reason and within authorized corrective scope. Independent review, owner acceptance and squash merge are distinct. Global balance, production art, real-device and sustained horde/performance validation, human gameplay/release acceptance remain separate in 0.10.

## Evidence discipline

Use Fast/Ultra Fast off, normal effort, compact outputs and existing tooling. Keep raw logs, builds, credentials and session traces out of Git; use compact deterministic results with exact test counts, test names/failures, tested revision, duration and evidence paths. Record limitations and use NOT RUN where applicable. Existing 0.8.9.1 Full 914/914 is historical baseline, not a current pass for 0.9.
