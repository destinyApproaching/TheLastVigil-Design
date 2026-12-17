# Archived historical snapshot (0.8.3 — superseded)

For current decisions see ../APPROVED_DECISIONS.md and CURRENT_BASELINE.md.

# Design decisions — 0.8.2 and 0.8.3

**Status, 2026-12-15:** 0.8.3 concept review provisionally complete. The owner retained all 82 candidates and accepted the six concluding design contracts. Current consultation: **0.8.4 — Shop, Rarity & Economy**. This is a design snapshot, not an implementation specification or evidence of gameplay changes. The source-code baseline is unchanged. All tuning numbers, rarity assignments, prices and copy limits below are candidate values unless explicitly identified as a design rule. No authorization to implement. The owner has not yet selected a 0.8.4 shop or economic model; brainstorm independently.

These are the twelve principles explicitly approved in the subsequent design discussion. They take precedence over conflicting recommendations in the original 0.8.2 report. They are NOT implemented mechanics. Numerical values and full specifications still require owner approval.

1. Hybrid architecture: shared characteristics plus specialized modifiers and unique effects.
2. Retain the four weapon families: Melee, Ranged, Elemental (Arcane), Engineering.
3. Global Power applies to all families, including Engineering, with both positive and negative modifiers.
4. Retain flat family damage together with percentage global damage.
5. Life steal based on actual enemy HP removed, with a hero-wide recovery budget.
6. Separate Reach (distance) and Area (attack coverage).
7. Introduce Critical damage.
8. Allow Magnet (pickup radius) as a level-up option.
9. Move Discount and Fruit healing out of the main characteristic roster into specialized properties. Preserve their functionality and stable identities where needed.
10. Four level-up options with at least one applicable useful choice; preserve room for experimentation.
11. Retain independent weapon attacks and family pair bonuses.
12. Centralized tuning, stable identifiers and bounded combat effects.

## Working candidate roster (not a final count or implementation specification)

Vitality, Renewal, Leech, Armor, Dodge, Pace, Power, Melee, Ranged, Arcane, Engineering, Attack speed, Critical chance, Critical damage, Reach, Area, Luck, Harvest, Magnet. Periodic damage has subsequently been provisionally accepted as the twentieth main characteristic in 0.8.3. The final implementation roster and formulas still require consolidated approval. Discount and Fruit healing remain specialized properties, not discarded mechanics.

## Historical 0.8.2 design directions (superseded by 0.8.3 decisions where applicable)

- Life steal: use actual accepted HP loss, not requested or overkill damage. A shared, configurable healing-rate/burst budget should prevent unlimited sustain from crowds or duplicates. Exact limits, fraction/reset rules and generated-enemy eligibility are open. Contact-count healing could instead be a unique item or character rule.
- Reach versus Area: e.g. spear length versus width; mortar placement range versus blast radius; orbit radius versus contact thickness. Geometry coefficients, bounds, mine trigger consistency, Warhammer's radius and Snowball/Pan eligibility require explicit decisions. Do not automatically scale every weapon dimension.
- Periodic damage: explore renewable or bounded stacking effects and conversion of direct damage into periodic damage. Burning, poison, bleeding and curse are examples, not an approved status roster. A shared periodic damage stat should be justified by usable sources beyond Sticky Slime. Default nonrecursive effects and accurate attribution; detailed proc eligibility is open.
- Items may grant extra projectiles, penetration, projectile speed, bounces, chain count, named effect durations, reload speed, device capacity/efficiency, specific control or healing effects. These need not become global level-up characteristics.
- Possible weapon changes: Frost Lantern shatter window separate from freeze; Drone-only fuel-starvation fallback; local item modifiers for Sniper, Shotgun, Pan and Boomerang. No weapon redesign is approved yet beyond the implications of the twelve principles.
- Permanent progression proposal: unlock characters, weapons and items through achievements and earned permanent currency, with guaranteed access and optional random containers. This is exploratory. Prefer distinguishing unlocked eligibility from permanent run power. No final currency count, unlock price, achievement, container or profile policy.
- Separate balance numbers from mechanical rules. Avoid automatic chains of procs, duplicated formulas, inconsistent previews and speculative universal frameworks. Maintain Android performance. Existing saves need a deliberate compatibility decision before implementation.


## 0.8.3 — provisionally accepted architecture

