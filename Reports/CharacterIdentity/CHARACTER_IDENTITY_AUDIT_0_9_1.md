# 0.9.1 — Character Identity source audit

> Public consultation export, 2026-12-17. Gameplay/design content from the source snapshot; unavailable internal links are replaced with textual references. The 0.9 mechanics are approved design, not implemented gameplay. This consultation may challenge them; it does not authorize implementation. For current 0.8 runtime status and newer tuning see [CURRENT_BASELINE.md](../../docs/CURRENT_BASELINE.md).

**Accepted design input; historical baseline 7e06f4bdae1bdcfca14596712c745e21dabbf121 (0.8.9.1 accepted).** Source-level findings, not new runtime measurements. This record consolidates the audit and discussion; [approved design](../../docs/CHARACTER_IDENTITY_DESIGN.md) supersedes its recommendations.

## Existing roster

VigilCatalog (reference outside public snapshot) defines the eight ordered callings as Gift, slots, unlock and starter choices. The first six have six slots; the last two have two and eight. All use the shared automatic-weapon loop and movement controls.

| ID | Calling | Starting gift (legacy) | Slots | Cleared wave to unlock | Starting choices (legacy enum names; alternates included) |
|---|---|---|---|---|---|
| 0 | Gatekeeper | Vitality +8, Armor +2 | 6 | 0 | Sword, Fists, Warhammer, Kick, OrbitBlades, FryingPan |
| 1 | Poacher | Ranged +4, Pace +12, Armor -3 | 6 | 0 | AutomaticRifle, Revolver, Shotgun |
| 2 | Pyromancer | Arcane +5, Speed +12, Vitality -5 | 6 | 0 | Laser, FrostLantern, ChainLightning |
| 3 | Artificer | Engineering +8, Harvest +5, Melee -3 | 6 | 0 | Turret, Mines, Scarecrow, HexTotem, BlackHole, Mortar |
| 4 | Blood Knight | Leech +14, Melee +6, Pace -8 | 6 | 3 | Sword, Spear, FrostLantern |
| 5 | Grave Robber | Luck +22, Harvest +10, Power -12 | 6 | 6 | Scarecrow, Slingshot, Boomerang |
| 6 | Penitent | Power +95, Speed +45, Dodge +10 | 2 | 10 | Laser, SniperRifle, Shotgun |
| 7 | Revenant | Speed +20, Power -20, Vitality -6 | 8 | 15 | Snowball, StickySlime, AutomaticRifle |

30 choices including alternates, 24 distinct starter types; CollectorDrone has no starter home. Market has 25 active kinds and 29 stable weapon ordinals including four retired kinds. Historical enum names are not necessarily player-facing names.

Six callings differ mainly in additive gifts and initial weapons. Penitent and Revenant additionally change capacity; hence three structural profiles, not eight distinct rule sets. Simple nominal arithmetic for an otherwise identical eligible weapon: Penitent 1.95 × 1.45 = 2.8275 starting multiplier; Revenant .80 × 1.20 = .96. These figures are illustrative, not measured DPS, and omit family, weapon, proc and economy effects. With accumulating additive stats, the Penitent advantage and Revenant cost dilute while slot differences persist. Neither early nor Endless balance follows from this arithmetic.

## Integration surfaces and risks

- T01 — Active Save V2 serializes calling and starter IDs, reconstructs slot and stat constraints using the current catalog, and validates capacity and rewards. See checkpoint constructor (reference outside public snapshot), journal (reference outside public snapshot) and save contract (reference outside public snapshot). Old runs must not silently acquire new rules; preserve best-clear/unlock and settings independently. A/B publication, interrupted writes and WebGL must remain sound.
- T02 — Characteristics (reference outside public snapshot), battle integration (reference outside public snapshot), and relic conditions (reference outside public snapshot) already centralize relevant effects, but relic presence gates parts of conditional processing. A calling's effects must be independently present even with no relics; no eight competing combat implementations.
- T03 — Use existing damage attribution, status lifetimes, healing budgets, shared cooldowns, device lifetimes and exactly-once kill/reward settlement; protect from feedback loops and secondary effects recreating direct events. Recovery (reference outside public snapshot) and market (reference outside public snapshot) are affected contracts, not permission to redesign them.
- T04 — Existing characteristic tests (reference outside public snapshot) pin eight legacy gifts and starters. Keep their compatibility coverage for legacy adapters; replace only intentionally superseded production expectations with named contracts and invariants, not brittle balance snapshots. Preserve all unrelated regressions.
- T05 — Run overlay (reference outside public snapshot) needs short readable descriptions and safe starter selection. Android readability and one-wave viability are playtest requirements, not established facts.

## Conclusions and gate

Keep eight heroes and the 0.8 shop/effect system. Separate character rules (from wave one), Keystone build turns and voluntary Vow contracts. Use bounded passive mechanics, meaningful trade-offs, universal weapon access and scalable strength/cost rather than flat bonuses alone. Defer art models and balance until gameplay is established. Review the entire catalog through six shared contracts and five weapon archetypes, with targeted cases for known conflicts. Historical 0.8.9.1 Full 914/914 and Windows/WebGL restore evidence are recorded in the integration report (reference outside public snapshot); physical Android NOT RUN and allocation measurement BLOCKED remain deferred to 0.10. No new Unity runs, full pairwise simulation or balance acceptance claimed by this audit.
