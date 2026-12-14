# Vigil stats, rarity and synergy audit · 0.6.6.2

> Documentation snapshot: source references not included here are historical references, not accessible evidence. Gameplay data is retained. For the current provisional design decisions, read [APPROVED_DECISIONS.md](../../APPROVED_DECISIONS.md). Use the newer audit for any superseded implementation details.

Read-only review of `e91aa1a` after [roster integration](WEAPON_ROSTER_0_6_6_1.md). No balance ranking, encounter benchmarks or tuning. Examples below are calculations from source. **Keep the numerical tier curve provisionally.** First make trade-offs legible and measure realized contacts, time on target and resource starvation before considering exceptions.

## Source key

- Catalog (`../../Assets/_Game/Gameplay/Vigil/VigilCatalog.cs`; reference not included in this snapshot) — `Names`, `Steps`, `Callings`, `Relics`, `Arms`. Run (`../../Assets/_Game/Gameplay/Vigil/VigilRun.cs`; reference not included in this snapshot) — `Rebuild`, `Pairs`, combat formulas, rewards, transactions and v1 restore.
- Battle (`../../Assets/_Game/Gameplay/Vigil/VigilBattle.cs`; reference not included in this snapshot) — `Begin`, `Update`, `Attack`, `Strike`, `Hit`. Court (`../../Assets/_Game/Gameplay/Vigil/VigilBattle.Court.cs`; reference not included in this snapshot) — movement pressure, drops and pickup accounting. Health (`../../Assets/_Game/Gameplay/Combat/Health.cs`; reference not included in this snapshot) and ArrowPool (`../../Assets/_Game/Gameplay/Combat/ArrowPool.cs`; reference not included in this snapshot) — accepted damage, flight and reflection.
- Contact (`../../Assets/_Game/Gameplay/Vigil/VigilBattle.Contact.cs`; reference not included in this snapshot), Ranged (`../../Assets/_Game/Gameplay/Vigil/VigilBattle.Ranged.cs`; reference not included in this snapshot), Elemental (`../../Assets/_Game/Gameplay/Vigil/VigilBattle.Elemental.cs`; reference not included in this snapshot) and Engineering (`../../Assets/_Game/Gameplay/Vigil/VigilBattle.Engineering.cs`; reference not included in this snapshot) are the per-mechanic sources for the matrix. Compare design (`../../docs/WEAPON_DESIGN.md`; reference not included in this snapshot), GearFace and RewardPage (`../../Assets/_Game/UI/RunOverlay.Vigil.cs`; reference not included in this snapshot) and BuildPage and Shop (`../../Assets/_Game/UI/RunOverlay.VigilShop.cs`; reference not included in this snapshot).

## All 19 characteristics

Run rebuilds from persistent bonuses, the calling gift once, relic effects × item tier including penalties and +2 per disjoint pair in each damage family. Level choices sample four distinct stats from the first 16, all at the same rolled quality. **Step** is the level increment ×1–4 before caps. Sources list calling effects. The relic table below completes the source map. No other hard stat bound unless listed. Percentages add in points.

