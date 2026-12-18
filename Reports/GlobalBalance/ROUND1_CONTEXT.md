# The Last Vigil — independent balance consultation, Round 1
Snapshot: accepted 0.9.5, 2026-12-18. Common reviewer packet. **Do not implement. No 0.10 option has been approved.** Read the companion prompt, this packet and optional CSVs. This is a documentation-only editorial export of the owner's project; no code, local environment details, private links, saves or raw logs. The design team has not supplied its preferred future design. The task is independent. The baseline is the same for every reviewer.

## 1. Goal and current rules
The owner's direction: deep builds, rewarding repeated farming, rare/valuable rewards over the longer product horizon, and build strategy over twitch movement skill. No manual attack or aiming. Intra-run growth is the subject of 0.10; persistent metaprogression and long-horizon rarity are separate future 1.0. Preserve established technical contracts unless explicitly proposing a separately approved redesign. Current game is a technical Windows functional alpha, not yet fun/balance/release certified.

## Game loop and catalog
Unity 3D movement-only arena roguelite, Android primary, Windows development, Web secondary. Independent automatic weapon attacks, passive Dodge, no active attack button. Twenty timed campaign waves, optional Endless. Player moves to survive, position weapons and collect resources; successful waves lead to reward choices, level upgrades and a market. 25 active weapons, four families (Melee, Ranged, Elemental/Arcane, Engineering), tiers I–IV, duplicates allowed. Ordinary capacity six, Penitent two and Revenant eight. All weapons remain market eligible. Family pair bonuses, independently timed attacks and specific reload, fuse, device, control and fuel clocks.

20 main characteristics: Vitality, Renewal, Leech, Armor, Dodge, Pace, Power, Melee, Ranged, Arcane, Engineering, Attack speed, Critical chance, Critical damage, Reach, Area, Periodic damage, Luck, Harvest, Magnet. Discount and Fruit healing are specialized properties. The active catalog comprises 38 stackable Items, 28 ordinary Relics, 12 Keystones, four Vows (82 entries). Items have individual caps, fixed rarity C/U/R, no tiers. Relics are unique; ordinary one slot, Keystone two, Vow one; base capacity five. At most one irreversible voluntary Vow. Silent Forge adds three relic slots and removes two weapon slots, not available to Penitent. Other weapons/relics/items are sellable under legal capacity, paid-basis and last-weapon constraints.

## Implemented economy and quality (approved provisional tuning)
- The current baseline starts with one permitted tier-I weapon, zero wallet, XP, bank; Revenant starts with two free copies. Ordinary paid kills one physical shard, designated champions 12; generated enemies unpaid. Physical pickup yields coin + XP; each physical unit redeems at most one bank unit for additional coin + XP. Drone fuel and Tidal Coin count physical units only.
- On successful clear: bank champion units first then floor(75% of newly missed ordinary units), within cap 300; previous bank remains. Stipend = 12 + 3 × (min(wave,20) − 1). Harvest = nonnegative entry value, coins only. No clear payout after death/abort. XP threshold 6 + 6L + floor(L²/6); four same-quality level-up choices when available with at least one positively useful choice when possible.
- Five regular market positions: Development weapon (50% full pool, 30% distinct equipped IDs, 20% represented families), Discovery weapon (full pool), three Items with mild affinity. Free indefinite locks; reroll replaces unlocked positions including gaps for escalating cost, reset next market. Accepted price is 4+floor(min(w,20)/2)+r*(3+floor(min(w,20)/4)), where r counts prior successful refreshes; no Discount. Offers retain tier/rarity and frozen base prices, current discount at confirmation. Merge two equal IDs and tiers below IV; paid basis sums actual payments. Sale floor(40% paid basis); free weapon/reward has zero basis. Tier-I weapon base prices 14–20, tier factors 1/1.8/2.7/4, growth 3% per cleared wave through 20; discount cap 40%. All balance values provisional.
- Weapon quality base weights by cleared-wave bands 1–2: 100/0/0/0; 3–4: 85/15/0/0; 5–8: 70/25/5/0; 9–14: 54/32/12/2; 15–19: 40/38/18/4; 20+: 30/40/23/7. Luck changes eligible quality odds, not tier gates, level-up quality, guaranteed milestones or income. Items have separate odds.
- Wave 3 only: free choice up to 3 ordinary Relics. Paid elite kill + survival at waves 5/10/15 per 20-wave block: 1 Keystone + 2 ordinary (legal fallback). Boss trophy at multiples of 20 if continuing. Optional Vows at 6/11/16 per block until accepted; separate paid ordinary Relic at 7/13/18. Physical crates 85% Supply (one Item or salvage), 15% Reliquary (up to two ordinary Relics or salvage). Refusal of milestone/vow gives no payout. 
- Damage types direct (D), secondary (S), periodic (P). Ordinary D can crit/Leech; S/P do not gain new crit or normal Leech; S/P kills may pay with proper life ownership; Sanguine Engine permits half-efficiency P Leech. Leech is budgeted by actual HP removed; no overkill, generated-life or recursive proc rewards. Burn, Poison, Bleed distinct; Sticky Slime and other intrinsic periodic effects are not automatically named statuses. Status offensive strength snapshots; defense applied once at delivery. Reach and Area affect applicable geometry, not all clocks or projectile count.
- Save V2 preserves exact checkpoint, locked offers, pending rewards, RNG, paid basis and retry/terminal state across process/browser restart; legacy v1 is isolated. 0.9 approved active-run incompatibility policy preserves committed meta-progression/settings. Not a request to change storage.

Current calling starter table (D09 supersedes all historical starter references):
| ID | Calling | Gifts | Innate in brief | Slots | Unlock (best cleared) | Tier I choices |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | Gatekeeper | +6 Vitality; +3 Armor | Bastion: one charge; recharge 5s within 3m | 6 | 0 | Falchion / Maul / Frying Pan |
| 1 | Poacher | +8 Pace; +5 Reach | Marked Prey: 1 target takes +35% player damage; acquire 8m/retain 10m | 6 | 0 | Pike / Automatic Rifle / Revolver |
| 2 | Arcanist | +3 Arcane; +10 Periodic Damage | Resonance: alternate Burn/Poison; reaction on different named status | 6 | 1 | Laser / Chain Lightning / Frost Lantern |
| 3 | Artificer | +4 Engineering; +5 Area | Network: move 5m to place node; crossing line marks +20% damage for 3s | 6 | 2 | Turret / Mines / Mortar |
| 4 | Blood Knight | +8 Leech; +4 Vitality | Blood Recovery: every 6 actual restored HP spends reserve for +30% intrinsic weapon damage 4s | 6 | 3 | Fists / Orbit Blades / Falchion |
| 5 | Grave Robber | +10 Luck; +3 Harvest | Treasure Hunter: excavate cache and survive for one free market refresh | 6 | 6 | Slingshot / Shotgun / Boomerang |
| 6 | Penitent | none | Tier multipliers 1.8/2.1/2.4/2.7; IV per-copy rank N: 2.7(1+0.3√N), next base cost 60+30N | 2 | 10 | Maul / Sniper Rifle / Laser |
| 7 | Revenant | none | Two free identical starters; intrinsic damage ×0.78, independent clocks | 8 | 15 | Automatic Rifle / Chain Lightning / Sticky Slime |
| 8 | Wanderer | +8 Vitality; +10 Power | No innate | 6 | 0 | Falchion / Revolver / Laser |

All base relic capacities 5. All 25 weapons market-eligible. Market-only IDs 6,20,23,24,25,28; retired IDs 0,2,4,5 reserved. Do not confuse internal IDs with older roster numbering.

## 2. Current numerical tuning (source-checked selected values)
The tables below were transcribed from the accepted catalog and combat/shop formulas. They supersede older candidate numbers in appendices. Base values are not realized DPS: geometry, per-copy/fixed clocks, target availability, ammunition, control, periodic ticks and actual-loss limits matter. Formula tables cover core quantities, not every conditional relic path.

### 25 active weapons
| ID | Weapon | Family | Base damage | Interval s | Range m | Family coefficient | Tier I base price | Card effect |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Falchion | Melee | 14 | .62 | 3.35 | 1 | 14 | Outer edge +50% |
| 3 | Pike | Melee | 18 | .73 | 4.7 | 1.25 | 16 | +20% per prior hit, up to 2x |
| 6 | Hex Totem | Arcane | 10 | 2 | 8 | 1 | 16 | Stores 15% of direct damage for 1.5s, max 3x blast |
| 7 | Maul | Melee | 24 | 1.05 | 3.7 | 1.5 | 19 | Stand 1s for +50% |
| 8 | Fists | Melee | 6 | .28 | 2.1 | .5 | 14 | Every 3rd hit uppercuts for 2x |
| 9 | Revolver | Ranged | 11 | .26 | 10 | .8 | 17 | 6th shot crits, fixed 1.35s reload |
| 10 | Shotgun | Ranged | 5 | 1.05 | 6 | .35 | 17 | 5 overlapping pellets |
| 11 | Automatic Rifle | Ranged | 6 | .32 | 10 | .45 | 18 | Speeds up, fixed 1.6s vent after 12 shots |
| 12 | Sniper Rifle | Ranged | 22 | 1.2 | 15 | 1.5 | 20 | +5% per metre, up to +60% |
| 13 | Boomerang | Ranged | 12 | 1.1 | 8 | 1 | 17 | Hits out and back |
| 14 | Slingshot | Ranged | 12 | .6 | 9 | 1 | 15 | +35% per bounce, up to 2 |
| 15 | Mortar | Ranged | 28 | 1.4 | 12 | 1.4 | 20 | Marked blast after 0.8s |
| 16 | Chain Lightning | Arcane | 10 | .85 | 8 | 1 | 18 | Jumps to 3 nearby enemies |
| 17 | Laser | Arcane | 6 | .24 | 8 | .6 | 18 | Focus adds 10% up to +80% |
| 18 | Frost Lantern | Arcane | 10 | .7 | 5 | 1 | 17 | 3 hits in 3s freeze. Lantern hit within 0.5s (elite 0.25s) shatters |
| 19 | Sticky Slime | Arcane | 7 | .5 | 7 | .5 | 16 | 6 ticks, transfers once |
| 20 | Black Hole | Arcane | 12 | 2 | 8 | 1 | 20 | Pulls for 1s then collapses |
| 21 | Turret | Engineering | 10 | .55 | 7 | 1 | 18 | Fires from a fixed base for 6s |
| 22 | Mines | Engineering | 18 | 1 | 2 | 1 | 16 | Move 2 m to lay a mine, max 3 |
| 23 | Collector Drone | Engineering | 15 | .5 | 8 | 1 | 16 | 5 picked shards per shot, max 2 |
| 24 | Scarecrow | Engineering | 12 | 5 | 5 | 1 | 18 | Lures 6 for 2s then bursts |
| 25 | Kick | Melee | 15 | .85 | 2.6 | 1 | 15 | Kicked foes hit one other for 50% |
| 26 | Orbit Blades | Melee | 8 | .45 | 2.2 | 1 | 18 | One circling blade hits on contact |
| 27 | Frying Pan | Melee | 14 | .8 | 3 | 1 | 17 | Wide swing returns one shot |
| 28 | Snowball | Ranged | 10 | .65 | 8 | 1 | 16 | +10% size and damage per own kill, max +50% per wave |

Damage strength before crit and target defense: (base damage × tier factor + raw family stat × family coefficient × applicable family modifier) × effective Power multiplier × applicable local/direct modifiers × calling intrinsic multiplier. Tier factors 1/1.55/2.10/2.65. Power effective lower bound −85; multiplier (100+effective Power)/100. Ordinary interval = max(0.05, base interval × local/conditional interval factors / attack-speed factor); attack-speed factor max(25,100+min(raw AttackSpeed,150)+4(tier−1))/100. Fixed clocks are not generally scaled. Crit chance clamp(raw+4,0,75)%; multiplier max(100,200+raw Critical Damage)/100 (equivalently Critical Damage effective floor −100); S/P do not gain new crit. Actual positive loss capped by remaining HP, nearest ties-to-even rounding for D/S; named P fractions handled separately. Hostile armor defense uses a context-dependent basis (arena 50, otherwise 100), with protection and vulnerability; hero Armor factor 25/max(12,25+effective Armor), unless Iron Tithe. Direct/secondary/periodic attribution and actual-loss rules in appendices.
Reach effective −50…+60; Melee geometry factor 1+Reach/200, other range 1+Reach/100; dimension clamp factors .25…2. Maul and Mines range use Area instead; Area effective −50…+100, factor 1+Area/100 with applicable K03 ×1.2 and geometry clamp .25…3. Mines still require 2m real travel. Orbit: 2.2m tip at base, one turn/s, .28m base contact radius scaled by Area, .96m inward span, three swept tip/middle/heel traces, life clock .45s base. Positive Reach can reopen gap. Other delivery details are in Appendix C.
Health = max(1,25+level+raw Vitality); Renewal = max(0,raw)×.1 HP/s; Leech 0…100 subject to shared actual-heal budget; Dodge 0…45%; Pace =6.25×(1+clamp(raw,−50,60)/100) m/s; Magnet =2.35×(1+clamp(raw,−50,200)/100) m; Fruit healing max(0,6+raw); Discount 0…40%. Periodic Damage effective floor −100, multiplier (100+effective)/100. Raw stat points retained even when effective values cap. Level-up base increments: Vitality4 Renewal2 Leech3 Power6 Melee/Ranged/Arcane2 Engineering3 Attack Speed7 Crit Chance4 Crit Damage15 Reach10 Area10 Periodic Damage15 Armor2 Dodge4 Pace5 Luck6 Harvest5 Magnet15; quality multiplies base step. Family pair and conditional bonuses follow approved catalog rules. No hidden active-run serialization.

### Campaign schedule and enemy baseline
| Wave | Duration s | Archetype |
| --- | --- | --- |
| 1 | 20 | Standard |
| 2 | 25 | Standard |
| 3 | 30 | Standard |
| 4 | 30 | Crossfire |
| 5 | 35 | Elite Hunt |
| 6 | 35 | Stampede |
| 7 | 40 | Standard |
| 8 | 40 | Horde |
| 9 | 45 | Siege |
| 10 | 45 | Elite Hunt |
| 11 | 45 | Hazard Field |
| 12 | 50 | Crossfire |
| 13 | 50 | Horde |
| 14 | 50 | Encirclement |
| 15 | 55 | Elite Hunt |
| 16 | 55 | Stampede |
| 17 | 55 | Siege |
| 18 | 60 | Horde |
| 19 | 60 | Tidal Surge |
| 20 | 75 | Boss Encounter |

Total scheduled combat duration 900 s, before intermissions or early boss finish. Endless 75s/wave. Normal rate R=(1.65+.265w)(1+.055d)/s, Horde 1.65R, authored batches override. Body cap maximum32 (per-wave lower caps). See Appendix D for exact special selection, rates/caps and 20 ordinary / 6 elite / 3 boss descriptions. Enemy HP baseline ordinary H=7+2.35w+.16w², elite E=85w, boss B=10500, ×(1+.14d)×1.13^max(0,w−20), with roster multipliers and rounding. Safety/admission can veto offers, generated enemies occupy capacity but do not pay.
Market base quote = ceil(base price × tier factor × (97+3 min(20,w))/100), with tier factors 1/1.8/2.7/4. Payment ceil(quote×(100−clamped Discount)/100). Refund floor(.4 actual paid basis). Refresh cost 4+floor(min(20,w)/2)+prior refresh count×(3+floor(min(20,w)/4)). Luck response q=luck/(100+abs(luck)); weapon tier II/III/IV weights multiply 1+.25q / 1+.5q / 1+.75q; Item U/R multiply 1+.5q / 1+.75q; eligible masks renormalize; upgrade quality unaffected. Base Item C/U/R weights W1–4 75/22/3, W5–9 65/29/6, W10–14 55/34/11, W15–18 45/39/16, W19+ 40/40/20. Level quality I–IV W1–4 90/10/0/0, W5–8 70/25/5/0, W9–14 50/35/13/2, W15–19 35/40/20/5, W20+ 25/40/25/10.

### 38 current Items (source values, base price)
| ID | Name | Rarity | Copy cap | Price | Per-copy contribution |
| --- | --- | --- | --- | --- | --- |
| I00 | Iron rosary | Uncommon | 4 | 20 | Armor,3; Pace,-3 |
| I01 | Blood vial | Uncommon | 4 | 20 | Leech,3; Renewal,-1 |
| I02 | Briar crown | Uncommon | 4 | 22 | Vitality,8; Power,-4 |
| I03 | Tallow candle | Common | 5 | 12 | Renewal,2 |
| I04 | Whetstone | Common | 6 | 13 | Melee,3 |
| I05 | Hawk feather | Uncommon | 4 | 20 | Ranged,3; Reach,5 |
| I06 | Cinder salt | Common | 6 | 13 | Arcane,3 |
| I07 | Bellows | Common | 5 | 14 | Engineering,4 |
| I08 | Blackthorn | Uncommon | 4 | 22 | Power,10; Vitality,-4 |
| I09 | Windlass | Uncommon | 4 | 22 | AttackSpeed,10; Power,-4 |
| I10 | Silver nail | Common | 6 | 14 | CriticalChance,5 |
| I11 | Pilgrim boots | Common | 4 | 14 | Pace,7 |
| I12 | Mourning veil | Uncommon | 4 | 22 | Dodge,6; Armor,-2 |
| I13 | Ashen sickle | Uncommon | 5 | 20 | Harvest,6; Power,-3 |
| I14 | Raven eye | Common | 5 | 14 | Luck,9 |
| I15 | Lodestone | Common | 3 | 12 | Magnet,25 |
| I16 | Mercantile seal | Rare | 1 | 40 | Discount,10 |
| I17 | Herbal pouch | Uncommon | 3 | 18 | FruitHealing,3; Luck,4 |
| I18 | Glass lens | Uncommon | 3 | 20 | Reach,15; Area,-8 |
| I19 | Chain glove | Uncommon | 3 | 22 | Melee,4; Armor,2; AttackSpeed,-5 |
| I20 | Cracked prism | Rare | 3 | 32 | Arcane,4; Engineering,4; Armor,-2 |
| I21 | Hunter's oath | Rare | 2 | 38 | Ranged,3; CriticalChance,4; CriticalDamage,15; Vitality,-4 |
| I22 | Chapel bell | Uncommon | 2 | 26 | Harvest,8; Renewal,2; Pace,-5 |
| I23 | Wolf mantle | Rare | 2 | 34 | Pace,8; AttackSpeed,6; Armor,-3 |
| I24 | Fletching kit | Common | 6 | 13 | Ranged,3 |
| I25 | Ossuary charm | Common | 5 | 14 | Vitality,6 |
| I26 | Iron sole | Common | 5 | 14 | Armor,2 |
| I27 | Taut cord | Common | 5 | 16 | AttackSpeed,7 |
| I28 | Sun medal | Uncommon | 4 | 20 | Power,6 |
| I29 | Grave iron | Common | 4 | 16 | CriticalDamage,20 |
| I30 | Executioner's edge | Rare | 3 | 35 | CriticalDamage,35; CriticalChance,-5 |
| I31 | War drum | Common | 4 | 15 | Area,10 |
| I32 | Vigil lamp | Uncommon | 3 | 22 | Area,15; Reach,-8 |
| I33 | Tourniquet | Rare | 2 | 30 | Renewal,-2; +20% base sustained Leech budget/copy (separate conditional rule) |
| I34 | Grave ash | Common | 5 | 15 | PeriodicDamage,15 |
| I35 | Coin satchel | Common | 5 | 14 | Harvest,4 |
| I36 | Censer chain | Uncommon | 3 | 22 | Melee,3; Arcane,3; Vitality,-3 |
| I37 | Surveyor's chain | Uncommon | 3 | 22 | Ranged,3; Engineering,3; Vitality,-3 |