1. Two classes: Items and Relics. Weapon tiers I–IV remain; Items have fixed rarity, no tiers or merging.
2. Items may stack additively without an overall inventory cap; individual copy limits apply. Partial resale allowed.
3. Relics are unique, tierless, use configurable shared capacity and may be sold or replaced except irreversible vows. Keystone can cost multiple slots. Working example: capacity 5, ordinary Relic 1, Keystone 2, vow 1. Capacity and Keystone cost are NOT final.
4. Vows/curses are voluntary, at most one irreversible vow per run, with full consequences shown and a penalty-free refusal.
5. Periodic damage is the twentieth candidate main characteristic (provisionally accepted); guarantee reasonable access to periodic sources through the economy. Burn, Poison, Bleed accepted as distinct statuses. Shared Leech budget does not restrict normal Renewal or fruit.
6. Prefer natural synergy rather than mandatory sets, multiple independent routes to each key archetype, useful existing items plus new mechanics. Separate Item and Relic pools; exact shop layout, reward routes and weights remain open.

## Current 82-candidate catalog

All entries survived owner concept review. The following is a concise consolidation of the original candidate catalog and subsequent owner selections; it is not a full combat implementation specification. I00–I23 refer to the existing item identities (old relic IDs); the other labels are discussion IDs, not approved serialized IDs. No silent reinterpretation of old saves. C/U/R = candidate Common/Uncommon/Rare; N/R = provisional ordinary Relic reward classes Notable/Rare, not a finalized rarity taxonomy. All ordinary Relics and vows use one slot in the working model; all Relics are unique. Percent stat bonuses are additive percentage points unless stated as a local multiplier. Family stats, Armor, Renewal, Vitality, Luck, Harvest, Fruit healing use their respective units. Speed means attack speed; Critical damage adds percentage points to the crit multiplier. Discounts and Leech rates are percentage points; Tourniquet changes the relative budget, not the rate of healing per HP removed.

### Items: 24 existing identities redesigned as tierless Items

| ID | Name | Candidate effect per copy | Candidate rarity / copy cap |
|---|---|---|---|
| I00 | Iron rosary | Armor +3, Pace -3 | U / 4 |
| I01 | Blood vial | Leech +3, Renewal -1 | U / 4 |
| I02 | Briar crown | Vitality +8, Power -4 | U / 4 |
| I03 | Tallow candle | Renewal +2 | C / 5 |
| I04 | Whetstone | Melee +3 | C / 6 |
| I05 | Hawk feather | Ranged +3, Reach +5 | U / 4 |
| I06 | Cinder salt | Arcane +3 | C / 6 |
| I07 | Bellows | Engineering +4 | C / 5 |
| I08 | Blackthorn | Power +10, Vitality -4 | U / 4 |
| I09 | Windlass | Speed +10, Power -4 | U / 4 |
| I10 | Silver nail | Critical chance +5 | C / 6 |
| I11 | Pilgrim boots | Pace +7 | C / 4 |
| I12 | Mourning veil | Dodge +6, Armor -2 | U / 4 |
| I13 | Ashen sickle | Harvest +6, Power -3 | U / 5 |
| I14 | Raven eye | Luck +9 | C / 5 |
| I15 | Lodestone | Magnet +25 | C / 3 |
| I16 | Mercantile seal | Discount +10 | R / 1 |
| I17 | Herbal pouch | Fruit healing +3, Luck +4 | U / 3 |
| I18 | Glass lens | Reach +15, Area -8 | U / 3 |
| I19 | Chain glove | Melee +4, Armor +2, Speed -5 | U / 3 |
| I20 | Cracked prism | Arcane +4, Engineering +4, Armor -2 | R / 3 |
| I21 | Hunter's oath | Ranged +3, Critical chance +4, Critical damage +15, Vitality -4 | R / 2 |
| I22 | Chapel bell | Harvest +8, Renewal +2, Pace -5 | U / 2 |
| I23 | Wolf mantle | Pace +8, Speed +6, Armor -3 (owner selected new version) | R / 2 |

### Items: 14 new candidates