| Stat | Step and other sources | Live effect, limits and build relevance |
|---|---|---|
| Health (Vitality) | 4, Gatekeeper +8, Pyromancer −5, Revenant −6 | max(1,25 + level + stat), full on wave entry. All builds, especially close contact. Level itself adds one. No damage scaling. |
| Regeneration (Renewal) | 2 | max(0,stat) × 0.1 HP/s, whole points only, remainder within wave. Full HP wastes ticks. Independent of contacts, negative points only offset positives. |
| Life steal (Leech) | 3, Blood knight +14 | Eligible accepted hit rolls against raw percent while ready. Success heals **one** and starts a shared 0.35 s lock even at full HP. ≤0 inert, ≥100 certain. At most ~2.86 procs/s sustained, independent of damage. Extra contacts improve odds until success. Dead on pure secondary/periodic damage. |
| Damage (Power) | 6, Grave robber −12, Penitent +95, Revenant −20 | Multiplies base plus family term, floor ×0.15. Benefits derived hits and Hex base/cap too. Engineering ignores both signs. Large multiplier on flat stacking, no control or resource benefit. |
| Melee | 2, Blood knight +6, Artificer −3, pairs | Flat ×0.5–1.5 per hit across seven. Outer edge, uppercut, charge and thrust progression amplify it. No extra displacement. Dead without Melee. |
| Ranged | 2, Poacher +4, pairs | Flat ×0.35–1.5 across eight. Pellet and return contacts can reuse it, flight misses lose it. Also Bow/Crossbow. Dead outside family. |
| Elemental (Arcane) | 2, Pyromancer +5, pairs | Flat ×0.5–1 across six including Hex, plus legacy staff/book. Repeats through jumps/ticks, never raises freeze or pull budget. Dead outside family. |
| Attack speed (Speed) | 7, Pyromancer +12, Penitent +45, Revenant +20 | Rebuild caps +150, divisor floor 0.25 after tier. Affects all intervals, practical ceilings below. Can shorten Hammer charge and improve Lantern shatter access. |
| Critical | 4 | clamp(4 + stat,0,75)% for eligible hits, ×2 before armor. Ordinary expected pre-armor factor 1 + chance/100. Less useful on overkill and guaranteed rounds, absent on Slime and Hex releases. |
| Engineering | 3, Artificer +8, pairs | Flat ×1 across four, after base tier scaling. No extra device, charge, uptime or claims. Primary damage investment for devices, dead elsewhere. |
| Range (Reach) | 10 | Cap +60. Base metres × (1 + stat/200 Melee, /100 otherwise), **Mines always 2**. No explicit floor or live negative source. Changes targeting, some travel, cone and ring geometry. Can shift Sword edge outward, lengthen Boomerang trips or miss inner targets. |
| Armor | 2, Gatekeeper +2, Poacher −3 | Incoming max(1,round(hit × 25/max(12,25 + stat))). Negative exposure saturates at −13, high positives meet integer minimum. All builds, especially stationary. Hero's separate Health armor is zeroed. |
| Dodge | 4, Penitent +10 | clamp(stat,0,45)% per vulnerable incoming hit. Dodge or damage starts 0.55 s immunity. No manual activation. Negative values offset bonuses, excess wasted. |
| Move speed (Pace) | 5, Poacher +12, Blood knight −8 | Motor speed 6.25 × (1 + stat/100) m/s, no Vigil clamp. Improves collection, kiting, Mines travel and Orbit positioning. Can leave Turret/marks behind. Actual motion resets Hammer. |
| Luck | 6, Grave robber +22 | Tier pressure below. Ordinary kill draws uniform U in [0,1) and tests U/(1 + Luck/100). Below .0025 crate, else below .043 fruit, otherwise neither. Champion always gives crate. Tree crate threshold 12 + trunc(Luck/6) out of 100, else fruit. No extra shard per kill. Negative Luck can erase early tier upgrades, extreme positives saturate tests. |
| Harvesting (Harvest) | 5, Artificer +5, Grave robber +10 | On survival earn current value in both coins and XP, then add ceil(0.025 × Harvest) before wave 20 or subtract ceil(0.08 × Harvest) from wave 20 onward. Zero stays zero, small positives grow quickly, late purchases have fewer payouts. No bank match or drone units. |
| Pickup radius (Magnet) | — | Attraction strictly inside 2.35 × (1 + stat/100) m, then 17 m/s, collect at squared distance ≤0.7. Shards, crates, injured-only fruit, no trees. Helps moving and Drone builds, no yield increase, collection still takes time. Lodestone reaches +360% at three IV copies. |
| Discount | — | Reduces price before ceiling, also lowers refund. Seal only, one instance, up to 40%. No reroll effect. Value falls near end. |
| Fruit healing (Healing) | — | (6 + stat) HP per fruit, stack multiplied, clamped to max. Up to +27 from three tier IV pouches. Needs injury and pickup. Luck or available trees help. Weak when already sustaining. |

### Resolution and accounting