For 28 ordinary Relics, 12 Keystones, 4 Vows and their conditional rules see Appendix B. Their older design table explicitly labels coefficients provisional; do not infer every conditional runtime detail is re-audited here. Price base list for ordinary R01–R28: 42,48,50,44,45,50,55,45,55,50,48,52,46,50,58,52,46,60,55,48,56,65,56,50,54,58,52,60 (same wave price growth). K/B reward rules differ. Final 0.9 technical acceptance did not retune.

## 3. Observed evidence (not a balance certificate)
Full 999/999, 360 EditMode / 639 PlayMode; 27 structural openings, 25 weapons, 82 catalog entries covered. 23 isolated stock Windows processes; preserved save fingerprints. Windows only. Owner on prior build survived seven waves using Orbit Blades only, by avoiding enemies; close enemies could hit from inside old orbit. Corrected close-range recheck positive but qualitative. No verified human seed/build or wave-by-wave figures; 43 formal human rows deferred. All 43 matrix scenarios attempted on both revisions B before and A after Orbit correction. 176 valid attempts, 435 wave rows, 52 defeats (29/88 before, 23/88 after), six invalid setup attempts excluded and disclosed. 131 first-series W2+ damage rows NA due to observer lifecycle, multi-wave cases repeated. No silent retries. Same seeds do not ensure identical frame timing, trajectories, or later purchase choices. Normal-speed rendered Windows diagnostic runs; C reads nearest target and moves to preferred distance and useful pickup, E rotates evasive vector ignoring targets/drops; both automatically attack, E collects incidentally. C prefers same weapon or ordinary item if affordable, no manual merges/rerolls, not an intelligent human strategy. All final outcomes retained. H14/R05/R13 use Orbit only for the initial weapon choices, later legal matching copies/items; long Orbit-only combat and evasion controls extend to W7. Data CSVs are sanitized projections of the published records, not raw telemetry; NA remains missing.

### Primary paired summary
| Metric | B before | A after |
|---|---:|---:|
| 43 W1 markets (H first/R repeat) | 37/43 | 37/43 |
| 43 W1 paid kills | 1317 | 1321 |
| Combat seconds | 830.624 | 831.390 |
| Actual incoming HP loss | 425 | 396 |
| Picked shard units | 1087 | 1035 |
| R repeat third markets | 6/16 | 7/16 |
| H14 paid kills | 7 | 31 |
| H14 actual damage dealt | 110 | 318 |
| H14 incoming HP | 36 | 16 |
| H14 time within .98m | 3.743 s | 1.222 s |
| H14 market wallet | defeat | 43 |
| S14 fixed-step kills/wallet | 1 / 12 | 2 / 13 |

| Case | Seed | Calling / starter | B first | A first |
| --- | --- | --- | --- | --- |
| H01 | 32001 | Gatekeeper / Falchion | MARKET 1; 34 kills; 44 coins; HP 34 | MARKET 1; 34 kills; 42 coins; HP 33 |
| H02 | 32002 | Gatekeeper / Maul | MARKET 1; 33 kills; 44 coins; HP 34 | MARKET 1; 34 kills; 43 coins; HP 34 |
| H03 | 32003 | Gatekeeper / Frying Pan | MARKET 1; 33 kills; 43 coins; HP 32 | MARKET 1; 33 kills; 43 coins; HP 28 |
| H04 | 32004 | Poacher / Pike | MARKET 1; 31 kills; 42 coins; HP 23 | MARKET 1; 32 kills; 44 coins; HP 27 |
| H05 | 32005 | Poacher / Automatic Rifle | MARKET 1; 30 kills; 37 coins; HP 19 | MARKET 1; 29 kills; 38 coins; HP 15 |
| H06 | 32006 | Poacher / Revolver | MARKET 1; 36 kills; 32 coins; HP 27 | MARKET 1; 36 kills; 41 coins; HP 27 |
| H07 | 32007 | Arcanist / Laser | MARKET 1; 37 kills; 22 coins; HP 26 | MARKET 1; 37 kills; 22 coins; HP 26 |
| H08 | 32008 | Arcanist / Chain Lightning | MARKET 1; 36 kills; 43 coins; HP 26 | MARKET 1; 35 kills; 39 coins; HP 26 |
| H09 | 32009 | Arcanist / Frost Lantern | MARKET 1; 35 kills; 51 coins; HP 27 | MARKET 1; 34 kills; 48 coins; HP 23 |
| H10 | 32010 | Artificer / Turret | MARKET 1; 30 kills; 37 coins; HP 6 | MARKET 1; 25 kills; 30 coins; HP 20 |
| H11 | 32011 | Artificer / Mines | DEFEAT W1; 23 kills; no market; HP 0 | DEFEAT W1; 25 kills; no market; HP 0 |
| H12 | 32012 | Artificer / Mortar | MARKET 1; 35 kills; 45 coins; HP 21 | MARKET 1; 33 kills; 45 coins; HP 17 |
| H13 | 32013 | Blood Knight / Fists | MARKET 1; 33 kills; 50 coins; HP 32 | MARKET 1; 33 kills; 49 coins; HP 30 |
| H14 | 32014 | Blood Knight / Orbit Blades | DEFEAT W1; 7 kills; no market; HP 0 | MARKET 1; 31 kills; 43 coins; HP 31 |
| H15 | 32015 | Blood Knight / Falchion | MARKET 1; 32 kills; 44 coins; HP 32 | MARKET 1; 34 kills; 46 coins; HP 32 |
| H16 | 32016 | Grave Robber / Slingshot | MARKET 1; 33 kills; 41 coins; HP 18 | MARKET 1; 32 kills; 41 coins; HP 22 |
| H17 | 32017 | Grave Robber / Shotgun | MARKET 1; 19 kills; 34 coins; HP 18 | MARKET 1; 20 kills; 32 coins; HP 18 |
| H18 | 32018 | Grave Robber / Boomerang | MARKET 1; 30 kills; 39 coins; HP 16 | MARKET 1; 26 kills; 37 coins; HP 12 |
| H19 | 32019 | Penitent / Maul | MARKET 1; 33 kills; 44 coins; HP 23 | MARKET 1; 31 kills; 43 coins; HP 23 |
| H20 | 32020 | Penitent / Sniper Rifle | MARKET 1; 17 kills; 29 coins; HP 6 | DEFEAT W1; 9 kills; no market; HP 0 |
| H21 | 32021 | Penitent / Laser | MARKET 1; 37 kills; 33 coins; HP 27 | MARKET 1; 38 kills; 31 coins; HP 27 |
| H22 | 32022 | Revenant / Automatic Rifle | MARKET 1; 38 kills; 30 coins; HP 26 | MARKET 1; 39 kills; 14 coins; HP 26 |
| H23 | 32023 | Revenant / Chain Lightning | MARKET 1; 35 kills; 37 coins; HP 26 | MARKET 1; 34 kills; 30 coins; HP 26 |
| H24 | 32024 | Revenant / Sticky Slime | MARKET 1; 36 kills; 37 coins; HP 27 | MARKET 1; 34 kills; 37 coins; HP 27 |
| H25 | 32025 | Wanderer / Falchion | MARKET 1; 33 kills; 58 coins; HP 35 | MARKET 1; 34 kills; 43 coins; HP 36 |
| H26 | 32026 | Wanderer / Revolver | MARKET 1; 37 kills; 19 coins; HP 34 | MARKET 1; 37 kills; 19 coins; HP 34 |
| H27 | 32027 | Wanderer / Laser | MARKET 1; 35 kills; 33 coins; HP 35 | MARKET 1; 35 kills; 29 coins; HP 30 |

| Case | Seed | Calling / starter | B repeat | A repeat |
| --- | --- | --- | --- | --- |
| R01 | 32028 | Gatekeeper / Maul | MARKET 3; 150 kills; 156 coins; HP 45 | MARKET 3; 147 kills; 151 coins; HP 41 |
| R02 | 32029 | Arcanist / Frost Lantern | DEFEAT W2; 49 kills; no market; HP 0 | DEFEAT W2; 47 kills; no market; HP 0 |
| R03 | 32030 | Artificer / Mines | DEFEAT W1; 26 kills; no market; HP 0 | DEFEAT W1; 27 kills; no market; HP 0 |
| R04 | 32031 | Artificer / Mortar | DEFEAT W3; 115 kills; no market; HP 0 | DEFEAT W3; 115 kills; no market; HP 0 |
| R05 | 32032 | Blood Knight / Orbit Blades | DEFEAT W3; 76 kills; no market; HP 0 | MARKET 3; 135 kills; 134 coins; HP 35 |
| R06 | 32033 | Penitent / Sniper Rifle | DEFEAT W1; 10 kills; no market; HP 0 | DEFEAT W1; 16 kills; no market; HP 0 |
| R07 | 32034 | Revenant / Chain Lightning | MARKET 3; 151 kills; 144 coins; HP 31 | MARKET 3; 150 kills; 133 coins; HP 30 |
| R08 | 32035 | Revenant / Sticky Slime | MARKET 3; 151 kills; 111 coins; HP 30 | MARKET 3; 155 kills; 103 coins; HP 30 |
| R09 | 32036 | Gatekeeper / Maul | MARKET 3; 147 kills; 166 coins; HP 32 | MARKET 3; 147 kills; 165 coins; HP 37 |
| R10 | 32037 | Arcanist / Frost Lantern | MARKET 3; 150 kills; 148 coins; HP 15 | MARKET 3; 151 kills; 147 coins; HP 25 |
| R11 | 32038 | Artificer / Mines | DEFEAT W2; 43 kills; no market; HP 0 | DEFEAT W1; 25 kills; no market; HP 0 |
| R12 | 32039 | Artificer / Mortar | DEFEAT W2; 63 kills; no market; HP 0 | DEFEAT W2; 63 kills; no market; HP 0 |
| R13 | 32040 | Blood Knight / Orbit Blades | DEFEAT W1; 15 kills; no market; HP 0 | DEFEAT W1; 11 kills; no market; HP 0 |
| R14 | 32041 | Penitent / Sniper Rifle | DEFEAT W1; 17 kills; no market; HP 0 | DEFEAT W3; 84 kills; no market; HP 0 |
| R15 | 32042 | Revenant / Chain Lightning | MARKET 3; 152 kills; 162 coins; HP 26 | MARKET 3; 153 kills; 169 coins; HP 16 |
| R16 | 32043 | Revenant / Sticky Slime | DEFEAT W2; 58 kills; no market; HP 0 | DEFEAT W2; 55 kills; no market; HP 0 |

| Wave | Mean empty s C B→A | Mean empty s E B→A | A C admitted/paid | A E admitted/paid | A C/E mean live |
| --- | --- | --- | --- | --- | --- |
| 4 | 22.49→22.57 | 3.35→3.34 | 58/56 | 77/76 | .33/1.84 |
| 5 | 18.87→18.87 | 9.97→9.98 | 22/22 | 32/30 | .60/.99 |
| 6 | 26.06→26.92 | 24.97→24.96 | 40/40 | 96/96 | .38/.43 |
| 7 | .23→.23 | .23→.15 | 268/244 | 384/302 | 7.53/16.84 |
| 8 | .03→.03 | .03→.02 | 498/471 | 606/518 | 13.80/26.43 |

Only completed repeated P/E pressure-control windows; different cohorts/loadouts by later waves, not population-wide estimates. A P2 example W4 27 admitted/27 paid/22.60s empty; W5 12 admitted/12 paid/15.95s empty; W6 20 admitted/20 paid/27.37s empty, 16 nominal lane-veto slots. W8 249 admitted/229 paid; E1 98 cap denials, 151 admitted, 120 paid. Existing rule timings, lane vetoes and clear speed explain sparse windows; no unintended spawn defect established. Previous isolated W5 +3s experiment rejected: reduced longest gaps 40.9/43.5%, worsened access/pickups, exceeded income tolerance and failed two of 13 Focused tests. Do not treat this as proof that any duration change fails.
Orbit controlled base touching: 0/36 B, 0/36 with .64m extension, 36/36 with .96m. At Reach+50/Area+30 touching still 0/36, .97m 0/36, 1.25m 36/36. A R05 repeat reached market 3, R13 repeat died W1 (first A reached M3). Both A long C attempts died W4. Evasion reached W7 before and after, often poor collection. A long W4 example with four blades: 6 admissions, 18 nominal lane-veto slots, 5 paid, 0.28s within slot range, 1,564 blocked of 16,044 traces; six hits 35 HP, zero close-classified. Terrain/routing/ranged pressure matter.
Mines H11 and two R starts died W1 under C on A, all three corresponding E controls reached market. Mortar R repeats died W2/W3. Sniper H20 C died on A with 9 paid, E reached market with 17; isolated H20 repeat reversed outcome (B died/A survived). Arcanist reactions need surviving status targets, often missing on low-HP W1; R10 A observed actual innate secondary events in W2/3. Gatekeeper refill observed in H01/H03; all three Grave Robber C starts excavated, state-guided cache approach not proof of unaided discovery. Natural IV+ affordability, actual comprehension, UX under pressure, full natural campaign and higher-difficulty balance unproven.

Performance guardrails: ordinary instrumented eight-Orbit W22 staged 75s, 720p/60 cap, mean live 31.23, 178 D hits, 20 kills, 59.851 FPS, p99 17.4046ms, max30.8869ms, zero sampled active residue; low turnover and capped timing limit inference. Editor eight-copy local loop 28.23→110.08µs/step, not whole-player measurement. Development allocation positive/negative controls 4128B/0B; ordinary frame recorder invalid, thread positive control failed, ordinary allocation bytes BLOCKED. Missing GPU/render counters, prior stalls, shutdown residuals, limited workload. No proven headroom or mobile performance. Do not silently raise cap or assume leak freedom.

## 4. How to read the appendices
A is approved Character Identity design. B is approved 0.8 design with initial catalog/tuning and older candidate wording; current numeric tables above take precedence. C is historical weapon-specific mechanics plus accepted Orbit update; the old shared rules and starter distribution do not govern current 0.9.5. D is approved enemy and wave design; treat tuning as baseline/provisional. References inside these public documents may point to historical or non-exported sources; all necessary text for consultation is included below. No need to browse repository. Some detailed conditional numerical effects are documented rather than freshly checked against every runtime path. Identify conflicts instead of inventing a resolution. The common packet contains no proposed 0.10 pressure model or recommended numeric tuning.

---

# Appendix A — Character Identity (R12 design, inherited contracts)
## C01–C11 — philosophy

| ID | Rule |
|---|---|
| C01 | Nine release callings: eight specialized identities and Wanderer. |
| C02 | Passive rules and automatic triggers only; movement-only controls, independent automatic weapon attacks and existing passive Dodge. |
| C03 | Specialized callings differ through mechanics, not merely stats. Wanderer deliberately has only a starting stat profile and unrestricted build freedom. |
| C04 | Each specialized calling has a distinct benefit creating a playstyle or build direction. Costs/limitations require design or balance justification; no artificial penalties for symmetry. Wanderer needs no unique benefit beyond its starting profile. |
| C05 | All 25 weapons and four families remain available; genuinely incompatible Vows may be prohibited. |
| C06 | Three thematic starter choices each; actual opening viability takes priority over catalog coverage. |
| C07 | Weak archetypes may be renamed/rebuilt without changing stable IDs. |
| C08 | Identity remains strategically meaningful in campaign and Endless. Fixed, bounded and unbounded effects are allowed; infinite innate numerical scaling is not mandatory. Significant benefits and costs must not unintentionally disappear. Validate Wanderer's viability as well. |
| C09 | Incompatible active runs safely return to hub/new-run flow; preserve verified meta-progression/settings. |
| C10 | Each specialist has one central rule understandable in two or three short mobile-card lines. Extra resources/effects/subsystems require demonstrable or testable gameplay value; favor simpler implementation at equal value and depth through existing systems. Details may be expanded separately. Wanderer is exempt from an innate rule. |
| C11 | Arcanist replaces display name Pyromancer; stable calling ID 2 unchanged. |

Keep 20 main stats, two specialized properties, 25 weapons and 82 catalog entries. Maintain meaningful shops, separate innate identity from Keystone direction and voluntary Vows, use bounded readable feedback, and avoid new active controls, generalized speculative subsystems, production art or global balance in 0.9.

## D01 — Gatekeeper / Pure Bastion (R02)