| ID | Name | Candidate effect per copy | Candidate rarity / copy cap |
|---|---|---|---|
| I24 | Fletching kit | Ranged +3 | C / 6 |
| I25 | Ossuary charm | Vitality +6 | C / 5 |
| I26 | Iron sole | Armor +2 | C / 5 |
| I27 | Taut cord | Speed +7 | C / 5 |
| I28 | Sun medal | Power +6 | U / 4 |
| I29 | Grave iron | Critical damage +20 | C / 4 |
| I30 | Executioner's edge | Critical damage +35, Critical chance -5 | R / 3 |
| I31 | War drum | Area +10 | C / 4 |
| I32 | Vigil lamp | Area +15, Reach -8 | U / 3 |
| I33 | Tourniquet | Candidate Leech sustained Rate budget +20% of base per copy, Renewal -2; final formula open, hard cap retained | R / 2 |
| I34 | Grave ash | Periodic damage +15 | C / 5 |
| I35 | Coin satchel | Harvest +4 | C / 5 |
| I36 | Censer chain | Melee +3, Arcane +3, Vitality -3 | U / 3 |
| I37 | Surveyor's chain | Ranged +3, Engineering +3, Vitality -3 | U / 3 |

### Ordinary Relics: 14 conditional/event effects

ICD = internal cooldown. D/S/P = direct/secondary/periodic damage. Unless explicitly excepted, secondary effects do not crit, leech, feed Hex or trigger more procs. Hero-wide limits apply unless marked per target/action/device.

| ID | Name / class | Candidate effect and limits |
|---|---|---|
| R01 | Stone vigil / N | Stationary 1.2s: Armor +6, Area +12; lost after 0.3s movement. |
| R02 | Momentum / N | Move 8m in last 3s: Pace +8, Dodge +6. Each 12m reduces the longest eligible remaining ordinary attack cooldown by 0.3s, ICD 0.5s. No reload/vent/control/fuel/device bypass or saved reduction if no eligible timer. |
| R03 | Crowd's tithe / N | Power +4 per living enemy within 4m, max 6 enemies (+24); generated enemies count. |
| R04 | Lone watch / N | Reach +12, Critical chance +8 when no living enemy within 5m. |
| R05 | Hairshirt / R | Wave entry at 55% original max HP; Power +20, Leech +3 at <=55%, deactivate at >=65%. Entry not damage/healing event. Sale does not heal. |
| R06 | Mirage Cloak / R | Actual Dodge charges next eligible direct contact to crit; one charge, 2.5s lifetime, 1.5s ICD. Not whole salvo or post-hit immunity. |
| R07 | Reliquary of ash / R | First eligible D crit per action deals 40% of actual HP removed to up to 3 neighbors within 1.5m of target; 0.6s ICD, S. |
| R08 | Bell of the drowned / N | Actual hero HP loss: Armor +6 for 3s, slow field 3m for 2s; ICD 4s. |
| R09 | Tidal coin / R | Each 20 physical shard units: up to 3 nearby S bolts, base 10 + 0.5 Engineering + 0.5 Ranged each; ICD 1s, bounded counter reset per wave; no Harvest/bank/XP/refund charge. |
| R10 | Grave tide / R | Paid D kill creates 1.5m field for 2s, four P ticks of base 4, max 6 fields, ICD 0.5s. No recursive fields. |
| R11 | Spark Plug / N | Actual Revolver reload or Automatic Rifle vent completion: S arc up to 3 enemies, base 10 + 0.6 Arcane; ICD 0.6s. |
| R12 | Mender's Bell / R | Each 10 actual HP healed: S pulse base 15 + Renewal, 2m radius, ICD 0.8s. No overheal/wave refill, reset counter per wave. |
| R13 | Vengeful Thorn / N | Actual damage taken: retaliate against valid source, base 8 + 1.5 x positive Armor, ICD 0.8s; no self-damage/dodge triggers. |
| R14 | Scrap Capacitor / R | Normal Turret/Scarecrow end or armed Mine explosion: S pulse base 8 + 0.8 Engineering, 2m; once per device, ICD 0.5s; not cleanup, sale, repeat blast or Drone. |

Stationary/moving and crowded/isolated conditions can naturally oppose one another; no blanket mutual exclusion. Hairshirt + Hollow crown deliberately maintains the low-HP bonus relative to original maximum HP. Conditional Armor also works with Iron tithe.

### Ordinary Relics: 10 weapon modifiers