- **D** in the matrix means direct, eligible for critical, leech and storage. **S** means secondary and **P** periodic, neither gets any of the three. Direct damage includes each accepted pellet, each Boomerang victim per leg, direct explosions and Black Hole collapse. Revolver round six skips the random critical draw. The grandfathered Tome bounce rolls critical and leech but cannot feed storage. Staff splash uses direct rules.
- Mechanic rounding precedes critical. Health rejects dead, immune or nonpositive hits, applies armor once (round with minimum one, basis 100 or 50 under ArenaArmor) and clamps loss to remaining HP. A rejected direct hit may already have rolled critical. No leech or storage on rejection. Each unexpired Hex disk stores 15% of actual direct loss inside it, including lethal damage, up to twice its own scaled base. Release rounds storage once and hits **each** victim still inside. No feedback loop. Secondary and periodic kills still pay ordinary drops.
- Kill drops one shard, champion 12. At 96 shard piles or 12 per other kind, excess stacks on the nearest of that kind. Banked missed shards match later physical units up to the balance. Both count for coins and XP. Only physical units charge each Drone. Level cost is 6 + 6L + floor(L²/6). Crates precede level choices. Capped relics redirect to the next eligible ID, a fully capped crate queue pays coins only (count × wave). Tree opportunities start after 3 s, then every 14 s on successful placement. Only the ordinary Attack path can spend readiness on a tree without a target. Orbit and Engineering bypass it.

## Rarity and slot decisions

For tier index t = 0,1,2,3, Run.Damage is max(1, round((base × (1 + 0.55t) + family × coefficient) × Power factor)). The tier multipliers are **1 / 1.55 / 2.10 / 2.65**. Flat weapon scaling enters once at all tiers. Interval is base seconds / max(0.25, 1 + Speed/100 + 0.04t). No tier Reach bonus. Relic and level effects instead scale ×1/2/3/4, including negative relic effects. No mechanical unlocks.

Price = ceil((catalog cost + 1 + 4.5 × (wave − 1)) × (1 / 1.85 / 2.70 / 3.55 by tier) × (1 − Discount/100)). Sword at wave 1 without Discount costs 15/28/41/54. Refund = max(1,floor(current price/3)), independent of spend. Reroll costs 4 + wave + prior rolls × (4 + floor(wave/2)). Locks skip the draw. Slot 1 is a weapon, slot 2 guaranteed through wave 3 then 43%, slot 3 always rolls 43%, slot 4 a relic, subject to exhausted relic fallback. For eligible inventory size N and n copies of a kind, its conditional weapon probability is 0.60/25 + 0.40n/N, otherwise 1/25 when N = 0.

**Tier odds** in percent, I / II / III / IV. One draw for a gear offer or a level choice set. With p = min(1,(wave + 0.1 × Luck)/22), cumulative cutoffs are 0.55p + .02 for II+, 0.20p for III+ from wave 5, 0.045p for IV from wave 9. Missing gates give zero. Test highest first. Negative thresholds never succeed. No lower clamp on p. Luck cannot bypass wave gates. Examples rounded independently.

| Wave | Luck 0 | Luck +20 |
|---|---|---|
| 1 | 95.50 / 4.50 / 0 / 0 | 90.50 / 9.50 / 0 / 0 |
| 4 | 88 / 12 / 0 / 0 | 83 / 17 / 0 / 0 |
| 5 | 85.50 / 9.95 / 4.55 / 0 | 80.50 / 13.14 / 6.36 / 0 |
| 8 | 78 / 14.73 / 7.27 / 0 | 73 / 17.91 / 9.09 / 0 |
| 9 | 75.50 / 16.32 / 6.34 / 1.84 | 70.50 / 19.50 / 7.75 / 2.25 |
| 15 | 60.50 / 25.86 / 10.57 / 3.07 | 55.50 / 29.05 / 11.98 / 3.48 |
| 20 | 48 / 33.82 / 14.09 / 4.09 | 43 / 37 / 15.50 / 4.50 |
| 22+ | 43 / 37 / 15.50 / 4.50 | same |

### Two copies versus one upgrade

Buy into free space to keep both. At capacity Buy merges only an equal ID and tier below IV. Manual combine removes one matching copy and raises the other once. No cascade. Recycling cannot remove the last weapon. Manual merge frees a slot, full-shop merge keeps occupancy. Removing one of an even family count loses +2 for **every** remaining member, odd counts retain the bonus. Replacing the slot can restore it. Independent timers, initial slot offsets (65 ms), models, counters and capacities start fresh each wave.