Card: Start each wave with a shield that fully absorbs one hostile hit. Recharge it by spending 5 seconds near enemies.

One charge maximum, full on wave entry; recharge accumulates combat time while at least one valid living enemy is within inclusive planar 3 m, pauses (does not reset) outside. Fixed 5 s; neither Armor nor Speed changes it. On absorption start shared 0.75 s immunity, no HP loss, no Dodge event or retaliation requiring actual damage. Ordinary Dodge precedes shield, existing immunity rejects before either. No damage penalty, no Iron Tithe exception. See SC02.

## D02 — Poacher / Marked Prey (R03)

Card: Mark the nearest enemy; it takes 35% more damage from you. The mark stays until it dies or leaves hunting range.

One live target identity. When unmarked select nearest eligible living enemy within inclusive planar 8 m, stable existing target order for ties. Retain even when another enemy becomes nearer; remove on death/despawn/life reuse or distance >10 m; reacquire under 8 m rule. Reset at wave boundaries. Player-owned D/S/P ×1.35 at delivery vulnerability, exactly once; boss/elite follow same rule. No targeting override, off-mark penalty, kill buff, boss HP threshold or new kill attribution. SC03.

## D03 — Arcanist / Pure Resonance (R04)

Card: Weapon hits alternate innate Burn and Poison. Applying an innate status to a foe with another named status causes a magical blast without consuming either.

Hero-wide combat ICD 0.8 s, starts with Burn each wave; alternate on successful innate application/refresh. Own intrinsic weapon D/S/P with actual positive loss on surviving eligible life, including weapons' devices, Hex Totem intrinsic S and Sticky Slime intrinsic P. Exclude named-status ticks, Ashen and independent relic effects, Resonance, rejected/zero/lethal contacts. First eligible event in existing stable serial order. Existing relic status applications from that contact are processed before innate; only successful innate application/refresh can cause reaction, based on a different named Burn/Poison/Bleed already present immediately before it. No status consumption or triple reaction; per-trigger-target-life ICD 2 s, fixed inclusive radius 2 m centered on trigger, includes trigger if valid. No base weapon penalty. See D11 for strength and ordering.

## D04 — Artificer / Pure Network (R05)

Card: Moving places connected energy nodes. Enemies crossing the line or inside it when created take 20% more damage for 3 seconds.

First node at wave entry. Add node at 5 m straight displacement from newest, not cumulative walking distance; use accepted movement segment at threshold (not an arbitrarily stretched link). Two newest nodes FIFO; one planar capsule, full width 1 m (half-width .5 m, inclusive ends); persists while stationary. Mark on creation overlap and actual entry/swept crossing; no fabricated crossing from replacement, no continuous refresh from staying inside. New eligible entry refreshes 3 s, nonstacking; line removal does not clear marks. Reset nodes/marks each wave. Discontinuous hero warp/nav correction/forced movement does not fabricate movement; reset to one node at new valid position on discontinuity. No line damage, slow, stun, cost, own damage penalty, new device/reward events or stat scaling of placement/width. Use player-owned D/S/P ×1.20 at target vulnerability. SC03/04.

## D05 — Blood Knight / Blood Recovery (R06)

Card: Healing fills a blood reserve without reducing healing. Each 6 Blood grants 30% more weapon damage for 4 seconds.

Observe actual eligible restored HP, 1:1, reserve cap12, spend6 on automatic activation when inactive, ×1.30 eligible intrinsic weapon damage for 4 combat seconds. Accumulate while active, no stack or early refresh; on expiry immediately spend if reserve >=6. Resolve expiry and existing reserve before coincident new heal. Wave reset clears reserve and buff. No healing diversion, no full-HP exception, no forced penalties. SC01 and D13.

## D06 — Grave Robber / Treasure Hunter (R07)

Card: One cache appears per wave. Dig it up and survive the wave to earn one free refresh of the next market.

Spawn once at 30% of planned wave duration, on deterministic reachable valid ground, bounded selection independent of existing combat RNG consumption. Actual hero presence within inclusive planar 1.4 m for cumulative .8 combat seconds; may move inside; pause on exit, no decay. No Magnet/Drone/shard interaction. If placement fails report defect, no fabricated reward; early completion before spawn earns nothing. Successful clear with excavated cache grants one free first legal Reroll of its next market only; no carry/conversion, no posthumous award, no reward on campaign Finish. No change to stipend, Harvest, XP, bank or fuel. SC05.

## D07 — Penitent / Pure Ascension (R08)

Card: Only two weapon slots, greatly increased weapon strength. Infinitely improve equipped tier IV weapons with gold.

Tier I/II/III/IV applicable strength ×1.8/2.1/2.4/2.7. No legacy +95 Power. IV rank N >=0: M(N)=2.7*(1+0.3*sqrt(N)); next base cost C(N)=60+30*N; cumulative undiscounted G(N)=15*N^2+45*N. Direct gold purchase in shop on selected equipped IV copy; no smelting, points, residue or offer dependence. Discount once at existing 0–40% cap, ceil and min1; no wave price growth. Multiple upgrades allowed if affordable/representable, no design rank cap. Rank bound to stable instance, lost on sale/replacement (preview/warning); no transfer or increase to paid basis. No Silent Forge because capacity would become zero. D12/SC05/SC06.

## D08 — Revenant / Pure Divided Soul (R09)

Card: Eight weapon slots. Start with two copies of the chosen weapon. Each weapon deals 22% less damage.

Two independent tier I copies with zero paid basis. Intrinsic weapon D/S/P/device damage ×.78 once; ordinary frequency 100%, fixed clocks unchanged. No separate proc/utility/control/economy penalty, no independent relic damage multiplier. Common budgets and ICDs unchanged; derived strength inherits once. Silent Forge legal: 8→6 weapon slots, relic capacity 5→8 including Vow, ×.78 persists. Normal merge/sale rules; no free money. D12/SC06.

## Wanderer — Universalist (R09.1)

Stable calling ID 8, six weapon slots, base relic capacity five; no innate ability, individual penalty or non-neutral combat multiplier. Starting gifts only (D09). No dummy relic/effect required. Default selection on fresh profile, no compulsory first run.

## D09 — Starting catalog and stable identity (R10)

All starters tier I, zero paid basis; one copy except Revenant two independent instances. Unlock = highest successfully cleared wave, not full campaign wins. Existing unlocks remain available; no relocking on upgrade. Fresh profile defaults to Wanderer; Gatekeeper and Poacher also immediately available.

| Calling ID / display | Starting gift | Slots | Unlock (clear) | Three choices (stable weapon ID) |
|---|---|---|---|---|
| 0 Gatekeeper | Vitality +6, Armor +3 | 6 | 0 | Falchion (Sword 1), Maul (Warhammer 7), Frying Pan (27) |
| 1 Poacher | Pace +8, Reach +5 | 6 | 0 | Pike (Spear 3), Automatic Rifle (11), Revolver (9) |
| 2 Arcanist (legacy Pyromancer) | Arcane +3, Periodic Damage +10 | 6 | 1 | Laser (17), Chain Lightning (16), Frost Lantern (18) |
| 3 Artificer | Engineering +4, Area +5 | 6 | 2 | Turret (21), Mines (22), Mortar (15) |
| 4 Blood Knight | Leech +8, Vitality +4 | 6 | 3 | Fists (8), Orbit Blades (26), Falchion (Sword 1) |
| 5 Grave Robber | Luck +10, Harvest +3 | 6 | 6 | Slingshot (14), Shotgun (10), Boomerang (13) |
| 6 Penitent | None | 2 | 10 | Maul (Warhammer 7), Sniper Rifle (12), Laser (17) |
| 7 Revenant | None | 8 | 15 | Automatic Rifle (11), Chain Lightning (16), Sticky Slime (19) |
| 8 Wanderer | Vitality +8, Power +10 | 6 | 0 | Falchion (Sword 1), Revolver (9), Laser (17) |

27 selections, 19 distinct starters; Kick, Snowball, Hex Totem, Black Hole, Collector Drone, Scarecrow remain market-only. All 25 live IDs and retired Bow 0/FireStaff 2/Tome 4/Crossbow 5 preserved; UI order independent of enum. Base relic capacity five each. No additional unapproved starter swaps; Mines/Mortar particularly need validation. Apply each completed identity and its gifts/starter profile coherently in its owning task, not partially at foundation.

## D10 — Shared contracts (R12 F01–F09)

InnateCallingEffect (or equivalent minimal existing seam) is a distinct non-removable calling source/lifecycle, independent of inventory, slot capacity, relic counts, shop/reward pools and sales. Neutral path valid with zero relics and no innate effect. No speculative universal event framework. Reuse shared execution, deterministic clocks, source/owner/life/action/copy identity and bounded dispatch. All wave-local effects pause with combat and reset on exit; preserve accepted death-wins policy.

### SC01 Healing (F05)
One recovery authority. Validate eligibility, modifiers (Glass Eye), shared Leech budget/fractional reservation and effective HP ceiling using accepted 0.8 ordering; actual HP restored vs permitted excess are separate. Blood and Mender's Bell observe same actual healed event without consuming or duplicating healing. K09/B01 only permitted excess, never Leech or suppressed healing; K11 eligible P at half Leech uses same budget, I33 existing rate modifier; ordinary Renewal disabled by K11. Full HP no Leech budget spending, Blood or overflow from Leech. Refill, Hairshirt entry, HP clamps, max HP changes, rejected/denied/suppressed amounts not heal events. Fractional reservation counts only on actual HP commit. D13 replaces old diversion order entirely.

### SC02 Defense (F01)
Existing live/valid/positive hostile hit and shared immunity admission first; reject without roll/charge/event. Dodge before Bastion, then normal Armor/protection/HP commit if no shield; ordinary Dodge or actual damage starts existing 0.55 s immunity. Shield consumes exactly one charge on eligible non-dodged hit, starts 0.75 s using the same nonstacking immunity mechanism. No HP loss, Dodge or actual-damage event from absorption. Preserve K02 mitigation conversion and existing R06/R08/R13 trigger conditions. No shared Health regressions.

### SC03 Combat events (F02/F03)
Keep D/S/P distinction (Laser and Mortar D), stable source/owner/action/copy/life, actual HP loss not overkill. Ordinary weapon strength B*T+F*k, then Power, applicable offensive factors once, eligible crit once, existing Ashen conversion, target vulnerability/protection/defense once, final accepted HP commit. Independent relic formulas and derived packets do not re-enter whole weapon chain. Use accepted H01/H02: positive D/S final ties-to-even/min1 only after valid positive gates; P fractional residue per effect/life, no min1; discard on expiry/death/reuse/exit, no rejected backlog. Preserve forced crit and paid D-only vs ordinary paid D/S/P reward distinctions; generated lives no Leech or paid reward. Never fabricate direct hits/kills. Preserve existing status timing (TR01) and bounded optional dispatch; no recursion or primary reward loss.

Target vulnerability is current at delivery, not snapshot; independent sources multiply once (no self-stacking): Poacher ×1.35, Network ×1.20, K12 ×1.12; combinations 1.512/1.344 respectively, including eligible player-owned relic D/S/P, never hostile damage. No two different callings coexist in current run. Offensive snapshots remain W04: created attacks/fields/placements keep strength, new Turret/Drone shots use current stats, Laser/Orbit existing contact rules; no retroactive double scaling.

### SC04 Devices and space (F04)
Preserve fixed device/flight/control clocks, actual end identities, pools and budgets. Network nodes are separate from devices. Test inclusive planar geometry and swept actual accepted motion, creation overlap vs entry, line replacement, discontinuity, stable life identity, no fabricated device ends/reward/R14. Use bounded existing collision/target scans; no general graph or per-contact allocations as a design requirement. R14 and K06 actual device-end rules unchanged.

### SC05 Economy (F06/F07)
Retain accepted 0.8 atomic wallet/offer/instance/RNG/receipt and paid-basis rules. Grave Robber does not change physical income or stipend. Persist entitlement from valid wave settlement through pending rewards to that market; first legal Reroll automatically zero charge but increments regular successful-refresh count. Reroll price otherwise 4+floor(min(w,20)/2)+r*(3+floor(min(w,20)/4)), r prior successful refreshes; first w1=4, w10=9, w20+=14. All unlocked positions incl sold gaps refresh, locks/special pedestal unchanged; if all locked or no eligible refresh, no spend/no RNG/no entitlement consumption. Entitlement and market/offer/RNG/count transaction atomic; expire unused on leaving market, no carry to new run/Finish. No Discount on ordinary Reroll.

Penitent upgrade quote max(1,ceil((60+30*N)*(100-clamp(Discount,0,40))/100)), pre-operation state; no wave growth, no offer/lock changes. Atomic wallet+rank+checkpoint, stale/invalid/unaffordable/overflow reject untouched; checked arithmetic, no wrap. Sale floor(.4*historical actual paid basis), upgrade costs excluded. Normal merge below IV, zero-basis gifts, no resale exploit. No paid-rank transfer, no extra slot. No new resource/reward triggers from either mechanic.

### SC06 Capacity and identity (F08)
Stable calling IDs 0–8 and stable weapon IDs, per-copy identity distinct from slot/type/tier. Base weapon capacity 2/6/8, base relic five; ordinary relic1/Keystone2/Vow1. Silent Forge removes two slots/adds three relic capacity (Vow occupies one); 6→4, 8→6, Penitent ineligible; explicit sacrifice without refund, atomic refusal. Actual equipped copies/families for family bonuses, K04, K05; preserve ordinary merge/sale and last-weapon constraints, free copies independent. No extra bans. Retain confirmed prior unlocks per save policy.

Audit all 82 entries by shared contract and targeted conflict groups (not claim of exhaustive 738 pair executions), all 25 weapon definitions by five archetypes (direct, intrinsic periodic, devices, control/zones, utility Drone). Test representative overlapping archetypes and specific K/R/B interactions. Document non-applicable and unresolved cases; stop for material source conflicts.

## D11 — Resonance (F03)
Innate Burn base1 per .5 s tick for 3 s (6 total); Poison base1 per stack per .5 s for 5 s (10 total per stack), max5. Apply Periodic once at application, no extra Power/family/crit. Existing strongest renewable Burn, weaker refresh preserves strength/cadence; Poison common duration refresh, replace weakest only if strictly stronger, oldest-first tie; weaker/equal at cap refresh only. Accepted refresh counts as successful innate application, rejected application does not consume alternation or hero ICD. Existing relic status processing first, then innate (D03); settle due old ticks at timestamp and expiry before fresh application, revalidate hero/target life, preserve TR01 and existing Burn→Poison→Bleed→Ashen equal-due order. Apply new status without consuming old ones; if different named status present and target ICD ready, at most one reaction. If target ICD blocks reaction still advance successful innate application. Fixed radius2 m, includes trigger, existing valid area target selection and bounded optional event admission; if denied no deferred backlog, status remains. ICD on successful admitted reaction, not denied optional work. No new crit, ordinary Leech, status applications, weapon multipliers or recursive reaction.

Reaction independent S strength max(0,8+.5*effective Arcane)*max(0,1+effective Periodic/100), sampled at reaction creation; at gifts +3/+10 =10.45 before target defense/vulnerability and final S rounding. No double application of either stat. Intrinsic Slime, Grave Tide and Ashen not named statuses. No consumed status DPS formula.

## D12 — Weapon scaling (F07)
Penitent strength factors, Revenant ×.78 and Blood Recovery ×1.30 apply once to intrinsic weapon D/S/P and own device damage; not to independent relic damage, frequency, cooldowns, control duration, geometry, projectile/device count, fuel, economic/reward or resale quantities. Appropriate intrinsic numeric combat support only when it follows already scaled own strength; no new support multiplier. For Hex Totem: scale own base once, storage cap remains twice that already resolved own base, collection coefficient 15% unchanged, accumulated actual loss not scaled again; K06 early release stored amount only under existing rules. Derived effects inherit existing scaled amount, no duplicate multiplier. Snapshot policy SC03. No useless IV rank purchase on weapon without applicable combat quantity; explain in preview. Collector Drone combat shots scale, fuel does not. No bespoke 25 leveling subsystems.

## D13 — Actual healing observation (F05)
Observe actual eligible restored HP from Leech/Renewal/Fruit, including K11 permitted half P Leech, after modifiers/budget/ceiling. Blood counter follows D05, no diversion, full-HP Leech exception, HP reduction or overflow reinterpretation. Observe same actual-heal event as R12; no extra budget/debit or double notification. Settle buff expiry and existing reserve before new heal at same timestamp; triggering attack is not retroactively strengthened. Existing snapshots remain valid. Reset wave-local counter/buff on exit.

## Save compatibility (F08)
Retain accepted Save V2 A/B fail-closed journal, verified predecessor, terminal suppression, uncertain publication reconciliation, exact candidate retry, checksums, RNG, locked stock, pending rewards and pre-wave retry. Recognized incompatible active 0.8 runs cannot resume; preserve verified committed best clear, previously available callings, settings and unrelated historical stores. No blind erase, fabricated meta or stale resurrection; unknown/corrupt/ambiguous state handled under existing fail-closed/confirmed recovery. Verified legacy profiles keep Arcanist/Artificer access; new profiles follow D09. If reliable legacy marker absent, report conflict rather than infer previous usage. New stable ID8; no renumbering. Version incompatible payload changes intentionally, including later free-Reroll entitlement and IV rank persistence; do not reinterpret bytes or bump schema for presentation alone. Keep transient combat out of checkpoint; current format documented only once implemented/verified.

## Acceptance (F09)
R11 incremental roadmap governs. Owner-approved post-freeze Strategy B (2026-12-17) supersedes G0 mandatory human baseline and G1 mandatory human session: G0 technical pacing/spawn diagnosis and separately authorized bounded foundational correction if warranted; G1 technical check of first three heroes with optional human session; principal human playtest at .6 with complete nine-character roster; G2 Windows structural/performance and allocation-positive-control attempt (Android/WebGL deferred by owner); 27 structural checks + 27 human starts + 16 targeted repeats remain the .6 screening target; earlier human evidence optional and reusable when applicable. Human fun and balance remain unverified until tested. Focused/Core by risk, one integrated Full at 0.9.5 unless earlier Full justified and separately authorized. Technical, gameplay and global balance acceptance distinct. No new runtime tests implied by freeze. Global balance in 0.10.

