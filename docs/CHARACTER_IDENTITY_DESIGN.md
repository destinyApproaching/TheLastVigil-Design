# 0.9 Character Identity — approved design

> Public consultation export, 2026-12-17. Gameplay/design content from the source snapshot; unavailable internal links are replaced with textual references. The 0.9 mechanics are approved design, not implemented gameplay. This consultation may challenge them; it does not authorize implementation. For current 0.8 runtime status and newer tuning see [CURRENT_BASELINE.md](CURRENT_BASELINE.md).

**Status:** Project Owner approved 0.9.2 philosophy (C01–C11), 0.9.3 consolidated concepts (D01–D10) and supplements D11–D13, 2026-12-17. Implementation is staged; only an explicitly authorized issue may change runtime. Numerical values are initial tuning hypotheses, not final balance. [Audit](../Reports/CharacterIdentity/CHARACTER_IDENTITY_AUDIT_0_9_1.md) · [Plan](CHARACTER_IDENTITY_IMPLEMENTATION_PLAN.md).

## 0.9.2 — philosophy

| Decision | Approved rule |
|---|---|
| C01 | Exactly eight release callings. |
| C02 | Passive rules and automatic triggers only; preserve movement-only input and existing passive dodge. No active buttons. |
| C03 | Distinct rules and mechanics, not merely different starting stats. |
| C04 | Meaningful trade-off for each central benefit; may be behavioral, resource or timing based, not necessarily a flat penalty. |
| C05 | All weapon families remain available; genuine incompatible Vows may still be prohibited. |
| C06 | Three thematic starter choices each; actual opening viability before catalog coverage. |
| C07 | Weak archetypes may be renamed or rebuilt while keeping stable identity. |
| C08 | Identity and its price must remain meaningful in Endless. |
| C09 | Incompatible active runs reset safely to hub; preserve meta-progression/settings. |
| C10 | One central rule with related effects, clear benefit and price in 2–3 short mobile-card lines. |
| C11 | Rename Pyromancer to Arcanist, maintaining calling ID 2. |

Design rules: (1) advantage and cost must not disappear as additive stats grow; (2) keep shops and rewards meaningful in late builds; (3) distinguish innate character rules from Keystone mid-run direction and voluntary Vow contracts; (4) review compatibility across all 82 entries through shared contracts and targeted conflicts; (5) make behavioral conditions feasible on a crowded arena; (6) use immediately legible feedback and compact Android cards; (7) separate tuneable numbers from stable mechanics and invariants. No new character-control system, eight unrelated subsystems, art production or global balance pass.

## 0.9.3 — approved concepts and prototype parameters

All eight concepts are selected. Apply their respective bonuses and prices together; never activate a penalty alone on an incomplete character. Weapon force means the applicable intrinsic combat strength, respecting source attribution and existing modifier order; do not recursively multiply derived effects.

### D01 Gatekeeper — Bastion (G01)

One shield charge on wave entry; recharge near live hostile enemies within 3 m. Base recharge 5 s; effective defensive Armor A (nonnegative, actually contributing to mitigation) gives T = max(3, 5/(1 + .02 A)) seconds. Iron Tithe does not benefit from converted-away Armor. Outside the radius pause progress instead of resetting. Dodge is checked before shield consumption. Consume a charge to absorb the next eligible hostile hit completely, followed by .75 s shared immunity (not independently stackable). Do not report the blocked hit as actual HP loss or actual damage for retaliation/healing effects. Trade-off: weapon damage ×.90, including melee builds. Check late wave crowd hits, immunity composition, armor conversion and shield feedback.

### D02 Poacher — The Hunt (P01)

One reachable marked enemy in a local selection radius (initial maximum 8 m), not an inaccessible enemy across the arena. Weapon damage ×.90 outside the hunt reward, ×1.25 during a successful hunt for 4 s (absolute factors, not multiplied together); refresh, do not stack. A marked life killed by an eligible player source completes the hunt; ordinary kill attribution remains unchanged. Bosses/eligible durable targets may complete hunt stages at distinct 25% HP thresholds once each; healing does not reset thresholds. Soft target preference is permitted only inside the weapon's legal targeting geometry, readiness and overkill rules; otherwise use ordinary targeting. Resolve precise selection, re-mark and boss threshold policy in the owning issue, without a new targeting architecture.