Each cell is **sum of two ordinary contacts → one contact** before critical, defense, conditional bonuses or misses. Only this pair, neutral gifts for damage, +2 family before and zero after. Seconds column gives per-copy intervals I–IV at zero Speed. These are potential events, never measured DPS.

| Example | I+I → II | II+II → III | III+III → IV | Seconds I–IV | What the freed slot costs |
|---|---|---|---|---|---|
| Sword | 32 → 22 | 48 → 29 | 62 → 37 | .620/.596/.574/.554 | One arc and its own edge opportunities |
| Fists | 14 → 9 | 20 → 13 | 28 → 16 | .280/.269/.259/.250 | One combo and independent leech attempts, shared lock remains |
| Mortar | 62 → 43 | 92 → 59 | 124 → 74 | 1.400/1.346/1.296/1.250 | Four potential marks become two, overlapping blasts may overkill |
| Hex Totem | 24 → 16 | 36 → 21 | 46 → 26 | 2/1.923/1.852/1.786 | Two independent stores become one. Without another direct source both store zero |
| Turret | 24 → 16 | 36 → 21 | 46 → 26 | .550/.529/.509/.491 | Two firing positions become one, less coverage or redundancy |

The survivor gains damage per occupied slot. An empty replacement slot usually loses potential volume and flat-stat applications. At two slots the opportunity to add a complementary weapon is particularly valuable. At eight slots duplicated fields or control can already overlap. Neither tier nor these sums predict effective kills.

## One matrix for the active 25

B = theoretical **rounded** damage for I/II/III/IV with neutral stats, per contact before special conditions. Single-precision matters (15 × the tier III float rounds to 31). Actual calculation rounds after flat stats and Power. $ = catalog cost. M/R/E/G = Melee/Ranged/Elemental/Engineering. **+** applies Power, **–** ignores it. D/S/P eligibility as above. Speed column starts with base seconds, Range with base metres. Standard cooldown applies unless constrained. M gets half Reach benefit. Fixed widths, blast radii and durations stay fixed. Last column gives plausible partners and opposing conditions, not scripted combos.