Owner-approved temporary Windows-only development policy (2026-12-17): build and execute only Windows x64 players until explicit owner reauthorization; no APK/Android or WebGL builds, device/browser execution, or platform switches for routine validation. Keep cross-platform source, existing settings, build tooling, platform-neutral EditMode/PlayMode tests, historical artifacts and Android-oriented design constraints intact. G2 retains Windows structural/performance and allocation-positive-control checks; Android physical/performance and WebGL persistence remain DEFERRED/NOT RUN, never inferred from Windows. 0.9.5 technical acceptance is Windows-scoped under this policy; cross-platform/release acceptance requires separate later validation. Prefer borderless fullscreen for owner-facing Windows players using supported launch/settings behavior, with a windowed option for diagnostics/AI capture; no mandatory new display subsystem. Verify isolated test saves before launching.

---

# Appendix B — Shop, economy, characteristics, 82-entry catalog (0.8 design; current values above supersede)
## 2. Characteristics and effective values (C01–C09; 0.8.2 principles)

Sum all additive contributions once, including calling gifts, levels, owned Items, applicable conditions and family bonuses. Preserve raw totals separately from effective values; a cap must not discard accumulated points. All effective limits are centralized. Default numerical examples below remain provisional.

| Main stat | Proposed effective contract |
|---|---|
| Vitality | Original maximum HP = max(1, 25 + level + Vitality); apply any vow ceiling separately. Maximum increases do not directly heal; reductions clamp current HP without generating damage events. Normal wave entry refill remains, subject to Hairshirt and Hollow crown. |
| Renewal | max(0, Renewal) × 0.1 HP/s; separate from Leech budget; K11 replaces ordinary regeneration. |
| Leech | Clamp rate 0–100%; deterministic fraction of actual eligible enemy HP loss, constrained by shared Rate & Burst. |
| Armor | Incoming damage multiplier 25 / max(12, 25 + Armor); diminishing percentage reduction, bounded negative vulnerability. K02 instead converts accumulated Armor into Power, disables Armor mitigation. |
| Dodge | Clamp 0–45%; roll before Armor, only on eligible incoming attack. Successful dodge or damage starts shared 0.55 s immunity; immune rejection is not a dodge. |
| Pace | Positive movement factor applied to base 6.25 m/s; no reversal or zero speed from stat penalties; exact positive floor and upper safety limit open. |
| Power | Global damage factor max(0.15, 1 + Power/100), all four families including Engineering and negative modifiers. |
| Melee | Flat weapon-specific coefficient × total family stat; negative allowed. |
| Ranged | Same, for Ranged. |
| Arcane | Same, for Elemental. |
| Engineering | Same, for Engineering; no Power exemption. |
| Attack speed | Effective cap +150; interval = base / max(0.25, 1 + Speed/100 + 0.04 × (tier−1)); separate special timing gates. |
| Critical chance | Ordinary chance clamp(4 + stat, 0, 75)%; forced crits bypass chance cap without double crit. |
| Critical damage | Critical multiplier max(1, 2 + stat/100); additive percentage points. |
| Reach | Melee distance factor 1 + Reach/200; other applicable distances 1 + Reach/100; per-geometry safe bounds. |
| Area | Applicable dimension × (1 + Area/100); individual coefficients and safe bounds. Not a universal projectile/count/control modifier. |
| Periodic damage | max(0, 1 + Periodic/100), applied once to P damage. |
| Luck | Bounded diminishing response, including negative values; affects only designated random quality/drop draws. |
| Harvest | max(0, Harvest) coins per successful wave, no XP, growth or automatic decline. |
| Magnet | Attraction radius, not yield; bounded positive geometry, no squared-distance inversion. |

Discount and Fruit healing remain specialized properties outside the 20-stat level-up pool. Discount is additive, candidate cap 40%, paid merchandise only, minimum price 1. Fruit healing uses a nonnegative amount (historical base 6 + stat). No negative healing becomes damage. UI shows actual effective values and preview deltas, caps, applicability and trade-offs. Level-up's guaranteed useful option must have a positive effective benefit now, not merely a raw increase. No unnecessary blanket hard caps on ordinary stats; finite arithmetic and performance safeguards remain mandatory.

## 3. Weapon damage and combat events (D01–D10; L01–L08)

### Damage pipeline

Use distinct D (direct), S (secondary), P (periodic) categories with stable action, weapon copy, target life and ownership attribution. For ordinary weapon damage, start from `B × T + F × k`, with candidate tier multipliers 1/1.55/2.10/2.65. Family contribution enters once and is not multiplied by tier. Apply Power, then applicable weapon/Keystone multipliers, then a single eligible critical roll or forced critical. Convert Ashen-eligible D after its critical calculation and before target defense. Apply current target vulnerability and defense once per delivered packet; measure actual accepted HP removed (never overkill). Only then dispatch eligible Leech, storage, statuses and death rewards. Preserve fractional intermediate precision; tiny P ticks must not automatically become 1 HP. Exact final rounding/minimum and fractional residue policy are a pre-coding closure item (Z03).

| Category | Crit | Leech | Hex storage | Periodic | Paid death reward | Direct-only triggers |
|---|---|---|---|---|---|---|
| D | Yes | Yes, eligible paid life | Yes | No | Yes | Yes, subject to effect scope |
| S | No new roll | No | No | No | Yes | No |
| P | No new roll | Half efficiency with K11 only, eligible paid life | No | Yes, once | Yes | No |

Generated lives allow ordinary combat interactions including direct crit/Hex storage and R03 counts, but not Leech, kill rewards or direct-paid-kill effects. Cleanup, enemy kills and rejected/immune/nonpositive damage do not pay ordinary rewards. A life pays at most once. Preserve existing per-life control immunity and target attribution. Optional effects must be bounded and cannot discard primary damage or committed rewards. Do not equate delayed damage or frequent damage with P: Mortar and Laser are D.

Derived S from an attack uses the specified pre-crit attack strength and local coefficient, without reapplying Power/family/crit. Derived S from actual loss (R07 and stored Hex component) uses actual accepted loss; its new delivery receives the new target's defenses, not a second attacker multiplier. Independent relic effects use their stated formula, no automatic Power/family scaling unless explicitly stated. Intrinsic weapon S/P base damage still uses its ordinary weapon scaling, including Power. Special timers and local damage modifiers have explicit whitelists; no automatic cascade of extra attacks.

Forced crits (final Revolver round and Mirage Cloak) use current crit damage, never stack a second crit. Mirage charge consumed only by accepted eligible direct contact, including one already forced to crit. No charge on immune/rejected hit. Default per-contact crit, but new procs use named action/target/device scope and hero-wide ICD unless specified. Direct-kill triggers require a paid D kill. R12 damage cannot recursively trigger healing. Preserve independent timers; no forced synchronization except K06.

### Leech and healing

Potential healing = actual eligible HP removed × effective Leech × eligibility factor (D 1, eligible P with K11 0.5). Apply received-healing modifier before budget. Shared replenishing token budget: candidate base Rate 3 HP/s, Burst 3 HP, hard Rate cap 6 HP/s. Starts full each wave; combat-time replenishment capped at Burst. Reserve only the healable deficit, retain allowed fractional healing until whole HP, clear residue at full HP or wave exit; no backlog for rejected or budget-denied healing. Prevent double spending of fractional reservations. Full health does not spend budget or produce Leech-overflow.

Tourniquet: +20% base Rate per copy (max two candidate), no Burst increase. Sanguine Engine: positive total Renewal +5% base Rate per point, cap +50%; ordinary Renewal disabled. Combined Rate = min(6, 3 × (1 + 0.2 × copies + min(0.5, max(0, Renewal) × 0.05) if K11 active)). Other sources change Leech percentage rather than budget. Fruit and Renewal bypass Leech budget. Ordinary refill and shop HP clamps are not heal/damage events. Only actual HP healed feeds R12. Allowed excess Renewal/fruit feeds K09 or B01, never Leech or suppressed Glass Eye healing. At full HP, fruit pickup allowed only if overflow effect can use it; otherwise ordinary injured-only rule. K09 and B01 incompatible. Hairshirt thresholds and entry use original max HP; then apply Hollow crown ceiling, making Hairshirt's low-HP synergy deliberate.

### Periodic statuses (D07–D08 and A06)

- Burn: one strongest renewable effect per target; 3 s, tick every 0.5 s. Stronger replaces, weaker refreshes duration without resetting tick clock. R25 base is 25% of actual immediate D loss, R28 total base 12. Test long-lived strong snapshots later.
- Poison: up to five stacks, base 2 per stack per 0.5 s tick, common 5 s duration refreshed on application; individual stack strength snapshots. Full-stack replacement policy requires closure (Z03).
- Bleed: one effect, 4 s; base 4 per meter of actual movement, sampled every 0.5 s, candidate cap 2 m/tick. Valid forced displacement counts; teleport/spawn/nav correction does not. No movement, no damage.
- Sticky Slime: intrinsic P, six ticks and one death transfer, separate from Poison. Attack speed affects own tick cadence but not count. Other status clocks remain fixed. Grave tide is a separate P field.
- Ashen covenant: split 40% of eligible pre-defense, post-crit D into a bounded accumulating deferred pool over 3 s, ×1.25 then Periodic once; no fresh crit or reconversion. Excess pool admission stays D. No loss from overwrite, no payment after target death. Exact per-target cap, admission/tick accounting need Z03; six 0.5 s ticks is a candidate.
- Snapshot offensive effect strength at application (or field creation); current target vulnerability/defense at delivery. No repeated attacker multipliers, status recursion, duplicate kill or new leech except K11.

## 4. All 25 weapons: geometry, attribution and timing (G01–G10, D05, C03–C05)

Stable weapon IDs are inherited. Four legacy IDs Bow 0, FireStaff 2, Tome 4, Crossbow 5 never appear as new active offers. Keep distinct normal mechanics and weapon copy state. No new weapon roster or character redesign.

| ID / weapon | Reach | Area | Damage | Timing rule / retained identity |
|---|---|---|---|---|
| 1 Sword | Arc length | Arc angle | D | Outer-quarter bonus; own swing interval. |
| 3 Spear | Thrust length | Thrust width | D | Sequential contacts, no repeated same life for extra pierce. |
| 7 Warhammer | — | Full disk radius | D | Ordinary swing speed, fixed idle charge. |
| 8 Fists | Strike distance | — | D | Single target, independent combo. |
| 25 Kick | Strike distance | — | D strike, S collision | Fixed displacement and shared target recovery. |
| 26 Orbit Blades | Orbit radius | Contact thickness | D | Repeat-contact timer, fixed rotation speed; no synthetic contacts on geometry change. |
| 27 Frying Pan | Strike/intercept distance | Swing angle | D swing, S reflection | One return; inherits incoming projectile flight properties. |
| 9 Revolver | Attack/flight distance | — | D | Normal shot cadence, fixed reload; last round forced crit. |
| 10 Shotgun | Pellet distance | Spread angle | D pellets | Fixed base count; wider spread may reduce single-target damage. |
| 11 Automatic Rifle | Attack distance | — | D | Ramp cadence, fixed vent and reset conditions. |
| 12 Sniper Rifle | Attack distance | — | D | Travel bonus cap unchanged; flight gate. |
| 13 Boomerang | Outbound distance | — | D both legs | Return follows moving hero, flight gate. |
| 14 Slingshot | Total flight distance | — | D | Fixed bounce identity and gate, R20 exception. |
| 15 Mortar | Placement range | Blast radius | D | Placement interval, fixed fuse and active-mark cap. |
| 28 Snowball | Attack distance | Projectile radius | D | Own paid direct kills grow size/damage; no assist or shared growth. |
| 16 Chain Lightning | First contact | — | D first, S jumps | Initiation interval, fixed hop interval/distance, distinct lives. |
| 17 Laser | Retained target distance | — | D | Tick speed, focus reset on lost sight/target/range. |
| 18 Frost Lantern | Cone length | Cone angle | D | Attack cadence, fixed freeze and control recovery; separate Shatter window. |
| 19 Sticky Slime | Initial application | — | P | Own tick speed, six ticks, fixed transfer distance and one transfer. |
| 6 Hex Totem | Placement range | Field radius | S | Fixed field duration/storage cap, normal storage and release radii match. |
| 20 Black Hole | Placement range | Pull/collapse radius | D collapse | Fixed pull intervals, travel/recovery limits and immunity. |
| 21 Turret | Shot range from device | — | D | Shot speed; fixed duration/redeploy gap except named modifiers. |
| 22 Mines | — | Blast radius | D | Placement speed/motion gate, fixed arming/expiry; trigger=min(base 2 m, blast radius). |
| 23 Collector Drone | Shot range from device | — | D | Shot speed, separate bounded fuel regen/cap/cost. |
| 24 Scarecrow | Placement range | Final blast radius | D | Placement speed, fixed duration and claim geometry/recovery. |

Geometry coverage: 11 both, 12 Reach-only, 2 Area-only. Apply global effective dimensions then local named multipliers and limits. Area does not change extra-contact count, control strength or duration. Independent relic effect radii fixed unless explicitly modified. Snapshot created attacks, projectiles, marks, mines and fields; new Turret/Drone shots use current stats. Laser/Orbit may update geometry on subsequent checks but must not synthesize extra hits. Temporary conditional stat loss does not shrink already placed attacks. Reach/Area choices with merely ambiguous benefits (Shotgun spread, Orbit orbit distance) do not automatically satisfy guaranteed usefulness.

Attack speed accelerates ordinary timers, not fixed control, fuse, reload, vent, projectile flight, device duration or fuel timers. Special modifiers multiply within the relevant named timer and then apply minimum floor (A01); Momentum reduces longest eligible remaining ordinary cooldown only, no banked reduction. K03 doubles ordinary intervals; K10 gives devices 20% more ordinary actions (interval /1.2) while hero inside beacon, including Mines/Scarecrow placement, not fixed special clocks. Local timer conflicts: Deep roots + Wheelwright Turret duration 6×1.5×0.7=6.3 s; gaps combine multiplicatively with Oiled action. No duplicated device end/extra placement by timer reset.

## 5. Economy and reward lifecycle (E01–E07, E24–E30, E47–E55, Y01–Y02, Y08)

Start with one permitted tier-I weapon, zero wallet/XP/bank, no starting market/capital. Preserve the existing level threshold `6+6L+floor(L²/6)` as a working baseline, with excess XP retained. Physical eligible ordinary kill drops one shard unit; champion baseline 12, subject to later balancing. Generated lives unpaid. Physical pickup `a` redeems `m=min(bank,a)`: wallet and XP gain `a+m`, bank decreases by m, each Drone receives physical units only, R09 counts physical units only. All other income reasons separate. At successful wave end, transfer only a fraction of newly missed ordinary shards (candidate 75%, champion 100%); existing bank never decays again. Keep provenance when merging piles. Rounding/carry/cap policy open in Z02. Bank cannot be directly spent.

Vigil Stipend is guaranteed additional coins for successful wave, not a minimum/top-up, no XP; exact formula open. Harvest fixed nonnegative coins only, no compounding, no automatic decline in Endless. Purchased Harvest first pays next successful wave. Natural Harvest/Luck/Discount/Magnet synergy is allowed; monitor opportunity cost and income distribution rather than arbitrarily suppressing combinations.

Collector Drone: each copy starts full (candidate capacity 10 or 14 with R22), cost 5 or 3 per successful shot, bounded slow passive regeneration plus physical shard units only. No fuel from bank/Harvest/stipend/refund/XP. Wheelwright reduces cost and raises capacity, not passive regeneration. Exact passive rate open (Z02).

Hungry Crowd B04 candidate +25% ordinary spawn attempts, +15% enemy HP and speed, +20% ordinary paid shard units through fractional accumulator (5 paid ordinary kills → 6 physical shards). Carry fractional remainder between waves; no increase of population cap, champion rewards, generated rewards or independent payouts. More attempts do not guarantee more actual enemies. Preserve per-mode caps and reservations. Bonus shards count for physical pickup, XP, bank, fuel, R09.

| Receipt | Coins | XP | Drone fuel | R09 |
|---|---|---|---|---|
| Physical collected units | Yes | Yes | Yes | Yes |
| Bank match | Yes | Yes | No | No |
| Harvest/stipend | Yes | No | No | No |
| Sale/salvage | Yes | No | No | No |
| Passive fuel | No | No | Yes | No |

Post-clear sequence: verify survival → bank new missed shards → stipend and Harvest → resolve collected random crates → resolve queued elite/phase trophies → Level-up choices → optional vow altar → market + special merchandise → snapshot next wave entry (K07 etc.). No posthumous payout on defeat. Loot created in combat is fixed by combat state; generated reward choices use relevant build at generation and stay fixed across restore. Exact generation checkpoints subject to Z01. No automatic duplicate champion crate. Boss victory can transition to campaign completion or Endless; trophy useful when continuing, no forced final shop in a completed campaign.

| Candidate cleared wave | Opportunity |
|---|---|
| 3 | Guaranteed free one-of-three ordinary Relic choice on survival. |
| 5,10,15 | Eligible elite kill queues one free choice: 1 Keystone + 2 ordinary Relics when available. Not awarded for merely surviving. |
| 6,11,16 | Optional free vow altar until one accepted, compatible offers only. |
| 7,13,18 | Special paid ordinary Relic offer outside five regular slots, not lockable or rerollable. |
| 20 | Boss trophy if continuing to Endless. |

Random crates physically collected: candidate 85% Supply (one Item or predetermined salvage), 15% Reliquary (choose 1 of 2 ordinary Relics or predetermined salvage). Luck affects chance of random crate/fruit/tree loot, not guaranteed event cadence. Do not add a separate guaranteed crate for the same elite. If no eligible candidate, reduce choices, use valid ordinary fallback when Keystone exhausted, compensate only where source already defines salvage. Declining a milestone Relic/vow has no new payout. At capacity choose permissible replacement atomically or decline. No extra pity counters or mandatory targeted vendors. Missing elite may mean no Keystone that wave; no automatic replacement opportunity is approved.