### D03 Arcanist — Resonance (A01)

Eligible intrinsic weapon hits alternate innate Burn and Poison through one hero-wide .8 s cooldown. This must work from wave one with any viable single starter, not only named elemental weapons. Combining two different named Burn/Poison/Bleed effects consumes the selected effects for one area reaction (initial radius 2 m, per-target-life cooldown 2 s). Loss of ongoing status damage is the trade-off; no new critical, status application, on-hit or recursive reaction from this secondary event. Respect status snapshots and lifetime attribution, not an arbitrary estimate of future movement. K01 delayed damage and other unnamed periodic effects (including Sticky Slime's intrinsic effect) are not automatically Burn/Poison/Bleed. Hex Totem and other secondary-only weapons need explicit eligibility closure. D11 defines reaction strength below. Keep UI to the central rule and cost.

### D04 Artificer — Network (E02)

Two bounded innate nodes, first on wave entry. Add another with both elapsed time (initial minimum .75 s) and meaningful distance (initial 3–10 m from last node); FIFO replacement. Running beyond valid range starts a new network rather than stretching an invalid link; standing still cannot place overlapping nodes. One 1 m-wide connection acts as a tripwire: crossing applies a 3 s enemy vulnerability mark. Weapon damage ×.90 against unmarked enemies, ×1.25 against marked enemies (absolute factors). Affect enemies, not projectiles, so melee, ranged, status and devices can benefit. Replacing the line must not fabricate crossing events; use bounded swept/contact checks. Innate nodes are not weapon devices and do not generate device count, death/reward procs or Scrap Capacitor benefits. Verify composition with Frostbite Resonator, moving targets, wave resets and crowded visual/performance budgets. No general graph or arbitrary node count.

### D05 Blood Knight — Blood Reserve (B02)

Eligible healing redirects 30% while injured or 15% at full HP, after applicable modifiers and source budget, before HP clipping (see SC01 and D13). Cap reserve at 12; reaching 6 permits automatic spending for one 4 s ×1.30 weapon-strength buff. No stacking or unbounded potency. At full reserve redirect nothing further. This costs healing when injured but does not punish perfect avoidance by eliminating all accumulation. Confirm exact spend/refresh behavior while active and a healing event crossing full HP in the owning issue; no duplicate healing or overflow rewards.

### D06 Grave Robber — Buried Treasure (R02)

Two caches at approximately 20% and 45% of wave duration, never spawn at the end without a collection window. Only actual hero presence in a small reachable zone can open them (initial .8 m radius, .6 s continuous contact); ignore Magnet, Collector Drone and physical shard pickup. Redistribute guaranteed wave stipend: base 70%, each found cache 30%, yielding 70/100/130% with zero/one/two caches. Other income is unchanged. Record separate pending cache proceeds, pay only on legitimate wave settlement, never posthumously or twice. No XP, fuel, shard/coin-pickup procs or bank credit for this synthetic payout. Resolve deterministic reachable placement, rounding, early completion and interruption with existing streams and atomic settlement.

### D07 Penitent — Sacred Ascension (T01+T02)

Two slots and no legacy +95 Power. Multiply applicable tier-scaled weapon strength by 1.8 / 2.1 / 2.4 / 2.7 at tiers I / II / III / IV respectively. At IV + N ranks, multiplier is 2.7 × (1 + .3 × sqrt(N)), N nonnegative. At IV, purchase an offered weapon directly into irreversible smelting of a selected IV copy (no temporary third slot). Offer tiers I/II/III/IV award 1/2/4/8 points; next rank costs 4 + 2N points, N the current temper rank. Keep ranks and residue by stable copy identity; wallet, offer, rank and paid basis update atomically. No increase to resale basis from smelting, no free transfer of progress, no discount/recycling arbitrage. Maintain normal legal buy/merge rules below IV. D12 restricts scaling; the IV→IV+1 step is a notable +30% strength jump for early playtest. Silent Forge remains incompatible if capacity would be illegal. Test low-tier openings, maximum tier shop relevance and long Endless.

### D08 Revenant — Divided Soul (V01)

Eight slots, two independent tier I copies of the chosen starter, each with zero paid basis. Fixed weapon damage ×.85 and ordinary weapon attack frequency ×.90 (equivalently ordinary interval divided by .90). Keep independent fixed clocks and global budgets; do not double-penalize shared effects or add unsanctioned proc scaling. Full eight-slot nominal throughput equals 6.12 ordinary unmodified weapons, not proof of parity. More attacks, devices, coverage, status applications, family bonuses and economy remain specific playtest targets. Silent Forge allows six fixed-penalty slots with base relic capacity 5 increased to 8, including the Vow itself; penalties do not disappear. No resale windfall from free copies sold or merged; merged paid basis retains the real historical paid amounts. Check all three dual-copy starts, especially Snowball and Sticky Slime.

### D09 Starting catalog and stable identity

Initial stat gifts below are production targets when each complete identity is integrated, not independent changes for the foundation. The roster IDs/clear gates are stable. Display name changes never renumber serialized enum values. All chosen weapons are tier I; one copy except Revenant's two. Existing enum identifiers are authoritative, with player-facing names shown where different.

| Calling ID / display | Starting gift | Slots | Unlock (clear) | Three choices (stable weapon ID) |
|---|---|---|---|---|
| 0 Gatekeeper | Vitality +6, Armor +3 | 6 | 0 | Falchion (Sword 1), Maul (Warhammer 7), Frying Pan (27) |
| 1 Poacher | Pace +8, Reach +5 | 6 | 0 | Pike (Spear 3), Automatic Rifle (11), Revolver (9) |
| 2 Arcanist (legacy Pyromancer) | Arcane +3, Periodic Damage +10 | 6 | 0 | Laser (17), Chain Lightning (16), Frost Lantern (18) |
| 3 Artificer | Engineering +4, Area +5 | 6 | 0 | Turret (21), Mines (22), Mortar (15) |
| 4 Blood Knight | Leech +8, Vitality +4 | 6 | 3 | Fists (8), Orbit Blades (26), Falchion (Sword 1) |
| 5 Grave Robber | Luck +10, Harvest +3 | 6 | 6 | Slingshot (14), Shotgun (10), Boomerang (13) |
| 6 Penitent | No additional flat stats | 2 | 10 | Maul (Warhammer 7), Revolver (9), Laser (17) |
| 7 Revenant | No additional flat stats | 8 | 15 | Automatic Rifle (11), Snowball (28), Sticky Slime (19) |

24 starting selections, not 24 distinct weapons. All 25 active weapon kinds remain eligible in the market. Retired Bow 0, FireStaff 2, Tome 4, Crossbow 5 and all live enum identities stay stable. No need to assign every type as a starter; utility-only choices may remain niches. Actual first-wave viability is checked in 0.9.4.6, not inferred from these numbers.

## D10 Shared compatibility contracts

InnateCallingEffect is a distinct, non-removable calling source and lifecycle, sharing appropriate modifier/event execution with existing systems. It does not occupy a relic slot, appear in shop, rewards or relic inventory, affect relic counts, or become sellable. No new universal event framework if existing seams can satisfy the contracts. Preserve source, owner, life/copy identity, ordering, deterministic clocks and no-op legacy behavior.

| Contract | Required behavior | Targeted conflicts |
|---|---|---|
| SC01 Healing | D13 order; one budget, no duplicate diversion, HP or overflow accounting. | Blood Reserve; Leech/Tourniquet, Mender's Bell, Overflowing Grail, Glass Eye, Hollow Crown |
| SC02 Defense | Dodge/mitigation/protection ordered; full shield absorb is not HP loss; shared immunity. | Bastion, Iron Tithe, actual-hit/retaliation relics |
| SC03 Combat events | Preserve D/S/P source distinctions, source snapshots, per-life ownership, bounded procs, no fake direct kills or duplicated reward. | Hunt, Resonance, status relics R25–R28, I34, Ashen Covenant, periodic/secondary kill effects |
| SC04 Devices and space | Intrinsic devices keep fixed clocks, floors, lifetime and real ending events; innate nodes separate; no synthetic repeated crossing. | Network, Scrap Capacitor, Frostbite Resonator, turret/device modifiers |
| SC05 Economy | Distinct cache stipend, atomic offer/copy/wallet identity, real paid basis, reroll/lock/discount and deterministic receipt. | Buried Treasure, smelt, Tidal Coin, economy Keystones, Hungry Crowd |
| SC06 Capacity | Preserve approved 2/6/8 base slots, copy IDs, legal merge and Vow constraints, actual occupied slots and family counts. | Sacred Ascension, Divided Soul, Silent Forge, Communion, Vigil of One, family bonuses |

Review all 82 catalog entries by contract grouping with targeted checks of known collisions; this is not a claim that all 656 combinations are individually executed. Check all 25 weapon definitions through five archetypes: direct, intrinsic periodic, devices, control/zones and utility (Collector Drone). Some weapons span multiple groups. Validate actual scaling, target selection, attribution and lifetime on representative cases. Shared contracts and direct conflict tests must demonstrate that neither an innate effect nor an existing relic becomes redundant or exploitable. Record non-applicable and unresolved cases explicitly. Before implementation of a given pair, close remaining semantics against actual source and request owner decision if material design choices remain. Don't silently invent missing rules or proceed on contradictions.

## D11 Resonance formula

Use D = K_R × (S1 + S2), the normalized snapshot strength per second of two consumed named statuses, not predicted remaining damage or travel. Burn and Poison use their stored tick strength and cadence (including the selected poison-stack treatment); Bleed uses stored damage per distance normalized by a reference movement speed. Initial proposal K_R = 2 seconds; reference speed, innate status strength, precise stack consumption, trigger order and scaling boundaries require verification and closure in 0.9.4.3. Apply DoT-strength modifiers once through the snapshot; reaction remains non-recursive secondary damage. No fresh critical/status chain.

## D12 Tempering scope

Sacred Ascension strengthens applicable intrinsic combat quantities (damage, damage of installations, periodic strength, appropriate numeric support effect) via shared weapon scaling. Do not extend cooldowns or reduce intervals, increase control duration, device count, economic/fuel quantities, resale value or other reward throughput. Do not multiply a derived projectile/DoT/device effect twice. Collector Drone's applicable combat strength may scale; fuel and economy do not. No 25 hand-authored leveling subsystems.

## D13 Blood Reserve healing contract

Resolve source eligibility, received-healing modifiers and shared healing limits/budget first; then reserve diversion, actual HP restoration, and only the permitted remainder to existing overflow handlers. Leech may contribute to reserve at full HP as a calling-only exception, without bypassing the shared budget; charge actual HP plus diverted blood only once. Unaccepted Leech remainder does not become legal overflow for Overflowing Grail or Hollow Crown. Renewal/fruit and other eligible sources retain their existing remainder rules. At full reserve, do not divert; no free resources from rejected/suppressed healing; maintain fractional accounting as appropriate. Actual healed events (e.g. Mender's Bell) count restored HP, not blood. Ordinary inter-wave refill/shop effects follow existing bypass rules. Before writing implementation, trace actual recovery/Leech flow and report any conflict with this contract. The framework task checks feasibility read-only; implementation belongs to 0.9.4.4.

## Save and acceptance

Bump the active-run schema at the framework boundary. Recognized incompatible 0.8 active runs must not resume under new calling rules; return safely to hub, retaining committed highest clear/unlocks, settings and unrelated historical stores. Preserve Save V2 A/B fail-closed publication, exact retry, old/new mixed-generation handling, checksum, RNG and WebGL persistent verification. Never blindly delete profiles or treat corrupt/unknown records as verified progress. Each later incompatible payload change must intentionally version and reject incompatible active data, not reinterpret it. Keep current-schema run semantics and pre-wave retry. See [implementation plan](CHARACTER_IDENTITY_IMPLEMENTATION_PLAN.md) and existing save contract (reference outside public snapshot).

Technical validation is separate from owner playtesting. All opening choices, representative mid/late/Endless interactions, UI clarity, meaningful decisions and real trade-offs are reviewed before global balance in 0.10. Physical Android and allocation-positive-control follow-up remain deferred to 0.10, not passed.