| Weapon | Family × factor, Power | B · $ | Speed and throughput | Range and dependencies | Hits, synergy and risk |
|---|---|---|---|---|---|
| Sword | M1 + | 14/22/29/37 · 14 | .62 per arc | 3.35 arc, outer 25% ×1.5 | D multi. Spear covers depth. Kick can push past edge, Reach changes sweet spot |
| Spear | M1.25 + | 18/28/38/48 · 16 | .73 per thrust | 4.7 radial limit, .95 half-width | D line. +20% per prior accepted hit to ×2. Hole aligns packs, flanks waste scaling |
| Warhammer | M1.5 + | 24/37/50/64 · 19 | 1.05, idle charge up to +50% in 1 s, resets on swing/motion | 3.7 full disk | D multi. Scarecrow helps hold ground, Mines demand movement. Faster hits lose charge |
| Fists | M0.5 + | 6/9/13/16 · 14 | .28, every third accepted hit ×2 | 2.1 single, keep close | D sustained. Feeds Hex, Hammer covers crowds. Kick loses uptime, leech saturates |
| Kick | M1 + | 15/23/31/40 · 15 | .85, displacement then 1 s recovery per life | 2.6 aim, 2 m push at 8 m/s, elite 1 m | D + S half pre-crit on one other. Spear lines help, control locks or boss deny push |
| Orbit Blades | M1 + | 8/12/17/21 · 18 | .45 repeat per life, fixed 360°/s, 32 records | 2.2 ring, .28 contact, sweep follows movement | D multi. Mines on circuits, Fists fill center. Speed cannot create a pass, outer ring can miss |
| Frying Pan | M1 + | 14/22/29/37 · 17 | .8 swing, at most one return | 3 arc and intercept, return 16 at 8.6 m/s | D 180° + S return. Sword covers gaps. Scarecrow suppresses shots, pool and shooter life constrain |
| Revolver | R0.8 + | 11/17/23/29 · 17 | .26 between rounds, fixed 1.35 after sixth | 10 aim, led flight +2 travel allowance | D sixth guaranteed ×2 even after reload if it lands. Fists bridge downtime. Miss spends round, Crit partly redundant |
| Shotgun | R0.35 + | 5/8/10/13 · 17 | 1.05 per five rays | 6 fan, 32° spread | D per pellet, snapshot first contacts. Hex and close packs help. Kick or distance reduces overlap, excess pellets wasted |
| Automatic Rifle | R0.45 + | 6/9/13/16 · 18 | .32 × max(.6,1−.05n) after shot n, 12th vents 1.6 s | 10 instant first contact | D sustained into Hex. 1 s idle past readiness or completed vent clears ramp, vent limits Speed, competes with Snowball |
| Sniper Rifle | R1.5 + | 22/34/46/58 · 20 | 1.2, two flights, 1 s | 15, ×1.05 at 1 m to ×1.6 at 12 m actual travel | D single. Scarecrow gives space. Front ranks intercept, more Reach cannot raise cap |
| Boomerang | R1 + | 12/19/25/32 · 17 | 1.1, one flight, 2 s total | 8 outbound, returns to moving hero at 19 m/s | D up to eight lives per leg. Hole clusters, kiting redirects. Long trips gate Speed, walls spoil return |
| Slingshot | R1 + | 12/19/25/32 · 15 | .6, three flights, 1 s | 9 total travel including up to two wall bounces | D first victim, +35% per bounce. Hole can hold rebound targets. Clear straight shots get no bonus |
| Mortar | R1.4 + | 28/43/59/74 · 20 | 1.4, two marks, .8 s fuse | 12 placement, 2.5 blast | D multi. Frost/Hole timing helps. Kick, moving packs and overlapping marks waste hits |
| Snowball | R1 + | 10/16/21/26 · 16 | .65, three flights, 1 s | 8, radius .16→.24 | D direct kills per copy give +10% future size and damage up to five per wave. Scarecrow buys time. Rifle and other copies steal finishes |
| Chain Lightning | E1 + | 10/16/21/26 · 18 | .85, one sequence, .1 s per jump | 8 first, up to three distinct visible hops within 4 each | D then S. Hole reduces gaps. Lone target loses jumps, no chain-wide critical or Hex feed |
| Laser | E0.6 + | 6/9/13/16 · 18 | .24 ticks, +10% per prior tick up to +80% | 8, continuously retain sight and range | D sustained. Scarecrow or Hex. Fast kills, movement or obstruction reset focus |
| Frost Lantern | E1 + | 10/16/21/26 · 17 | .7 cone, three contacts in 3 s, 3 s recovery after window | 5 cone 90°, shared .5 s window, .25 elite | D multi, next Lantern ×2. Mortar conditional. Boss shatters without stop, freeze blocks pull |
| Sticky Slime | E0.5 + | 7/11/15/19 · 16 | .5 per tick including attachment, six total per link | 7 acquisition only, transfers once within 3 on death | P sustained through movement. Laser can prompt transfer. Rejected ticks spent, no Hex, crit or leech |
| Hex Totem | E1 + | 10/16/21/26 · 16 | 2, one field for 1.5 s (Speed saturates near divisor 1.33) | 8 placement, 2.2 disk | S multi, at most 3× base incl. storage. Rifle/Fists feed, Slime and other Hex releases cannot. Escape wastes store |
| Black Hole | E1 + | 12/19/25/32 · 20 | 2, one 1 s field (divisor 2 ceiling), .25 s pulls | 8 placement, 3 disk | D collapse + control. Mortar/Chain benefit. Shared travel 1.5 m, elite .75, then recovery. Boss immune to pull, Kick conflicts |
| Turret | G1 – | 10/16/21/26 · 18 | .55 shot, 6 s fixed base, .5 s redeploy gap | 7 from base, led +2, needs safe floor | D sustained. Mines guard route, Scarecrow anchors. Leaving coverage wastes uptime |
| Mines | G1 – | 18/28/38/48 · 16 | 1 per placement after 2 m movement, .3 arm, .2 poll | 2 trigger and blast fixed, three live, 8 s expiry | D multi. Orbit/Turret route. Hammer stance stalls, fast placement may replace untriggered mines |
| Collector Drone | G1 – | 15/23/31/40 · 16 | .5 shot, five physical units, ten banked per copy | 8 from moving device, led +2 | D resource-limited. Sword or Rifle supplies kills. Overflow and boss drought, more Speed alone cannot sustain |
| Scarecrow | G1 – | 12/19/25/32 · 18 | 5 placement, one active for 2 s (divisor 2.5 ceiling) | 5 aim and claim from decoy, 1.65 offset, 2.5 burst | D expiry + support. Sniper/Hammer. Six ordinary claims, 4 s claim lock from placement, no champions. Pan loses incoming fire |