## 6. Shop, quality, inventory and transactions (E08–E23, E31–E46, Y03–Y07)

Regular five positions: 2 Weapons + 3 Items. Development weapon slot candidate weights: 50% full eligible pool, 30% equipped weapon identities (bounded duplicate weighting), 20% represented families. Discovery is 100% full pool. Empty preferred subsets fall back safely. Eligible 25 active weapons only; weapon duplicates allowed, same or different tier. Items: choose rarity then weighted eligible identity, mild compatibility bonus (example ×1.5), universal/economy/alternative builds retain base access. Identical Items cannot occupy multiple positions in the same display, including locks. Cap-owned items excluded from fresh draws. Already generated offers do not mutate when ownership changes; invalid locked offer stays but cannot be purchased until valid. Player may unlock and reroll. Remove incompatible effects only when no legal replacement can make acquisition possible.

Quality systems independent: weapon I–IV; Item Common/Uncommon/Rare; tierless unique Relics and separate Keystone/vows; four same-quality Level-up stat options I–IV. Weapon rarity draws gated by wave, Luck never bypasses gates. Items have no merging/tier scaling; their rarity does not equal strength or mechanically determine price. Early rare Items possible. Candidate rarity counts C16/U16/R6. Level-up quality primarily wave-based, no Luck influence. Offer at least one positively useful applicable uncapped stat if available; others may support future builds. If all useful stats capped, allow other available choices; if no valid stats, level advances without fake upgrade or free coins. Reduce option count safely when insufficient distinct eligible stats. Periodic before source is not guaranteed useful. Capped/empty rarity pools renormalize; no infinite retry or free reroll/profit. Luck has bounded diminishing transformation, candidate `L/(100+abs(L))` with per-system weights; no change to shard yield, Harvest, Stipend, market categories, guaranteed special rewards or level quality. Negative Luck safe. All exact probability tables open (Z02).

Regular Lock free, indefinite, freezes offer identity/tier and base price; current Discount at purchase. Reroll replaces every unlocked position including sold gaps, escalating price within market, resets next market, no Discount, no hard count limit, disabled when nothing can be refreshed. Purchased slots remain empty until paid refresh or next market. Special offer not affected. No free regeneration from buying/selling/restore. When content pool expands protect useful alternatives and starter completeness; no metaprogression redesign or hidden pity counter now.

Items stack additively without overall inventory cap, individual caps. Relics unique, tierless, shared candidate capacity 5: ordinary 1, Keystone 2, vow 1. No ordinary purchase of more capacity. Silent Forge adds 3 capacity and costs 1, removes 2 weapon slots; at least one weapon slot; no Penitent offer. Vows irreversible, one per run, voluntary with full preview and refusal free. Other Relics, Items and Weapons sellable/replacable subject to invariants. At capacity choose sufficient removals explicitly. Existing weapon combine: equal ID and tier below IV; independent copies if space, matching merge when full, no cascade. Cannot sell last weapon. Free rewards cost basis zero, no refund after taking; at original crate choice defined salvage is separate. Paid sale candidate floor(0.4 × actual paid price), zero permitted. Merged weapon basis sums real paid costs of consumed copies, not current tier price. Track cost per owned copy. Discount only at purchase, not refund or reroll; newly acquired seal affects subsequent purchases. Price growth moderate, individual base and local tier multiplier for weapons. All final prices/curves open; no arbitrage from rising prices.

Validate entire projected operation (including spending and removal, compatibility, copy/capacity bounds, last weapon and final resources) before changing any state. Use an atomic commit; failed/declined operations leave inventory, wallet and offers untouched. No purchase/replace/sale heals or resets combat cooldowns. Silent Forge sacrifice no refund; normal advance sale permitted before committing where applicable, preview explicitly. Persist sold slots, frozen prices, locks, refresh count, paid basis and generated reward state, not just seed. See Z01 for compatibility and restart policy.

## 7. Catalog combination contracts (X01–X11; A01–A06)