| ID | Name / class | Candidate effect and explicit weapon applicability |
|---|---|---|
| R15 | Forked shot / R | Revolver, Automatic Rifle, Slingshot: extra S shot at 45% base, primary damage -10%; no extra ammunition, extra proc or bounce chain; prefer second target or separate trajectory. |
| R16 | Long thrust / R | Spear, Sniper Rifle, Revolver, Slingshot: one extra line contact at 50% base, S; distinct target life beyond normal contact limit, not duplicate Spear hit. |
| R17 | Choked bore / N | Shotgun spread -35%; Sniper travel bonus accumulates 20% faster, same cap. |
| R18 | Scatter / R | Shotgun +2 pellets, each x0.75; Chain Lightning +1 secondary jump, jumps x0.8; Revolver +2 rounds, damage x0.85; guaranteed crit still on final round. |
| R19 | Oiled action / N | Revolver/Rifle reload/vent -25%; Turret redeploy gap -30%; Mines arm time -25%; Mortar fuse -15%. Fixed floors. |
| R20 | Weighted return / N | Boomerang return damage +40%, return speed -20%; Slingshot +1 bounce, range -15%; Frying Pan normal reflection damage +25%. |
| R21 | Deep roots / R | Turret duration +50%, gap +40%; Hex Totem/Scarecrow duration +25%; existing caps and recovery remain. |
| R22 | Wheelwright / R | Turret duration -30%, gap -50%; Mines placement interval -25%, +1 active mine; Collector Drone fuel cost 5 to 3, capacity +4. Physical pickup fuel only. No automatic exclusion with Deep roots. |
| R23 | Brittle hour / R | Frost Lantern Shatter window +50%, Shatter damage +30%, freeze duration unchanged, once per application; baseline window contract still to be verified. |
| R24 | Anvil chorus / R | Kick collision coefficient 0.5 to 1.0, up to 2 eligible neighboring victims; S, no chain displacement or new control eligibility. |

Explicit weapon whitelist, not a global projectile tag. Preserve independent clocks, normal magazine and device constraints, show applicable weapons before buying; planning for future weapon purchases allowed. Technical fit not yet verified.

### Ordinary Relics: 4 status sources

| ID | Name / class | Candidate effect |
|---|---|---|
| R25 | Brand iron / N | First eligible D contact per action **per target** applies Burn, total base 25% of actual direct HP loss, per-target ICD 0.5s. |
| R26 | Venom gland / N | Eligible D hits add one Poison stack, base 2 per stack per tick; per-target ICD 0.3s shared by hero. |
| R27 | Rending edge / N | First eligible D crit per action per target or valid Kick/Black Hole displacement applies Bleed, per-target ICD 0.5s. |
| R28 | Thurible / R | Paid D kill applies Burn with total base 12 to up to 3 nearest enemies within 3m, hero ICD 0.5s; no recursive triggers. |

### 12 Keystone Relics

| ID | Name | Candidate transformation |
|---|---|---|
| K01 | Ashen covenant | Convert 40% eligible D to bounded accumulating deferred pool delivered over 3s, x1.25 deferred base before Periodic. Inherit original crit once; overflow stays direct, no overwrite or repeat conversion, remaining pool lost on death. |
| K02 | Iron tithe | Armor no longer mitigates damage; each Armor point gives +1.5 Power (negative Armor reduces Power). |
| K03 | Long vigil | Normal attack interval x2, damage x2.3, Area +20%; do not double fixed reload/vent/fuse/control recovery/device duration or proc damage. |
| K04 | Communion | Replace normal family pairs: +3 flat to each represented family and +2 per other represented family (+3/5/7/9). |
| K05 | Vigil of one | For each weapon ID with at least 2 equipped copies (any tier), scale +50% family contribution and +15% D damage by its share of equipped weapons. Preserve normal pairs; singletons no bonus. |
| K06 | Tolling hour | Every 8s synchronized eligible blasts +25% damage, +20% Area. Hex releases only accumulated amount; Black Hole after half pulses, armed Mines, Scarecrow after half duration. Turret/Drone unchanged, Mortar retains normal fuse. No free reset or extra device. |
| K07 | Overflow conduit | Snapshot unspent coins on wave entry; candidate +1 Power per 5 coins, max +35. Revisit after economy design. |
| K08 | Phantom Arsenal | Every 4 completed normal actions charge S echo of another eligible weapon at 60% base; ICD 0.5s, initial whitelist Sword/Fists/Revolver/Rifle/Sniper, no resource/reload bypass or recursive procs. |
| K09 | Overflowing Grail | Charge from allowed excess Renewal x2 and fruit x1, threshold 6, base damage 24, charge gain cap 4/s, ICD 2s. Heal first; no Leech charges, no recursive healing, charge retained until eligible target within current wave. Target priority and storage cap to specify. |
| K10 | Vigil Beacon | One movable beacon, 6m radius: Armor +3 and devices attack 20% more often while hero inside; move beacon to hero after 5s outside, transfer ICD 12s. No new weapon or bypass of device caps. |
| K11 | Sanguine Engine | Renewal ceases normal healing; positive Renewal boosts Leech Rate budget by candidate 5% per point, cap +50%. Eligible P gets half Leech efficiency under same shared hard budget. |
| K12 | Frostbite Resonator | Successful control marks target for +12% incoming damage, 3s, per-life ICD 4s; no stacking or bypass of control immunities. Explicit eligible control-attempt marker for immune bosses is a candidate contract. |