## Interactions supported by the code

These are consequences of targeting, timing and damage attribution. There is no pair-specific combo trigger. A pairing is a hypothesis about useful play unless the interaction itself follows directly from the code.

- **Frost Lantern + Mortar.** A freeze starting at placement expires before the .8 s blast. A later freeze can hold targets near the mark. Shatter ends it early. A single tier I Lantern at zero Speed cannot reach a fourth contact inside .5 s. The divisor must exceed 1.4 for ordinary shatter, plus frame margin. Even 2.62 cannot beat .25 s on elites alone. Multiple Lanterns share buildup. Bosses keep the shatter window without stopping. Mortar never shatters.
- **Black Hole + area attacks.** A coincident Mortar can benefit from pulls at .25/.50/.75 s. Chain and Spear benefit from proximity or alignment. Obstacles, frozen victims, Kick recovery and different selected targets break the setup. Overlapping holes share displacement limits. Control does not multiply with copies. Decoy pursuit can continue after a pull.
- **Hex + rapid direct attacks.** Rifle, Laser, Fists, Shotgun or direct area contacts fill every covering disk. A base 10 mark needs about 133.33 actual direct HP lost to saturate its +20 store. One large direct loss works too. Multiple disks can reuse the same loss and each release across a crowd. Check clustered burst before changing caps. Slime, jumps, returns, collisions and releases supply zero. A target killed before expiry can feed the disk but cannot receive its burst.
- **Turret + Mines + Drone.** Circuit movement can keep pursuit inside Turret coverage and lay Mines. Standing still loses placements and long retreats lose the base. No detonation chain. Direct or secondary kills can fund Drone via collection. One physical stack charges every copy independently, excess above ten is discarded. Harvest cannot bootstrap a Drone. Even the final roster permits a player to recycle down to Drone-only equipment.
- **Scarecrow + ranged or stationary fire.** A 2 s diversion can preserve Laser focus and Hammer charge or give Sniper space. Decoy placement toward a nearby primary can also hold enemies too close for Sniper. No taunt of committed shots, recovery targets or champions. Contact still hurts. Suppressing windups reduces Pan opportunities.
- **Kick + close attacks.** A survivor may hit a second enemy in a column or enter a blade path. Knockback can also remove the primary from Fists, a shotgun overlap, Hex or a pending blast. Slot order matters. Frost can interrupt travel. No chain pushes or extra critical from collision.
- **Orbit + movement.** The motor step sweeps the ring through new lives. Tight circles and Mines share the incentive. More Reach moves the whole path outward. Speed shortens repeat lock without accelerating rotation. Extra blades create different phases, not guaranteed extra contacts.
- **Pan + projectile pressure.** An approaching live shot within Reach can redirect the swing away from the pack. One copy claims one shot only with a valid shooter, paths and friendly capacity. Archer access starts at wave 4, Hexer at 7, horde composition omits both. Champions can fire volleys. Reassess defense with future projectile mixes.
- **Snowball + competing finishers.** Only that flight's lethal direct impact earns growth, including interception. Earlier hits can soften targets or remove them first. Slingshot has no assist rule. Overkill prevention estimates some in-flight hits, never allocates kills. Multiple Snowballs split credit and reset each wave.

**Build diversity.** Mono-weapon setups repeat flat scaling and independent timers, with exceptions such as empty Hex storage, shared control recovery, Drone starvation or split growth. Same-family combinations earn identical pairs with better coverage (Sword/Spear, Turret/Mines, Laser/Hex). Mixed pairs like Laser/Hex plus Mortar/Snowball can keep two bonuses and gain complementary roles. One of each family gets none. Mixed Engineering loses part of Power's reach. Six ordinary slots allow +6 in one family, Penitent +2 and Revenant +8. The 40% owned bias also reinforces duplication. Existing choices justify keeping the system while gathering evidence.