- X01: opposing conditions (Stone vigil/Momentum, Crowd's tithe/Lone watch) evaluate independently, no artificial incompatibility. Temporary positive Armor also feeds Iron tithe.
- X02: normal pairs +2 per disjoint equipped family pair. Communion replaces pairs with +3/5/7/9 for each represented family. Vigil of one applies after the family total: for at least 2 copies of same weapon ID, share s = copies / total equipped weapons; family contribution ×(1+0.5s), D ×(1+0.15s). Tier irrelevant, no singleton bonus. Both can coexist.
- X03: Long vigil ×2.3 own weapon base damage, ×2 normal interval, local Area ×1.2. Tolling hour candidate every 8 s, eligible special blast damage ×1.25 and Area ×1.2; Hex early release only accumulated damage, no extra multiplier on stored loss, no ordinary base release or duplicate end. Normal Hex base/storage cap distinguished from stored actual loss. Black Hole after half pulses, Mines armed, Scarecrow after half duration; Turret/Drone unchanged, Mortar retains fuse. Area exception for expanded Hex synchronized release needs Z03. One device end and R14 at most once, no extra detonation or spawn.
- X04: Forked shot, Long thrust and Phantom Arsenal may coexist, S cannot create recursive attacks or bypass ammo, crit, Leech, flight or device limits. K08 counts eligible completed ordinary actions from approved whitelist, echo another eligible slot (same ID allowed), no charge without second suitable copy, at most one ready echo. No recursive echoes or new ammo.
- X05: Frostbite Resonator marks successful allowed control, including actual boss Shatter-window creation without physical immobilization; rejected control attempts do not mark. Shatter separate from freeze, R23 extends window/damage only. Target vulnerability nonstacking, respects per-life ICD.
- X06: Drone full starting tank and reduced fuel cost with Wheelwright; no passive rate multiplication.
- X07: bounded counters and pools. Tidal coin and Mender's Bell may retain one ready impulse plus partial progress toward next; no unbounded backlog. K09 candidate 12 charge cap, threshold 6, 4/s gain cap and 2 s ICD; retain charge if no valid target, wave-local. Ashen cap open. Momentum no stored reduction; K08 at most one ready echo. Reset temporary counters at wave exit except explicitly persistent economy residue.
- X08: R15–R24 may coexist, preserve whitelists, individual budgets, distinct contacts. No extra secondary creates another secondary. R18 + R17 Shotgun candidate seven pellets ×0.75 each and spread ×0.65 before bounds. R21 + R22 multiply timing. Define extra contact admission deterministically, no duplicate target beyond allowed weapon mechanics.
- X09: Hollow crown and Glass Eye rules as in healing section; only one vow, Crown incompatible with Grail. No other automatic exclusions without documented mechanical impossibility.
- X10: Silent Forge capacity 5→8 (vow occupies one), weapon slots 6→4 or 8→6; 2-slot Penitent excluded. Choose excess copies, no sacrifice compensation, atomic refusal. Recompute family/slot dependent stats after commit.
- X11: Hungry Crowd persistent fractional shard residue, paid ordinary lives only; no population increase.

A01 multiply named timer modifiers then floors; A02 hero-wide budgets unless explicit target/action/device scope; A03 no free heal, charge, cooldown reset or arbitrage through transactions; A04 eligible P/S deaths pay normal reward once, not direct-only triggers; A05 Silent Forge atomic; A06 offensive periodic snapshot, dynamic target defense/vulnerability.

## 8. Retained 82-candidate catalog

The following are candidate coefficients and copy caps, NOT finalized balance or serialization IDs. I00–I23 preserve existing conceptual identities; discussion IDs of new content must map to stable serialized IDs deliberately. All ordinary Relics tierless (the old N/R reward-class labels are not active rarity tiers); all 28 use one slot. K and B costs per shared capacity rule. Global contracts above take precedence over abbreviated entries.

### 38 Items

| ID | Name | Candidate effect per copy | Rarity/cap |
|---|---|---|---|
| I00 | Iron rosary | Armor+3 Pace-3 | U/4 |
| I01 | Blood vial | Leech+3 Renewal-1 | U/4 |
| I02 | Briar crown | Vitality+8 Power-4 | U/4 |
| I03 | Tallow candle | Renewal+2 | C/5 |
| I04 | Whetstone | Melee+3 | C/6 |
| I05 | Hawk feather | Ranged+3 Reach+5 | U/4 |
| I06 | Cinder salt | Arcane+3 | C/6 |
| I07 | Bellows | Engineering+4 | C/5 |
| I08 | Blackthorn | Power+10 Vitality-4 | U/4 |
| I09 | Windlass | Speed+10 Power-4 | U/4 |
| I10 | Silver nail | Critical chance+5 | C/6 |
| I11 | Pilgrim boots | Pace+7 | C/4 |
| I12 | Mourning veil | Dodge+6 Armor-2 | U/4 |
| I13 | Ashen sickle | Harvest+6 Power-3 | U/5 |
| I14 | Raven eye | Luck+9 | C/5 |
| I15 | Lodestone | Magnet+25 | C/3 |
| I16 | Mercantile seal | Discount+10 | R/1 |
| I17 | Herbal pouch | Fruit healing+3 Luck+4 | U/3 |
| I18 | Glass lens | Reach+15 Area-8 | U/3 |
| I19 | Chain glove | Melee+4 Armor+2 Speed-5 | U/3 |
| I20 | Cracked prism | Arcane+4 Engineering+4 Armor-2 | R/3 |
| I21 | Hunter's oath | Ranged+3 Crit chance+4 Crit damage+15 Vitality-4 | R/2 |
| I22 | Chapel bell | Harvest+8 Renewal+2 Pace-5 | U/2 |
| I23 | Wolf mantle | Pace+8 Speed+6 Armor-3 | R/2 |
| I24 | Fletching kit | Ranged+3 | C/6 |
| I25 | Ossuary charm | Vitality+6 | C/5 |
| I26 | Iron sole | Armor+2 | C/5 |
| I27 | Taut cord | Speed+7 | C/5 |
| I28 | Sun medal | Power+6 | U/4 |
| I29 | Grave iron | Critical damage+20 | C/4 |
| I30 | Executioner's edge | Critical damage+35 Critical chance-5 | R/3 |
| I31 | War drum | Area+10 | C/4 |
| I32 | Vigil lamp | Area+15 Reach-8 | U/3 |
| I33 | Tourniquet | Leech sustained budget +20% of base per copy, Renewal-2 | R/2 |
| I34 | Grave ash | Periodic damage+15 | C/5 |
| I35 | Coin satchel | Harvest+4 | C/5 |
| I36 | Censer chain | Melee+3 Arcane+3 Vitality-3 | U/3 |
| I37 | Surveyor's chain | Ranged+3 Engineering+3 Vitality-3 | U/3 |

### 28 Ordinary Relics

| ID | Name | Effect and limits |
|---|---|---|
| R01 | Stone vigil | after stationary 1.2s, Armor+6 Area+12; lost after moving .3s. |
| R02 | Momentum | move 8m in last 3s -> Pace+8 Dodge+6; each 12m reduces longest eligible remaining ordinary attack cooldown .3s, ICD .5s; no reload/vent/control/device bypass or stored unused reduction. |
| R03 | Crowd's tithe | Power+4 per live enemy within 4m, max six (+24), generated count. |
| R04 | Lone watch | Reach+12 Crit chance+8 when no living enemy within 5m. |
| R05 | Hairshirt | wave entry at 55% original max HP; Power+20 Leech+3 at <=55%, deactivate >=65%. Entry not damage/heal trigger, resale no heal. |
| R06 | Mirage Cloak | successful Dodge charges next eligible direct contact to crit; one charge, 2.5s, ICD1.5s. |
| R07 | Reliquary of ash | first eligible direct crit per action -> up to three neighbors within 1.5m of target receive 40% actual HP removed as S, ICD .6s. |
| R08 | Bell of the drowned | actual hero HP loss -> Armor+6 for 3s, slow field 3m for 2s, ICD4s. |
| R09 | Tidal coin | each 20 physical shard units -> up to three nearby S bolts, base 10+.5*Engineering+.5*Ranged each, ICD1s, bounded count resets per wave; no bank/Harvest/XP/refund charges. |
| R10 | Grave tide | paid D kill -> 1.5m field for 2s, four P ticks of base4, max six fields, ICD .5s, no recursion. |
| R11 | Spark Plug | actual Revolver reload or Rifle vent completion -> arc up to three enemies, S base10+.6*Arcane each, ICD .6s. |
| R12 | Mender's Bell | each 10 actual HP healed -> S pulse base15+Renewal, radius2m, ICD .8s. No overheal/wave refill, counter resets per wave. |
| R13 | Vengeful Thorn | actual damage taken -> retaliate against valid source, base8+1.5*positive Armor, ICD .8s; no self-damage/dodge trigger. |
| R14 | Scrap Capacitor | normal Turret/Scarecrow end or armed Mine explosion -> S pulse base8+.8*Engineering radius2m, once/device, ICD .5s; not cleanup, sale, repeat blast or Drone. |
| R15 | Forked shot | Revolver/Rifle/Slingshot extra S shot 45% base, primary damage -10%; no extra ammunition/procs/bounce chain, prefer second target or distinct trajectory. |
| R16 | Long thrust | Spear/Sniper/Revolver/Slingshot one extra distinct line contact at 50% base, S, beyond normal contact limit. |
| R17 | Choked bore | Shotgun spread -35%; Sniper travel bonus accumulates 20% faster, same cap. |
| R18 | Scatter | Shotgun +2 pellets, each x.75 damage; Chain Lightning +1 secondary jump, jumps x.8; Revolver +2 rounds, damage x.85, final round still guaranteed crit. |
| R19 | Oiled action | Revolver/Rifle reload/vent -25%; Turret gap -30%; Mines arm -25%; Mortar fuse -15%; fixed floors. |
| R20 | Weighted return | Boomerang return damage+40%, return speed-20%; Slingshot +1 bounce, range-15%; Pan normal reflection damage+25%. |
| R21 | Deep roots | Turret duration+50%, gap+40%; Hex/Scarecrow duration+25%; caps and recovery remain. |
| R22 | Wheelwright | Turret duration-30%, gap-50%; Mines placement interval-25%, +1 active mine; Drone fuel cost5->3, capacity+4. Physical pickup and agreed bounded passive fuel; no passive rate boost. Not automatically exclusive with Deep roots. |
| R23 | Brittle hour | Frost Lantern Shatter window+50%, Shatter damage+30%, freeze unchanged, once/application; baseline window contract requires verification. |
| R24 | Anvil chorus | Kick collision coefficient .5->1.0, up to two eligible neighboring victims, S, no chain displacement or new control eligibility. |
| R25 | Brand iron | first eligible D contact per action PER TARGET applies Burn total base25% actual immediate direct HP loss, per-target ICD .5s. |
| R26 | Venom gland | eligible D hits add Poison stack, base2 per stack per tick, per-target ICD .3s shared by hero. |
| R27 | Rending edge | first eligible D crit per action per target or valid Kick/Black Hole displacement applies Bleed, per-target ICD .5s. |
| R28 | Thurible | paid D kill applies Burn total base12 to up to three nearest enemies within 3m, hero ICD .5s, no recursive triggers. |

### 12 Keystone

| ID | Name | Effect and limits |
|---|---|---|
| K01 | Ashen covenant | convert 40% eligible D to bounded accumulating delayed pool over 3s, x1.25 delayed base before Periodic. Inherit crit once; overflow stays direct, no overwrite or repeat conversion. Pool lost on death. |
| K02 | Iron tithe | Armor no longer mitigates; +1.5 Power per Armor point, negative Armor reduces Power. |
| K03 | Long vigil | ordinary interval x2, damage x2.3, Area+20%; no doubling fixed reload/vent/fuse/control recovery/device duration or proc damage. |
| K04 | Communion | replaces pair bonus, +3 flat to represented family +2 per other represented family (+3/5/7/9). |
| K05 | Vigil of one | each weapon ID with >=2 copies any tier gains up to +50% family contribution and +15% D, proportional to share of equipped slots; normal pairs preserved, singles no bonus. |
| K06 | Tolling hour | Every 8s eligible simultaneous blasts +25% damage, +20% Area. Hex releases only accumulated amount without repeat multiplication; Black Hole after half pulses, armed Mines, Scarecrow after half duration; Turret/Drone unchanged, Mortar retains fuse; no extra resets/devices. |
| K07 | Overflow conduit | Snapshot unspent coins on wave entry; candidate +1 Power per 5 coins, max +35, fixed for wave. |
| K08 | Phantom Arsenal | Every four completed eligible ordinary actions, one S echo of another eligible weapon slot at 60% pre-crit base; ICD 0.5s; whitelist Sword/Fists/Revolver/Rifle/Sniper; no recursive echo or resource bypass; no charging without second eligible copy. |
| K09 | Overflowing Grail | Permitted excess Renewal x2, fruit x1 charge; threshold 6, base damage 24, charge gain cap 4/s, ICD 2s; candidate storage cap 12, wave-local; retain if no target. Heal first; no Leech charges. Target selection to specify. |
| K10 | Vigil Beacon | one movable beacon, radius6m, Armor+3 and devices attack 20% more often while hero inside; move after 5s outside, transfer ICD12s, no extra devices/cap bypass. |
| K11 | Sanguine Engine | Renewal stops ordinary healing, positive Renewal boosts Leech Rate budget candidate +5% per point capped +50%; eligible P leech at half efficiency under same shared hard budget. |
| K12 | Frostbite Resonator | Successful control marks +12% incoming damage for 3s, per-life ICD4s; no stacking or immunity bypass. Actual Shatter-window creation on immune bosses counts; rejected ordinary control attempts do not. |

### 4 Vows

| ID | Name | Effect and limits |
|---|---|---|
| B01 | Hollow crown | cap HP at 50% original maximum. Allowed excess healing +2 Power per HP, max+40, decay4/s after 3s delay. No Leech-at-ceiling charge. Incompatible K09. Hairshirt low-HP synergy deliberate. |
| B02 | Vow of the Glass Eye | Power+35 Reach+20, healing received x.4. Normal wave refill unchanged; suppressed healing not excess. |
| B03 | Vow of the Silent Forge | -2 weapon slots, +3 Relic capacity (net+2 after consuming own slot). At least one weapon slot; not offered to two-slot character. Player chooses weapons to sacrifice if needed. No sacrifice refund; all changes atomic or no deal. |
| B04 | Vow of the Hungry Crowd | more enemy pressure for additional resources; illustrative +25% spawn attempts, +20% shard reward, +15% enemy HP and speed. Numbers NOT approved, economy-dependent. More attempts do not guarantee more admitted/paid enemies. Protect reward-to-risk balance even at population cap. Carry fractional bonus-shard remainder across waves; no cap increase; ordinary paid lives only. |

---

# Appendix C — Weapon-specific mechanics (older design with Orbit fix; current 0.9.5 roster and numbers above govern)
## Melee

1. **Sword · stronger outer arc.** Melee ×1, 14 / 0.62 / 3.35. Sweep instantly toward primary, dot ≥0.2. Each visible centre at 75–100% of current reach takes ×1.5, closer hits stay full. Each copy chooses its own arc. Kite a front rank with Pace, cover the exposed rear with Warhammer. One planar scan with squared thresholds and one arc per swing.
2. **Spear · successive thrust damage.** Melee ×1.25, 18 / 0.73 / 4.7. Clip a forward strip of half-width 0.95 to reach. Resolve visible centres by increasing axial distance, stable on ties. Each accepted hit adds 20% of original damage to subsequent hits, up to ×2. Each thrust starts at zero. Good against columns, weak against flankers. Pair with Sword. Reuse a population-sized ordering buffer, skip immune contacts for progression.
3. **Warhammer · stationary shockwave.** Melee ×1.5, 24 / 1.05 / 3.7. Instant full circle with clearance per victim. Standing still charges each copy linearly to +50% in 1 s. Moving or swinging clears charge. Mobile hits retain base damage. Strong when surrounded, slow against ranged pressure. Armor helps hold ground. One timer per slot and one radial scan, no stun.
4. **Fists · third-hit uppercut.** Melee ×0.5, 6 / 0.28 / 2.1. Strike only the primary. Every third successful hit per copy deals ×2 with a short pulse. Preserve progress on immunity, target change or idle. No launch or character animation dependency. Rapid leech opportunities against elites, little crowd coverage. Pair with Warhammer. One counter and a pooled cue.
5. **Kick · collision damage.** Melee, 15 / 0.85 / 2.6. Kick one primary away up to 2 m over 0.25 s. Its first secondary collision deals half damage and ends travel. Copies cannot re-kick a displaced life until recovery. Strong in packs with Spear, poor against isolated heavies. Needs navigable displacement and one swept query per moving victim, stop at walls, no chain pushes.
6. **Orbit Blades · continuous orbital contact.** Melee, 8 / 0.45 / 2.2. Each copy sweeps one blade around the hero at fixed angular speed with a slot phase offset. Reach sets the tip orbit radius. Cadence limits repeat hits per life. A finite blade sweeps inward from the tip and still misses the inner disk. Sweep across frame gaps without catch-up hits.

## Ranged

7. **Revolver · independent cylinder and guaranteed last critical.** Ranged ×0.8, 11 / 0.26 / 10. Straight led shot at 29 m/s, first contact only. Each copy starts with six rounds. Spend one per admission even on a miss. Round six carries one guaranteed ×2 critical to actual impact with no critical draw, then a fixed 1.35 s reload replaces the normal interval. No reload interaction with other slots. Strong burst, downtime covered by Fists. Reuse direct pool, carry the flag past reload, estimate base damage only.
8. **Shotgun · overlapping pellets.** Ranged ×0.35, 5 / 1.05 / 6 per pellet. Centre five fixed rays on primary over 32°. Each pellet can hit the same life once. Copies own separate fans. A close target can take several pellets. If Kick pushes it away first, fewer pellets may connect. Snapshot all five first contacts before applying damage. Each pellet resolves separately within one attack cycle.
9. **Automatic Rifle · accelerating fire and overheat.** Ranged ×0.45, 6 / 0.32 / 10. Fire straight first-contact rounds. Reduce interval by 5% of base per successive admitted round to 60%, vent for 1.6 s after twelve. Clear heat after 1 s idle past readiness. Each slot shows heat building and venting independently. Strong sustained aim with Laser, vulnerable during vents. Store one heat count and timer, no catch-up volleys.
10. **Sniper Rifle · distance bonus.** Ranged ×1.5, 22 / 1.2 / 15. One straight shot at 42 m/s, +5% per metre actually travelled up to +60%. Each copy measures from its own logical launch, excluding muzzle offsets. Interception cuts the bonus. Strong at range with Scarecrow, weak under pressure. Sum swept distance to first contact. Two pooled shots per copy, 1 s timeout.
11. **Boomerang · outbound and return hits.** Ranged, 12 / 1.1 / 8. Travel at 19 m/s through primary to range or wall, then seek the moving hero once. One hit per life per leg, eight contacts per leg. Copies own one flight each. Kite a column with Pace, turns can miss. Clear and reuse the eight-life buffer on turn. Sweep each leg with a shared 2 s timeout. Retire on blocked return.
12. **Slingshot · ricochet power.** Ranged, 12 / 0.6 / 9. Launch at primary at 24 m/s. Each of at most two world bounces adds 35% of base. Stop on first actor, range exhaustion or 1 s timeout. Three pooled shots per copy. Strong by walls with Black Hole, unreliable in open space. Reflect using sweep normal, offset from walls and retire on degenerate corner contacts.
13. **Mortar · marked delayed blast.** Ranged ×1.4, 28 / 1.4 / 12. Mark the primary's ground point for 0.8 s, then burst once within 2.5 m even if the primary dies. Strong with Frost Lantern, mobile targets escape. Two pooled marks per copy, validate floor and scan once per detonation.

For entries 8–13, use 0.09 m sweeps for direct contact. The playable court border and solid scenery stop motion. Shotgun and Automatic Rifle resolve immediately. Only the original straight segment of a live Sniper Rifle shot, Slingshot stone or outbound Boomerang can cover its intended life, at base damage after armor. No reservations for extra contacts, bonuses, return, ricochets or Mortar marks.

## Elemental

14. **Chain Lightning · sequential jumps.** Elemental, 10 / 0.85 / 8. Strike primary then up to three distinct visible neighbours within 4 m of the last contact, 0.1 s apart. Each copy keeps four life keys. Continue from the last point after a kill, stop at gaps. Strong in clusters with Black Hole, weak alone. One scan and beam per hop.
15. **Laser · sustained focus.** Elemental ×0.6, 6 / 0.24 / 8. Maintain a visible primary while valid. Each consecutive tick adds 10% of base up to +80%. Reset on obstruction, loss or changed life. Copies hold independent beams. Strong on bosses with Scarecrow, slow to switch. Reuse a line and check clearance at tick time.
16. **Frost Lantern · freeze and shatter.** Elemental, 10 / 0.7 / 5. Pulse a 90° cone. Three Lantern contacts within 3 s freeze for 0.5 s. Another Lantern hit during that window shatters once for double damage. Copies share victim buildup and a 3 s recovery. Immune bosses take the bonus without immobilization. Sets up Mortar, weak against dispersed enemies. Bound frost state to active lives, use timestamps and pooled cues.
17. **Sticky Slime · transferring periodic damage.** Elemental ×0.5, 7 / 0.5 / 7. Attach one blob per copy, tick up to six times. On death transfer remaining ticks once to a visible neighbour within 3 m using the last point. Retire on recycling or no neighbour. Strong attrition with Laser, weak between packs. Store target life, timer and tick count, no repeated search while attached.
18. **Hex Totem · delayed damage storage.** Elemental, 10 / 2 / 8. Mark a 2.2 m disk at primary for 1.5 s. Each copy adds 15% of actual direct HP lost there to other weapons, capped at twice its own damage. Release base plus stored amount once. Exclude all totem releases and secondary damage. Strong with Fists, weak on moving packs. Needs bounded attribution at damage resolution, one accumulator per mark, no hit log.
19. **Black Hole · inward pull.** Elemental, 12 / 2 / 8. Place one 3 m field per copy at primary for 1 s, pulse inward every 0.25 s, damage once on collapse. Limit total displacement to 1.5 m per victim across overlapping fields and require recovery. Strong with Mortar, little control over elites. Needs navigation-safe steps, bounded scans and no wall crossing.

### Elemental rules in Vigil 0.6.5.3

- All six use Elemental (internal `Arcane`), including Hex Totem at the original ID 6. The shared Hex Totem definition and other modes retain their existing behavior. See [save IDs](SAVE_FORMAT.md).
- Primary selection uses normal Overkill Prevention. No elemental effect enters the pending ledger. A valid Laser focus and attached Slime bypass acquisition. Each Chain can have one sequence in progress. Each Totem or Black Hole has one field. Wait for a free slot without spending readiness.
- The initial lightning contact, Laser ticks, Lantern hits and Black Hole collapse are direct hits. Lightning jumps, periodic Slime ticks and Totem releases resolve armor and immunity once with ordinary kill credit, no critical or leech rolls and no Totem contribution. The old Tome bounce retains its own hit rules and cannot feed storage. A Totem counts the actual HP delta per direct victim inside its disk, including killing blows, until expiry. Round accumulated damage once at release. The cap uses the placing copy's scaled damage.
- Slime ticks on attachment and then on its own scaled interval. Rejected ticks consume one of six. Transfer preserves the next due time. A new life cancels the link. Laser resets even between ticks when a target leaves sight or range.
- Frost uses the last two accepted contact times. The next Lantern contact inside the shatter window deals ×2 before a single critical and armor roll, consuming the window. Freeze lasts 0.25 s on elites. Bosses expose a 0.5 s shatter window without stopping. Recovery ends 3 s after the original window, even on early shatter.
- Pull at 0.25, 0.50, 0.75 and 1 s, at most 0.375 m per step (0.1875 m on elites). A victim's first safe step opens a 1 s travel budget of 1.5 m (0.75 m on elites), followed by 1 s recovery. Skip frozen victims, bosses, obstructed lines and unsafe steps. Check court margin, sampled floor, NavMesh ray and solid clearance before moving the agent. Collapse deals disk damage independently of movement.

## Engineering and unconventional

20. **Turret · stationary autonomous fire.** Engineering, 10 / 0.55 / 7. Deploy at a clear floor point beside the hero for 6 s. Each copy owns one fixed turret firing from its own nearest-visible query. Strong guarding Mines, stranded by fast movement. Validate placement, use existing projectile pool and scan only when ready.
21. **Mines · movement trail.** Engineering, 18 / 1 / 2. Leave a mine after 2 m of actual travel and cooldown. Arm after 0.3 s, trigger on proximity for one radial blast. Three per copy, recycle oldest after 8 s or at cap. Strong while kiting with Pace, idle while stationary. Sample ground and poll proximity at 5 Hz, no mine chains.
22. **Collector Drone · pickup-powered shots.** Engineering, 15 / 0.5 / 8. Five collected shard units charge one nearest-target shot. Each copy banks at most two shots. Observe physical pickups once, exclude bank matching, income and XP, never spend currency. Strong with Magnet, starved on lone bosses. Needs one pickup notification and pooled shots, consume only on admission.
23. **Scarecrow · divert attention.** Engineering, 12 / 5 / 5. Place a decoy on clear floor toward primary for 2 s. Distract up to six ordinary enemies in range and burst once on expiry. Each copy owns one decoy. No retarget of committed attacks, bosses or recovering lives. Protects Warhammer, weak against elites. Needs expiring target overrides and bounded path refreshes.
24. **Frying Pan · reflect hostile shots.** Melee, 14 / 0.8 / 3. Sweep a frontal semicircle toward the nearest incoming shot, otherwise strike primary. Convert at most one incoming projectile to a secondary return toward its shooter using own damage. Copies cannot claim the same shot. Good against volleys with Armor, modest against swarms. Needs atomic pool transfer, life check and no re-reflection.
25. **Snowball · kill growth.** Ranged, 10 / 0.65 / 8. Launch a first-contact ball at primary. Each confirmed direct kill adds 10% of initial size and damage to that copy's next launches, capped at five increases per wave. Slingshot can soften targets or take the lethal hit and deny growth. A fresh boss offers little opportunity to grow. Snapshot bounded radius and damage on admission, credit one owning slot on death and reset at cleanup.

### Engineering rules in Vigil 0.6.5.4

- The four entries use Engineering ×1 after the tier multiplier on base damage, with no Power multiplier. Reach affects targeting and attraction. Mine and burst radii stay fixed. All four deal primary direct damage, including both explosions. Resolve critical, armor and leech normally, store actual HP lost in active Hex Totems and use the standard kill path. Only admitted straight shots can cover a target. They use 29 m/s led flight and the friendly pool.
- Validate a 0.35 m court margin, nearby NavMesh floor, unobstructed NavMesh ray and solid clearance. Turret tries 1.35 m along its slot direction then opposite. Deploy even without enemies, fire from the fixed base when ready, retire after 6 s and wait 0.5 s before trying again. A failed shot retains firing readiness. An admitted shot can finish after retirement.
- Mines count planar distance during the motor step only. Cap progress at 2 m and place at the current foot position on a moving step once ready. Reset only on placement. First poll at 0.3 s, then every 0.2 s for a visible enemy within 2 m. Remove before one 2 m burst. Replacement and 8 s expiry are silent.
- Each drone follows its slot and aims from its own planar position. At physical collection, add the ground stack once per copy up to ten units, ignoring overflow. Spend five units on admission. Bank matching, rewards, XP and the player's balance never supply charge. A drone alone starts empty and needs another damage source for the first pickups.
- Place one Scarecrow 1.65 m toward the primary. Claim up to six nearest visible ordinary lives within scaled range of the decoy once, breaking ties in roster order. Skip champions, committed shots, existing claims, frost and pull windows including recovery. Hold the claim for up to 2 s and block reacquisition until 4 s from placement across all copies. No new ranged windup during distraction. Contact damage remains live. Freeze can stop pursuit and safe pulls can move a distracted agent without changing its target. Resume pursuit on invalidation or expiry, respecting freeze. Normal expiry alone triggers one 2.5 m burst. Reuse the existing 0.23 s path cadence with immediate refresh on target changes.
- Timers use scaled wave time. Cleanup discards devices, charge, travel and target state without damage. Artificer opens with Turret, Mines and Scarecrow. **More Arms** retains Hex Totem, Black Hole and Mortar. Collector Drone requires shop acquisition in new runs.

### Final group rules in Vigil 0.6.5.5

- Kick resolves direct damage first. An eligible survivor of the hit travels at 8 m/s for up to 2 m (elite 1 m). Shared recovery lasts through the planned end plus 1 s. Skip bosses, committed shots and active or recovering freeze, pull, distraction or Kick. New freeze interrupts travel. Pull and distraction wait for Kick recovery. Sweep at shot height with agent radius, ignore self and stop at first valid contact. Require a clear court, NavMesh and solid step as for Black Hole. A blocked step stops in place. Apply half the scaled pre-critical damage, rounded once to at least one, to the other victim only.
- Orbit Blades use the slot direction for initial phase, 360°/s, 0.28 m base contact radius scaled by Area and scaled Melee reach for the tip orbit. Sweep the tip, middle and heel of a 0.96 m radial span. The base heel can reach a touching Wretch on its pass. Greater Reach moves all three paths outward. Interpolate only the current motor step and split movement into 12° arcs, up to 30 segments per update. Test initial overlaps and swept contacts on clear segments with line of sight to each victim. Each blade keeps up to 32 life keys with its own repeat deadline. One direct hit per eligible life per update, no catch-up damage.
- Frying Pan faces the nearest approaching shot within melee reach with a living original shooter, matching life and clear paths from hero to shot and shot to shooter. Claim only after securing friendly capacity. Launch from the interception point at the shooter's current aim point with the hostile speed, radius and nominal range (8.6 m/s, 0.14 m, 16 m). First actor or solid wins. Only hostile slots are eligible. On failure keep the hostile shot and use normal primary selection. The 180° swing deals direct damage even when reflecting.
- Kick collisions and Pan returns use secondary rules with armor, immunity, kills and drops, without criticals, leech, chains or Totem storage. Only admitted returns and Snowballs can contribute pending damage in this group. Check intended life, straight path, world clearance and armor with the launch snapshot.
- Snowball uses three reusable flights per copy, 24 m/s, scaled range, 1 s timeout and 0.16 m base radius. Each direct projectile kill adds 10% of the original scaled damage and radius to future launches, up to five times (0.24 m). Killing an intercepting enemy also counts. Snapshot both values before flight, including collision and visual diameter. Reset on wave exit.
[Obsolete pre-D09 starter note omitted; use the current calling table.]

---

# Appendix D — Enemy and wave design (0.7.7 baseline)
## Shared combat rules

### Reading the roster

Each entry inherits the spawn, control, damage and cleanup rules here. Times are seconds of unpaused play, distances are metres on the court plane and speeds are m/s. Disc, patch, aura and refuge sizes are radii. Lane and beam sizes are full widths. HP, pursuit speed and damage use the current wave inputs (`../Assets/_Game/Gameplay/Vigil/VigilBattle.Court.cs`; reference not included in this snapshot). For wave **w** and danger **d** use the following conventions.

- **H** = 7 + 2.35w + 0.16w². **E** = 85w for an elite. **B** = 10,500 for a boss. Multiply the given HP input by (1 + 0.14d) × 1.13^max(0,w−20), round once and keep at least 1 HP. Check finite range before conversion in deep Endless.
- Multiply listed walking speeds by 1 + 0.022 min(w,30) + 0.03d. Explicit attack speeds, warning lengths and movement trails stay independent of this multiplier.
- **D** = (3 + 0.60w) × (1 + 0.10d). **S** = 1.45D for a special. Round each final damage value up once. **Contact** means D within 0.98 m, continuous while mobile or holding position, with no separate windup or recovery. The visible closing body is the cue. Only entries naming contact use it. No incidental contact during new committed attacks or exposed recoveries.
- A cycle returns to the stated movement after recovery. New windups start no earlier than 1 s after spawn. Contact begins on active bodies only, never on a spawn marker. Recovery bars another attack and leaves the body vulnerable. It may move only where specified. A locked warning fixes the shown point, direction or sweep. Each pulse, pass or marked hit can attempt damage once per victim unless explicitly periodic. No hit on the warning itself.
- Complexity estimates describe dependencies. **Low** uses an existing loop, **medium** adds a local condition or shape, **high** coordinates travel, multiple lives or phases. Shapes and silhouette accents are simple placeholders on existing visual stems. Distinguish source, outline, filling warning, solid active shape and fading recovery by geometry and motion as well as tint. Keep safe gaps visible at play scale. No final art or animation timing dependency.

### Movement and damage

- Leave a continuous, visible escape path inside the navigable court. Account for the player's radius, actual Pace, slows, walls, nearby bodies, existing shots and committed areas. Allow reaction time before travel. Check that the player can reach a safe position before activation and stay clear through the attack. Stagger starts, open a gap or skip an unsafe attack. If movement invalidates a locked shape, shorten or cancel it without redirecting it. Never rely on passive dodge, immunity frames, a kill, a particular build or manual aim. No push, pull, stun or forced movement of the player.
- Keep melee access. Ranged bodies hold or pause instead of retreating indefinitely. Leave a contact-free approach during special recoveries. Allow automatic short-range attacks to connect from the safe side. Do not surround a recovering special with fresh support.
- Keep Hit and PrimaryFrom (`../Assets/_Game/Gameplay/Vigil/VigilBattle.cs`; reference not included in this snapshot), shared armor, passive dodge and 0.55 s hero immunity. Preserve independent slot cooldowns, models, range, sight, hit categories and secondary targeting. **Overkill Prevention** still prefers the nearest visible eligible alternative if pending damage covers the nearest life, then falls back to that nearest target. No role priority. Remove invalid, missed or expired reservations. Recheck coverage after healing, burrowing or protection changes. Count only damage reasonably expected to land, using the lower protected value when the incoming side is uncertain.
- For frontal protection, compare facing at impact with the direction toward the source. Use the incoming path for a projectile, the striking origin for melee and the blast centre for an area. An origin at the centre or a lingering tick without direction deals normal damage. Reduce damage only inside the displayed arc, after critical calculation, with at least 1 damage for a positive hit. No reflection or family immunity. Store only actual direct HP loss for Hex Totem.
- Straight hostile shots use ArrowPool (`../Assets/_Game/Gameplay/Combat/ArrowPool.cs`; reference not included in this snapshot) settings of 8.6 m/s, 16 m total travel and 0.14 m radius. Respect walls and the existing 72 hostile slots. Drop rejected shots without retry or a denser replacement pattern. Preserve Frying Pan's single eligible return, original shooter life check, free friendly slot and secondary damage. Ground marks, rings and beams are not shots. Share proven collision and presentation helpers where suitable. Player weapon targeting, growth, damage and lifetime rules do not automatically apply to enemies.

### Control profiles

Each roster section assigns one profile for all four controls. Entry-specific exceptions take precedence. Resistance affects control only. Keep Kick damage, Black Hole collapse, Lantern shatter and Scarecrow burst where the life can take damage.

| Profile | Freeze | Pull | Kick | Scarecrow |
|---|---|---|---|---|
| Ordinary | Three Lantern hits within 3 s stop for 0.5 s | Up to 1.5 m | Up to 2 m | Eligible for 2 s redirected pursuit, no new attack |
| Elite | Stop for 0.25 s | Up to 0.75 m | Up to 1 m | No lure |
| Boss | Never stops, retains 0.5 s shatter window | No movement | No movement | No lure |

Keep frost and pull (`../Assets/_Game/Gameplay/Vigil/VigilBattle.Elemental.cs`; reference not included in this snapshot), Kick (`../Assets/_Game/Gameplay/Vigil/VigilBattle.Contact.cs`; reference not included in this snapshot) and lure (`../Assets/_Game/Gameplay/Vigil/VigilBattle.Engineering.cs`; reference not included in this snapshot) locks shared across slots per life. Shatter doubles the next Lantern hit in the window and releases early. Keep frost recovery to scheduled end + 3 s, pull's 1 s travel budget then 1 s rest, Kick's safe sweep with one secondary collision and travel time + 1 s lock, and the six-target lure with 2 s recovery. Kick and lure reject existing lure and shared control recovery. Frost can interrupt Kick. Pull rejects freeze and Kick lockout. Lure can coexist with frost or pull.

Committed shots already reject Kick displacement and lure. Preserve Archer's locked direction, moving origin and deferred release on thaw. For new attacks, reject Kick displacement and lure from lock through active travel or impact. Where the profile permits a stop, freeze suspends the actor and its new attack clock with the warning visible. Pull may move it before lock or during recovery. During a locked new action suppress pull travel to keep the warning accurate. Independently released shots and fields keep their own clocks. A lure suppresses new support casts too. Revalidate safety on resume. Never replay elapsed attacks in a burst.

### Admission, recycling and cleanup

- Use ArenaCourt (`../Assets/_Game/Gameplay/Survivors/Arena/ArenaCourt.cs`; reference not included in this snapshot) readiness, containment, sampling, complete paths and safe movement steps. Wave spawns use the existing 7–11 m band with up to 12 placement attempts. For children and summons use nearby reachable ground around the source, or the marked replay start for Echo. Recheck all placements on activation, clear of the hero, occupied space and reserved exits. A failed search spends its interval. Specials take the first successful placement and one HUD slot. Keep their identity distinct from an ordinary Brute. Never reuse the tracked special as support.
- Count every active life and reserved place toward **32**, including both Twins, airborne, burrowed or temporarily off-mesh lives, children, summons and shadow. Reserve before creating a group and release unused places immediately. Keep a valid ground anchor for travel. Stop at obstacles, never jump walls, and fall back to the last safe point without impact on invalid travel. Retire an unrecoverable life without rewards. Reuse inactive same-role bodies with the correct visual bindings. Bound retained pool growth across roles and measure it separately from active count.
- Tie delayed work, hit history, claims, partners and visual ownership to the actor and Health.Life (`../Assets/_Game/Gameplay/Combat/Health.cs`; reference not included in this snapshot). On death or recycle cancel unfinished actions, remove attached warnings, clear links, modifiers, control and reservations, then reset paths, facing, timers and presentation before rearm. Released shots may finish their finite flight without acquiring a new owner. Retire other owned hazards on source loss. On wave exit clear all projectiles, fields, recorded paths, pending children and effects before the next wave. Recycling never triggers death mechanics.
- Use the existing v1 shop checkpoint (`SAVE_FORMAT.md`; reference not included in this snapshot) and VigilRun streams (`../Assets/_Game/Gameplay/Vigil/VigilRun.cs`; reference not included in this snapshot). Keep IDs, offers, locks, progression and balances intact. Reconstruct the next wave from saved inputs. No mid-wave state or Snowball growth in saves. Preserve existing draw order for unchanged paths, including tree placement on stream 1, hits on 2 and drops on 3. Isolate new formation and selection draws from these and from reward and shop rolls. No retry rerolls on resume.

### Death and reward policy

Resolve one lethal transition per life in deterministic hit order. Validate victim generation and any live source references before applying damage. A released projectile carries its own damage snapshot. Retire links and pending damage even for unpaid deaths. Use the following provisional attribution rules.

| Lethal event | Run kills | Shards and other loot | Snowball |
|---|---:|---|---|
| Player kills a normal wave body, including either Twin, a Splitter parent or a Bomber before detonation | +1 | 1 shard and existing ordinary crate or fruit roll | Only the directly lethal Snowball slot grows |
| Player kills an elite or boss | +1 | 12 shards and guaranteed crate under the existing special rule | Same direct-slot rule |
| Bomber detonates or enemy damage kills another enemy | 0 | None, no loot roll, even after prior player damage | No growth or assist |
| Any kill of a split child, summoned body or Echo shadow | 0 | None, no loot roll | No growth |
| Expiry, invalid placement, recycle, timeout or wave cleanup | 0 | None | No growth |

Player secondary and periodic kills on eligible lives still pay once. Snowball (`../Assets/_Game/Gameplay/Vigil/VigilBattle.Ranged.cs`; reference not included in this snapshot) keeps +10% size and damage per own eligible direct kill, capped at five increments per slot per wave. Enemy damage grants no player critical, leech, totem storage or on-kill trigger. Generated bodies accept normal player hits and their existing damage interactions. They cannot split, summon or create more rewards. Never convert unused spawn capacity to loot. Bank loose shards only on survival, redeem through physical pickups under existing coin and XP rules, and charge Collector Drone on physical amounts only.

## Ordinary enemies

All twenty use the Ordinary profile and ordinary placement unless specified. Each entry names any extra state to retire in addition to shared cleanup.

### Group A — Basic enemies

Accepted in 0.7.5.1. The Endless Champion still shares a Brute body and retains its contact and volley. All production boss waves use phased bosses.

#### 1. Wretch · preserve

**H · 2.70 · contact · low.** Baseline crowd pressure. Spawn singly or in packs, pursue continuously, turn with the path and resume after control. No ranged attack or additional commitment.

Leave space ahead and curve around the leading edge. Aligned packs feed Pike and Chain Lightning. Use the existing Wretch silhouette and movement cue. Reuse pursuit and contact, clearing the destination on return.

#### 2. Guard · rework

**1.9H · 2.35 · contact · medium.** Screen for a group. Approach with a visible 120° front arc, turning at most 75°/s. Reduce frontal damage by 45%. Facing follows that limit even when the target crosses behind. Lose protection while frozen or being kicked, then resume turning from the displayed facing.

Pass close across the front and circle behind. Boomerang can hit the rear on return and Mines can detonate behind the Guard. Show a Guard with a broad front plate and an open rear arc. Spawn ahead of allies when grouped. The arc follows the displayed facing. Pending shots count 55% of base damage rounded per hit before armor, even during a temporary interruption.

#### 3. Stalker · preserve

**0.86H · 4.60 · contact · low.** Fast continuous pursuit breaks long stationary attacks. Join from a clear approach, close directly without a dash, then repath normally after a miss or control.

Turn early around a pack to separate the faster body. Orbit Blades and movement-laid Mines intercept its approach. Keep the narrow green Wretch and quick stride. Reuse contact and reset the speed override on return.

#### 4. Brute · rework

**4H · 2.25 · 1.7D slam · medium.** Slow area threat. Pursue to 2 m, plant and lock a 2.6 m disc for 1 s, strike once, then rest for 1.6 s. No contact while approaching. Use a valid footprint with space to exit.

Step beyond the rim and return during recovery for Fists or a stationary Maul charge. Use the enlarged Guard, raised arms and a filling disc that collapses at impact. Check the hero centre once against the locked rim with a clear path at impact. Clear the mark on loss.

#### 5. Archer · preserve

**1.2H · 2.50 · contact and D per shot · low.** Single-shot pressure. Pursue, hold below 7 m with clear sight, resume if blocked. Aim below 12 m after the first second, lock direction for 0.48 s and release one shot from the current origin. Aim starts are 2.7 s apart with no extra recovery pose.

Strafe across the aim line, then close between shots. Frying Pan can return a shot and Mortar can punish the hold. Keep the Hunter, warning and forward cue. Use normal ranged placement, existing fire clock and hostile pool. Clear aim and warning on reuse.

#### 6. Hexer · refine

**1.6H · 2.90 · contact and D per shot · medium.** Force a choice of lanes. Use Archer's approach and hold distances. Plant and show three rays at −25°, 0° and +25° for 0.8 s. Fire once along each ray, then resume spacing for 2.2 s. Defer if the fan has neither a traversable gap nor a clear outside route.

Move through a widening gap or around the outside ray. Pan covers one shot. Laser can maintain focus through the planted cast. Place with room for spread. Use the tall Hunter and forked warning. All three rays share the locked origin and disappear together. Resume contact with normal spacing after release.

### Group B — Mobile enemies

Accepted in 0.7.5.2 (`../Reports/EnemyDiversity/ENEMY_DIVERSITY_0_7_5_2.md`; reference not included in this snapshot).

#### 7. Charger

**1.7H · 2.85 · 1.35D per pass · medium.** Cut across a route. Approach to 8 m, stop and lock a 1.2 m wide lane for 0.9 s. Rush straight up to 7 m at 11 m/s, stop at the first obstruction or boundary and recover for 1.5 s. No steering or repeated hit along the pass.

Step sideways, then follow to the stop for a Shotgun volley. Place facing an open lane. Use a low wedge on a Guard and a striped lane with an end bar. Add a swept travel check and clear the endpoint and pass hit flag.

#### 8. Leaper

**1.4H · 3.10 · 1.25D landing · high.** Cross a pack to break a static position. Approach within 7 m, mark a fixed 1.8 m disc for 0.75 s, vault over bodies for 0.55 s, land once and rest for 1.4 s. Require a clear court route and valid landing. Only the visual rises. The moving ground projection stays damageable and counted. Freeze pauses travel and its marker.

Walk out of the mark and pass back after impact. Mines at the old position punish the landing. Use a crouched Wretch, dotted arc and contracting target. Add crowd traversal with retained ground checks. Release the landing claim and reset height and avoidance on abort.

#### 9. Orbiter

**1.1H · 3.50 · D per shot · medium.** Change the angle of ranged pressure. Approach a 5–7 m band, move tangentially and reverse at a blocked step. If trapped, hold. Every 3 s stop for a 0.65 s locked single ray, fire, rest 0.7 s and resume the arc. Never back away through a wall.

Cut across the circle and close during the stop. Turret lanes catch its sideways movement and Pan can return its shot. Start where a tangent is available. Use a Hunter with a side fin and curved foot cue. Add local tangent selection to Archer fire and reset direction on reuse.

#### 10. Burrower

**1.8H · 2.80 · 1.2D emergence · high.** Approach from a new angle. Start surfaced for at least 3 s. Sink over 0.6 s, travel underground at 4 m/s for at most 1.5 s along a valid path, then lock a 1.6 m emergence disc for 0.9 s. Surface with one hit, rest 1.5 s and pursue for at least another 2.5 s before diving again.

Follow the visible trail, leave its tip and step back for Fists or Laser. Use a low shell, continuous chevrons and a rising ring. While below ground exclude it from targeting, hits and all four controls, free pending coverage and break links. Keep existing effect expiries running. On path failure surface harmlessly at the last valid point with full exposure time. Spawn only on connected ground. Clear trail, hidden state and marker on exit.

### Group C — Territory control

Accepted in 0.7.5.3 (`../Reports/EnemyDiversity/ENEMY_DIVERSITY_0_7_5_3.md`; reference not included in this snapshot).

#### 11. Bomber

**0.9H · 3.20 · 1.5D blast · high.** Break a formation. Close to 2 m, stop, lock a 2.5 m disc and light a 1.25 s fuse. At expiry resolve one blast against the hero and other enemies in the clear footprint, then consume the source without recovery or loot. Death before expiry cancels the fuse. No death explosion or instantaneous chain. Use stable victim order and never let this blast finish a special, leaving at least 1 HP.

Lead it near a pack and step out. Killing it early with automatic fire trades friendly fire for a paid kill. Space spawns so exits remain open. Use a round Wretch and shrinking fuse ticks. Add enemy attribution and one detonation flag. Retire the fuse before resolving victims.

#### 12. Weaver

**1.3H · 3.00 · contact, zero zone damage · medium.** Limit repeated routes. Pursue and every 3.5 s mark the ground just vacated for 0.65 s. Leave a 1.5 m patch for 3 s and continue moving. One live patch per Weaver. Slow player movement by 20% only inside, without stacking, immobilization or alteration of saved Pace. Clear on exit from the last patch.

Take a wider loop and let the patch expire. A pulled Weaver moves away from its released patch and remains vulnerable to Black Hole. Use a trailing ribbon and hatched disc. Spawn away from narrow exits. Add bounded occupancy and remove the patch and its movement modifier together.

#### 13. Lobber

**1.5H · 2.40 · 1.3D impact · medium.** Dislodge stationary builds. Move to a clear position within 10 m, hold and mark the player's current point for 1.3 s. Strike a fixed 1.9 m disc once, recover for 2.4 s and reacquire. One outstanding mark per life. Reject blocked ground or an unsafe exit.

Walk out and circle toward the caster. Its hold suits Mortar and a close Maul charge. Pan cannot return a ground impact. Place with a clear line to the target area. Use a Hunter with a high crest, arc cue and filling reticle. Reuse Brute's disc timing at a remote point and retire the mark on interruption.

#### 14. Pulsar

**2H · 2.20 · 1.15D per ring · high.** Interrupt wide circles. Approach within 6 m, plant and show inner and outer limits for 1.1 s. Expand a 0.5 m thick band from radius 2 to 7 m at 3 m/s, then rest 2 s. Keep the centre safe throughout. Test the swept band once per player and stop each segment at cover.

Move inside before release or beyond the outer rim. Fists and Orbit Blades can stay near the centre. Admit only where a safe side is reachable. Use a concentric drum silhouette and moving annulus. Add finite ring collision and clear radii and hit memory on return.

### Group D — Support and population

Accepted in 0.7.5.4 (`../Reports/EnemyDiversity/ENEMY_DIVERSITY_0_7_5_4.md`; reference not included in this snapshot).

#### 15. Splitter

**1.6H · 2.65 · contact · high.** Leave a smaller pursuit problem after death. Pursue like a Wretch. On actual death, including enemy damage, show two adjacent spawn outlines for 0.8 s. After releasing the parent slot, reserve two safe places together or cancel the split. Spawn two smaller Wretches at 0.4H, 3.10 and 0.6D contact, active only after materialization. No second generation or extra drops.

Keep walking past the outlines so the children line up for Pike or a returning Boomerang. Use a bifurcated shell and two small silhouettes. Both children use Ordinary control. Add a single consumed death event with fixed points independent of parent reuse. Cancel pending births on wave exit and clear child status on recycling.

#### 16. Mender

**1.2H · 2.55 · zero attack damage · medium.** Extend one ally's life. Follow the nearest injured ordinary wave ally within 6 m, otherwise approach the hero. Within 4 m lock one visible recipient for a 0.9 s tether, heal up to 10% of its maximum HP and recover for 3 s. Limit to three casts per Mender and 20% total restoration per recipient life across all Menders. Never exceed max HP. Exclude self, other Menders, specials and generated bodies. Cancel a lost, hidden or distant recipient without retargeting or refunding a cast.

Draw the pack away or curve toward the tether. Kick or pull on the recipient can break range. Chain Lightning crosses the group. Use a marked staff and pulsing dotted line. Place behind an ordinary group. Add a life-bound heal budget and clear both tether and counters on recycle.

#### 17. Beacon

**1.5H · 2.60 · zero attack damage · medium.** Accelerate approach without changing attack timing. Follow a nearby group or pursue alone. Light a 4 m aura over 0.8 s, sustain it while moving for 4 s and go dark for 2 s. Grant +15% walking speed to ordinary allies inside, excluding Beacons. Apply once across all sources. No effect on specials, forced travel or projectiles.

Draw faster bodies past the edge and loop back. Black Hole can separate the source from its group. Show a raised pennant and dashed radius. Place beside allies. Derive the bonus from current coverage each step. Remove it immediately on departure, source loss, freeze or lure and clear the aura clock on reuse.

### Group E — Unusual enemies

Accepted in 0.7.5.5 (`../Reports/EnemyDiversity/ENEMY_DIVERSITY_0_7_5_5.md`; reference not included in this snapshot). All 20 ordinary identities are eligible in production.

#### 18. Ricocheter

**1.4H · 2.45 · D per shot · high.** Pressure a route beside cover. Use Archer spacing. Plant for 0.9 s and show the direct path and first reflected leg. Fire one visible shot with at most one wall bounce, then recover for 2.5 s. Preserve total range and speed across both legs. Retire on hero contact, the next obstruction, ambiguous corner or exhausted distance.

Move across both shown legs or close behind the firing line. Pan may return an eligible approaching shot from either leg as a normal return with no further bounce. Prefer a valid wall lane, allow a clear straight shot. Use a split-fin Hunter and kinked line. Extend hostile sweeps only where needed. Clear bounce count and shooter life on shot retirement.

#### 19. Conduit Twins

**1.1H each · 2.70 · 1.15D beam, survivor contact · high.** Divide a route briefly. Reserve two distinct contiguous court positions 3–6 m apart together or skip both. Approach on either side, stop with clear separation of 2–7 m and show a dotted link for 1 s. Energize a 0.45 m wide segment for 1.2 s, hit once and rest 2 s before moving. No link through cover.

Walk around an endpoint. Chain Lightning can reach the partner. Each body takes Ordinary control independently. Lure or freeze before lock prevents pairing. Freeze during a link cancels it into recovery for both. Death or loss of either endpoint immediately removes the beam. The survivor resumes ordinary pursuit with contact after recovery and never relinks. Use matching half-rings and distinct dashed and solid lines. Add reciprocal life checks and clear both references on loss.

#### 20. Thornback

**2H · 2.50 · contact and 0.85D per shot · medium.** Punish standing still under automatic fire. Pursue until a surviving damaging hit arrives while ready. Stop, show six fixed radial rays for 1 s, fire once and rest 1.3 s. Start a shared 4 s cooldown at trigger across all attackers, slots, pellets, periodic ticks and enemy hits. Ignore triggers during control, commitment, recovery or cooldown. No queued retaliation or death burst.

Walk into a gap or move outward along its centre. Automatic Rifle and Sticky Slime cannot stack bursts. Pan can return one shot. Place with space for radial exits. Use an expanding spine silhouette and separated spokes. Reuse fan shots, clearing the trigger clock and spokes per life.

## Elites

Accepted in 0.7.6.1 (`../Reports/EnemyDiversity/ENEMY_DIVERSITY_0_7_6_1.md`; reference not included in this snapshot).

Use the Elite profile and the single special opener on waves 5, 10 and 15. Each develops an ordinary pattern. No extra Champion alongside it. Take one special slot and clear its HUD and pattern state on exit. Supporting enemies use their own profiles.

### 1. Executioner

**E · 3.20 · 1.4S per pass · medium.** Extend Charger to two passes. Approach within 8 m, warn for 0.95 s, charge up to 7 m at 12 m/s, stop even on an early obstruction, then pause 0.5 s and mark a new lane for 0.95 s. After pass two or an unsafe follow-up expose for 2.5 s.

Sidestep each fresh line and follow the second stop for Fists or Maul. Use paired shoulder fins and one bar per remaining pass. Require room for the first lane. Reuse Charger sweeps and reset sequence index and pass hits.

### 2. Bastion

**1.2E · 2.35 · 1.6S cone · medium.** Extend Guard. Pursue behind 55% frontal reduction over 140° at 60°/s. Within 3 m lock a 110° cone of length 3.6 m for 1.15 s. Strike once and drop protection for 2.3 s before turning again.

Circle behind the cone or leave its tip. Boomerang can strike the rear and Shotgun can close during exposure. Use a wide shield slab and opening fan. Place on ground with a side exit. Combine Guard's impact rule and Brute's timing with a cone check. Reset shield and cone together.

### 3. Artillerist

**0.95E · 2.50 · 1.2S per impact · medium.** Extend Lobber. Move within 10 m, plant and mark three distinct 1.7 m discs in sequence, 0.65 s apart. Each position locks when marked and impacts 1.3 s later. Skip overlaps that would close the exit. Rest 2.5 s after the last impact.

Move in an arc toward the caster, then stop for Laser or Maul. Use three numbered pips and time-ordered filling discs. Require open ground. Reuse Lobber marks with a bounded sequence and clear outstanding impacts on loss.

### 4. Hive Mother

**1.1E · 2.30 · zero direct damage · high.** Extend Splitter's limited offspring into timed groups. Approach within 7 m, show up to three valid birth points for 1.2 s, then release the weaker Wretches from Splitter's entry. Rest 3 s and reposition for at least 2 s. At most six live offspring and three groups per life. Spend a failed group without catch-up. Pursue without further casts when exhausted.

Move away from the birth points and turn back through the group for Pike or Chain Lightning. Use a clustered shell with one light per available group. Reserve within the support quota, never on the hero. Clear pending births and retire remaining brood without credit on source loss.

### 5. Wheelwarden

**E · 2.45 · 1.25S per sweep · high.** Extend the Twins' beam around a fixed hub. Approach within 6 m and plant. Show two opposite 0.45 m spokes, rotation direction and safe centre for 1.3 s. Sweep from 1.9 to 5.5 m radius through 120° over 2.5 s. Stop at walls, allow one hit across both spokes, then rest for 2.5 s.

Move inside the hub or beyond the tips before rotation. Orbit Blades can stay close. Use a wheel crest with arrowheads. Require accessible inner and outer routes. Add swept angle to beam collision and retire both spokes on interruption.

### 6. Echo

**0.9E · 3.00 · contact at S within 1.45 m while pursuing · high.** Extend pursuit and limited spawning. Record the last 3 s of player ground positions at 0.2 s intervals in a bounded wave-local buffer. After a full history, stop and preview that fixed trail for 1 s. Create at most one destructible shadow at the oldest safe sample. Replay the trail once over 3 s at recorded speed, capped at 8 m/s, striking for D once within 0.9 m. Echo stays exposed through playback and for 2 s afterward, then pursues for at least 3 s before recasting.

Leave the old line and approach Echo from the side. Mines and Turret cover the replay. Use offset silhouettes and a fading dotted trail. The shadow has H HP, occupies one support slot and uses Ordinary control. Freeze pauses playback. An accepted Kick, pull or lure interrupts replay. After control it pursues at 3 m/s for the remaining lifetime, retaining the same single-hit limit. Expire by 4 s even if controlled. Skip invalid starts, stop at blocked segments and retire on owner loss. Clear recording, playback index and shadow life on exit.

## Bosses

Accepted in 0.7.6.2 (`../Reports/EnemyDiversity/ENEMY_DIVERSITY_0_7_6_2.md`; reference not included in this snapshot). Production selection uses one of the three phased bosses.

All use the Boss profile, the single special HUD slot and a clear opener on wave 20. No contact damage. Start in phase 1. At 70% and 35% remaining HP advance in order without healing, immunity or phase reversal. Finish the current warned action, drop unstarted follow-ups and show a 1.5 s vulnerable transition. Never compress skipped attacks into the next phase. Death cancels outstanding actions immediately. Clear phase counters, warning geometry and owned entities on loss. Keep the hero's approach to the recovery position clear through the entire opening.

### 1. Siege Warden

**B · 3.80 · high.** Develop Bastion, Artillerist and Executioner into successive changes of distance. Use the existing Warden stem with a front plate, three phase pips and distinct cone, disc and lane warnings.

1. **Protected melee.** Advance at 65°/s maximum turn behind a 130° front with 50% reduction. At 3 m lock a 120° cone reaching 4 m for 1.2 s, strike for 1.6S and lower the plate for 2.5 s. Circle the flank for a rear hit or step back in with Fists.
2. **Bombardment.** Remove protection. Approach within 10 m, hold and mark three 1.8 m discs 0.8 s apart with 1.4 s delay each. Each deals 1.3S. Move sideways toward the caster and use the 2.8 s rest after the final impact for stationary Maul or Laser.
3. **Charges.** Approach within 8 m. Make up to three separately marked 7 m charges at 11 m/s for 1.35S each. Give each a full 1 s lane warning and a 0.5 s pause between passes. Stop on obstruction. Sidestep, then close for the 3 s final recovery.

Use the three elite sequences with boss control immunity. Clear plate, outstanding marks and remaining passes at phase boundaries.

### 2. Brood Queen

**0.95B · 2.65 · high.** Alternate crowd management with open firing lanes. Use a large clustered shell, clearly separated birth circles and a crown of radial or forward warning rays.

1. **Summons.** Move within 7 m, stop and show three birth marks for 1.3 s. Use Hive Mother's offspring and placement rules, with at most six live and three groups this phase. Rest 3 s and reposition for 2 s between groups. After the limit, continue approaching without spawning. Draw the brood away and cut back through it with Pike.
2. **Radial fire.** Retire residual brood without rewards. Approach within 8 m and plant for 1.2 s. From eight evenly spaced directions omit two opposing rays to widen safe lanes. Warn and fire only the remaining six at S each. Rest 2.4 s. Enter along an open lane for Fists. Pan handles one eligible projectile.
3. **Alternation.** Alternate a two-body burst with a directional five-shot fan at 20° intervals for 1.1S each. Use phase 1 birth timing, at most three further groups and four live. Lock the fan toward the player's position for 1.1 s. Rest 2.5 s after either action. An exhausted summon turn becomes an open pause. Circle outside the fan and use Shotgun during recovery.

Share support slots with wave spawns. Cancel births, release owned minions and clear fan and group counts on exit. Never refill a phase allowance from deaths.

### 3. Chronos Sentinel

**B · 2.90 · high.** Alternate the safe side, then change the safe distance. Use a tall wheel crest, hatched sectors with lit edges and a clearly outlined inner refuge.

1. **Sectors.** Approach within 5 m, fix a facing and alternate left and right 100° sectors of radius 5 m on either side of that line. Warn each for 1.2 s, strike for 1.3S and wait 0.7 s between them. Cross to the spent side and attack during a 2.4 s rest.
2. **Rotating beams.** Approach within 6 m, plant and display a safe 2 m centre for 1.5 s. Sweep two opposed beams from radius 2 to 6 m through 150° over 3 s for 1.25S once per sweep. Leave the centre and an approach lane free of support. Enter early with Orbit Blades or retreat past the tips. Rest 2.5 s.
3. **Sectors and charges.** Alternate one phase 1 sector, switching sides each time, with one 7 m charge at 11 m/s for 1.4S. Give the lane its own 1 s lock, stop at cover and rest 2 s after each action. Cross the lane and follow the stop for close combos.

Reuse Bastion's cone check, Wheelwarden's clipped sweep and Charger's travel. Clear sector parity, rotation and lane on phase exit.

## Wave archetypes

### Placement and limits

Keep current durations (`../Assets/_Game/Gameplay/Vigil/VigilCatalog.cs`; reference not included in this snapshot), intermissions and shop flow. The table gives the approved production progression with provisional tuning. The group letters refer to the ordinary roster above. Named subsets narrow eligibility. Introduce a new pattern alone before overlapping it. Variants within an archetype may rotate between runs. Eligibility never requires every listed role to appear in one wave.

Use the existing normal attempt rate **R** = (1.65 + 0.265w) × (1 + 0.055d) per second unless a row specifies a batch. Timings start at wave entry. Stagger grouped placements over successive frames, one ordinary attempt per frame. Twins and triggered births use reserved places. Expire unfilled batches at the next interval. No backfill spike after a pause. Keep an exit wide enough for the hero and avoid placing a new body across a marked escape route.

Limits are simultaneous maxima. **Bodies** includes the special, all support and reserved places. **Hazards** counts every warned or active damaging footprint, beam, rush lane, fuse, slowing patch or replay trail. Each damaging disc or beam spoke costs one until cleared. Birth markers reserve bodies only. Contact, non-damaging auras and projectile paths are excluded. **Shots** counts live hostile projectiles within the shared 72 slots. Budget an entire warning pattern before starting it. If space or a safe route is lacking, omit the later group or attack. A cap never guarantees a safe overlap.

| Archetype | Waves | Eligible groups and roles | Timing, placement and intended pressure | Bodies / hazards / shots |
|---|---|---|---|---|
| Standard | 1, 2, 3, 7 | A, then B and D at 7 | Continuous R around the band. Open with Wretch, add Guard at 2 and Stalker at 3. At 7 mix in one new specialist at a time to teach spacing. | 32 / 2 / 12 |
| Horde | 8, 13, 18 | A Wretch and Stalker, D Splitter from 13 | Broad alternating arcs at 1.65R. Numerous light bodies converge. Admit at most two Splitter parents at once with room for children. | 32 / 0 / 0 |
| Stampede | 6, 16 | B Charger, Leaper and Burrower, A Stalker | Send four from one side over 1 s every 4 s. Start with Charger and Stalker. Change sides between groups and add jumps or emergence at 16. Keep a lateral lane. | 24 / 2 / 0 |
| Crossfire | 4, 12 | A Archer, Hexer and Wretch, B Orbiter, E Ricocheter and Thornback | At 4 use Archer and Wretch. Add other shooters at 12. Send two bodies every 2 s from alternating oblique arcs. Stagger volleys and keep a third arc open for closing. | 22 / 0 / 18 |
| Siege | 9, 17 | A Guard, Brute, Archer and Hexer, D Mender and Beacon | Every 5 s place two fronts, then two ranged bodies 1 s later in the same sector. Add one support behind them at 17, at most two supports live. Invite a flank. | 24 / 2 / 12 |
| Hazard Field | 11 | C with A Wretch | Every 4 s place one controller, then two pursuers along a separate approach. Rotate the threatened ground. Limit slow patches to two and keep one clear crossing. | 20 / 4 / 0 |
| Encirclement | 14 | A pursuers, B Charger, E Conduit Twins | Every 6 s place two bodies on each of three arcs, leaving a fourth open. One pair maximum, both in the same arc. Shift the opening only after the previous route clears. | 24 / 3 / 0 |
| Tidal Surge | 19 | A–E, excluding Splitter, Mender and Beacon | Every 8 s send up to eight bodies over 3 s from a broad front. Allow 5 s without new spawns. Stop new attacks early and cancel any delayed releases to keep the last 2 s of each cycle clear of shots and hazards. Survivors still pursue. | 28 / 3 / 12 |
| Elite Hunt | 5, 10, 15 | One elite, its generated bodies and A Wretch or Stalker | Open with the elite alone. From 5 s add up to two flank pursuers every 6 s outside recovery. Limit external support to four. Leave a route to the elite. | 11 / 3 / 0 |
| Boss Encounter | 20 | One boss, its brood and A Wretch | Open alone. After 8 s allow one distant Wretch every 6 s outside transitions and exposed windows, at most two external bodies. Suspend support around safe centres. | 9 / 3 / 12 |

### Approved selection and completion

- Wave 5 always opens with Bastion. Wave 10 chooses equally between Executioner and Artillerist. Wave 15 chooses equally among Hive Mother, Wheelwarden and Echo. Wave 20 and every twentieth Endless wave choose equally among Siege Warden, Brood Queen and Chronos Sentinel.
- VigilWave (`../Assets/_Game/Gameplay/Vigil/VigilWave.cs`; reference not included in this snapshot) mixes seed and wave once at entry. The v1 shop restores those inputs. Formation rolls use stream 4. A failed search or warp spends its interval while retaining the opener. External support waits for a successful placement. The tracked life remains the sole opener even after defeat.
- Formation timing (`../Assets/_Game/Gameplay/Vigil/VigilBattle.Formations.cs`; reference not included in this snapshot) uses quarter-second Stampede slots and 0.375 s Surge slots inside half-open admission windows. Slow frames skip expired slots. A Twin pair consumes two slots together. Unsafe groups can be omitted. Crossfire spaces new shot warnings by at least 0.25 s. Surge stops commitments by pattern duration, cancels remaining attacks, patches and hostile flights at 6 s, and staggers fresh starts after 8 s. See the integration notes (`../Reports/EnemyDiversity/ENEMY_DIVERSITY_0_7_7.md`; reference not included in this snapshot) for placement and sampling limits.
- LateUpdate (`../Assets/_Game/Gameplay/Vigil/VigilBattle.cs`; reference not included in this snapshot) resolves hero death first, including a simultaneous boss kill or timeout. A living hero survives at timeout even with a live special. Elite defeat keeps the timer running. Defeating the tracked boss can finish the wave early. Wave 20 survival leads to victory and optional Endless (`../Assets/_Game/UI/RunOverlay.Vigil.cs`; reference not included in this snapshot) without another wave or checkpoint.
- Endless retains 75 s waves, the ordinary fallback, Horde at 23 and every fifth wave thereafter, Champion every fifth except bosses every twentieth, 32 places, shared projectile capacity and the existing completion and reward flow. Only boss selection changes the Endless roster.