### 4 irreversible vows

| ID | Name | Candidate terms |
|---|---|---|
| B01 | Hollow crown | HP ceiling 50% of original maximum; allowed excess healing gives +2 Power per HP, max +40; 3s before decay at 4/s. No Leech-at-ceiling charge. Incompatible with Overflowing Grail. |
| B02 | Vow of the Glass Eye | Power +35, Reach +20, received healing x0.4. Normal wave-entry refill unaffected; suppressed healing is not overflow. |
| B03 | Vow of the Silent Forge | Lose 2 weapon slots, gain 3 Relic capacity (net +2 after vow). Minimum one weapon slot; no offer to two-slot character. Explicit selection of weapons to sacrifice if needed. Compensation and character details open. |
| B04 | Vow of the Hungry Crowd | Higher enemy pressure for additional paid resources. Illustrative +25% spawn attempts, +20% shard reward, +15% enemy HP and speed; NOT approved tuning, revisit with economy. Spawn attempts are not actual admitted enemies. |

Only one voluntary irreversible vow, occupies one slot, no sale/replacement, full preview and penalty-free refusal. Reserve ideas Relentless March, Iron virgin and Blood for blood are NOT in the approved 82.

## Periodic rules and concluding contracts

- Periodic multiplier: max(0, 1 + Periodic/100). Burn: strongest single renewable effect, 3s, tick 0.5s; stronger replaces, weaker refreshes duration without resetting tick clock. Sustained extreme snapshot is a balance risk to test. Poison: up to 5 stacks, base 2 per stack per tick, common 5s duration refreshed on application, 0.5s tick. Bleed: one effect, 4s, base 4 per meter of actual movement, calculated every 0.5s, candidate cap 2m per tick, legitimate forced displacement counts, teleport/spawn/nav correction does not. No movement = no Bleed damage.
- Different statuses coexist. Sticky Slime keeps its own six ticks and one death transfer, separate from Poison. Ordinary frequent Laser/Turret attacks are not P merely because frequent. Grave tide and Ashen use P. No repeat Power/family/crit multipliers. Brand iron uses actual immediate direct HP loss after conversion, not scheduled future P.
- Default P has no fresh crit or Leech; K11 allows half Leech efficiency for eligible P via the same hero budget. Generated enemy Leech eligibility, exact Rate/Burst formulas and cap remain open. No free overkill healing. Normal Renewal and fruit outside Leech budget. Periodic level-up can appear before having a source but does not count as a guaranteed applicable choice.
- A01: multiply modifiers of the same special timer, then enforce floor.
- A02: secondary effect budgets/ICDs hero-wide unless explicit target/action/device scope.
- A03: no free heal, charge or cooldown reset by buying/selling; no economic arbitrage.
- A04: eligible paid P/S kills grant normal reward once, not direct-only triggers.
- A05: Silent Forge weapon and capacity changes are atomic with preview, or no deal.
- A06: snapshot periodic strength at application; temporary target vulnerability evaluated on delivery.
- Preserve stable identities, independent weapons, existing control immunity, bounded action/life attribution and Android performance. No automatic recursive damage or duplicated death payout. Compatibility, exact damage pipeline, save migration and final tuning need technical review and owner approval.

## Current consultation scope: 0.8.4 Shop, Rarity & Economy

Treat the 0.8.1 audit as the implemented historical baseline, the 0.8.2 report as historical brainstorming, and this document as current provisional owner design decisions. Preserve all 82 concepts for analysis, but inclusion in implementation remains a later decision. Independently propose the economic architecture, shop composition, refresh/lock, rarity, weighting and Luck, Harvest, price and refund models, Relic capacity and access, Keystone and vow opportunities, early/late progression, unlock eligibility and dilution. Do not treat any proposed 0.8.4 store layout, reward schedule, sale percentage, price formula or permanent currency as approved. Do not redesign characters or later 0.10/1.0 stages. No code, repository writes, Unity changes or implementation. The owner makes final decisions; external models advise, not implement.