## All 24 relics

Catalog cost / copy limit. Effects per tier, including penalties. No relic merging. Broad survival, specialization and mixed investments coexist, but the only dual damage-family bridge is Cracked prism. Conditional and weak cases below describe opportunity costs, not measured win rates.

| Relic | Cost/limit | Effects per tier | Fit and limits |
|---|---|---|---|
| Iron rosary | 14/5 | Armor +2, Pace −2 | Broad mitigation, inexpensive drawback while stationary, hurts Mines and collection |
| Blood vial | 18/4 | Leech +4, Renewal −1 | Frequent direct contacts, shared ceiling. Renewal cost disappears at zero, poor for Slime/Hex |
| Briar crown | 16/4 | Vitality +6, Dodge −2 | General buffer, penalty ineffective with no Dodge, offsets veil |
| Tallow candle | 12/5 | Renewal +2 | Stable recovery even with few hits, wasted at full or against lethal bursts |
| Whetstone | 13/6 | Melee +3 | Frequent arcs, thrusts and combos. Narrow, redundant without Melee |
| Hawk feather | 15/5 | Ranged +3, Reach +5 | Two benefits to projectiles, less at Reach cap or close shotgun range |
| Cinder salt | 14/6 | Elemental +3 | Supports periodic and direct builds, no control improvement |
| Bellows | 14/5 | Engineering +4 | Pure device damage, no charge or coverage fix. Important without Power |
| Blackthorn | 17/5 | Power +10, Vitality −2 | Broad multiplicative return with family stacking, strictly harmful for pure Engineering until HP floor |
| Windlass | 18/4 | Speed +10, Power −3 | Engineering bypasses penalty, weak at cap or with fixed timers, lost Power still applies elsewhere |
| Silver nail | 14/6 | Critical +5 | Broad direct builds, redundant at cap or without eligible damage |
| Pilgrim boots | 14/4 | Pace +7 | Kiting and pickups, no stationary output. Movement choice still voluntary |
| Mourning veil | 18/4 | Dodge +6, Armor −1 | Broad avoidance with higher hit risk, penalty remains after Dodge cap |
| Ashen sickle | 15/6 | Harvest +6, Power −2 | Early compounding, Engineering avoids downside. Late income has little time to pay |
| Raven eye | 15/6 | Luck +9 | Early quality and drops, diminishing value at tier pressure cap |
| Lodestone | 12/3 | Magnet +30 | Useful for Drone and distant kills, little gain when pickups already reliable |
| Mercantile seal | 26/1 | Discount +10 | Broad early savings, tier IV can reach 40%, lower refunds and no early-tier replacement at limit |
| Herbal pouch | 13/3 | Healing +3, Luck +4 | Collection and sustain, weak without injury or fruit. Luck still works |
| Glass lens | 16/3 | Reach +18, Critical +2 | Strong coverage until capped, no Mines radius, Orbit spacing risk |
| Chain glove | 21/3 | Melee +4, Armor +2, Speed −4 | Hammer can recover charge, Fists and other rapid slots pay the cost |
| Cracked prism | 21/3 | Elemental +4, Engineering +4, Armor −2 | Efficient dual investment, one side wasted in pure builds |
| Hunter's oath | 22/2 | Critical +7, Ranged +3, Vitality −3 | Projectile burst, stacking risk with low starting HP or capped Critical |
| Chapel bell | 22/2 | Harvest +8, Renewal +2, Pace −4 | Stationary income and sustain. Conflicts with Mines and late kiting |
| Wolf mantle | 25/2 | Vitality +8, Speed +8, Luck −6 | Immediate broad value, lower drops and quality, weaker trade-off when pressure remains capped |

Possible gaps are support for periodic/secondary builds beyond raw family stats and mobility-neutral mixed investment. First test how often combinations are actually offered and used. More generic stat relics could dilute the pool. Do not add a resource bypass or extra bonus system.

## Decision gate

Priorities run top to bottom within each category. Severity indicates potential player impact. **No confirmed new combat or save defect** from the acquisition change. The confirmed calculation defect below is in an existing preview. The remaining entries distinguish communication, balance hypotheses and future options. No recommendation is implemented.

| Category / severity | Finding and source evidence | Affected builds | Proposed action and benefit | Risk / complexity | Earliest milestone |
|---|---|---|---|---|---|
| Confirmed defect · medium | RewardPage adds raw steps to capped values. At 58 Reach a tier I choice displays 68, Rebuild yields 60. At 150 Speed it promises 157 | Capped builds | Preview effective delta and indicate saturation to prevent wasted picks | Low, preserve raw bonus accounting | 0.6.7.2 with approval |
| Interface · high | GearFace lists family and interval. Damage label omits Engineering exemption. BuildPage shows total Critical and Dodge while RewardPage uses raw modifiers | Devices, mixed and capped builds | Explain exemption, fixed reloads and effective percentages. Clarify per-contact damage | Low–medium, card space and localization | 0.6.7.2 |
| Interface · medium | Catalog says next shatter and per kill. FrostCone requires a timed Lantern strike. Advance requires owning lethal hit. Hex text omits direct-only and cap | Lantern, Snowball, Hex, leech builds | Explain windows, ownership, direct hits and shared .35 s lock. Reduces false combo expectations | Low, avoid overcrowding | 0.6.7.2 |
| Documentation · low | Shared design simplifies Reach and control. The Pan summary calls its return direct, while Strike routes it as secondary. Run.Range exempts Mines. Pull, FrostCone, Distract and StartKick implement asymmetric exclusions. Design's Shotgun/Kick and Slingshot/Snowball suggestions can conflict | Control, close range | Document exceptions and conditional partners, retain implementation | Low | 0.6.7.1 review |
| Balance · high | Damage, Pairs and Manage show loss of independent applications, effects and sometimes family points | Duplicate-heavy and two-slot builds | Compare filled versus vacant replacement slots and realized contacts before tuning. Retain curve for now | Medium, overcorrecting could erase slot choice | 0.6.7.1 |
| Balance · high | StoreDamage credits every disk. TickDrops credits every Drone. Power exemption cancels Windlass/Sickle costs | Stacked fields, devices, mixed builds | Measure capped storage, victims, starvation and useful shots per pickup. Preserve no-recursion rules | Medium, highly density-dependent | 0.6.7.1 |
| Balance · medium | Attack, TickMark and TickEngineering show reloads, single-field and charge limits. FrostCone has strict thresholds | Speed stacking, control, mobile builds | Track blocked readiness, charge, shatter access and misses. If justified, prefer local base/interval/coefficient adjustments | Medium, threshold and timing regressions | 0.6.7.1 evidence, 0.6.7.2 changes |
| Optional · low | PrepareFlights, Chain.Contacts and Volley have fixed budgets. Tiers currently change only numbers | Identity-specific progression | Retain numbers. If tiers feel indistinct, compare one bounded late-tier extra hop **or** a pellet against the same numeric tier. Could improve visibility of upgrades | High, extra contacts, leech, targeting, pool and Android costs. Require explicit budget tests | 0.6.7.2 proposal only, 0.6.7.3 validation |
| Deferred · medium | Calling gifts and slot counts change merge pressure, Engineering ignores both signs of Power | Penitent, Revenant, Grave robber, Artificer | Revisit incentives alongside calling identity to preserve distinct paths | Medium, coupled starting power | Character Identity |
| Deferred · medium | Court.Spawn and control immunity determine returns, freezes, displacement and kill supply | Pan, Frost, Kick, Snowball, Drone | Recheck against future shooter, elite and fodder mixes before generalizing | Medium, encounter-sensitive | Enemy & Wave Diversity |
| Deferred · medium | Roll, Owned, Fits and Steps allow dead or capped choices. Relic fallback walks forward. Manage permits Drone-only inventory | Specialized builds, capped relics | Evaluate warnings, preview of lost pairs and selective offer relevance before adding niches. Keep free choice | Medium–high, pool bias, RNG and economy | Shop Evolution |

**Owner decision required.** Keep current stat formulas, pair bonuses, damage attribution, fixed budgets and numerical rarity until measured evidence justifies a specific change. Review interface clarity separately. Do not start the balance audit, implement tuning or add tier mechanics on this report alone.
