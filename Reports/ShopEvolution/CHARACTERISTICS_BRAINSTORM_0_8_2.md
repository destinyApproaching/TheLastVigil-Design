# Characteristics and weapon synergy · 0.8.2

> Documentation snapshot: source references not included here are historical references, not accessible evidence. Gameplay data is retained. For the current provisional design decisions, read [APPROVED_DECISIONS.md](../../APPROVED_DECISIONS.md). This report predates the subsequent owner discussion; conflicting proposals are superseded by those twelve principles.

**For Project Owner discussion.** The owner accepted the [0.8.1 source audit](SHOP_STATS_ECONOMY_AUDIT_0_8_1.md) and authorized this exploration. No roster, rule, number, weapon change or subsequent stage is approved. Source baseline on main is `373613cf972d8a37a9f58f1169b2ee2255448947`. Static review and illustrative arithmetic only. All proposed numbers are placeholders. The value of every play pattern below is an untested hypothesis.

**My preferred direction** is to let a player specialize in a family, then discover a second reason to combine weapons across families. With Mortar and Mines, one radius upgrade could cover a wider stretch of the player's escape route. Pairing Mortar with Frost Lantern instead could keep a pursuer inside a small blast long enough to get hit. Those purchases should lead to different routes through a crowd. Keep a short level choice, spend the complexity on these interactions and show the actual consequences before purchase.

[Build goals](#2-desired-build-diversity) · [Current stats](#3-review-of-every-existing-characteristic) · [Candidates](#4-new-characteristic-candidates) · [Recommendation](#6-recommended-candidate-characteristic-roster) · [Weapons](#7-compatibility-matrix-for-all-25-weapons) · [Owner decisions](#12-open-design-questions-for-the-project-owner)

## 1. Existing system summary

### What is live

- Catalog (`../../Assets/_Game/Gameplay/Vigil/VigilCatalog.cs`; reference not included in this snapshot) defines names, 16 steps, gifts, tiers of additive relic effects, 25 active arms and four retired IDs. Run (`../../Assets/_Game/Gameplay/Vigil/VigilRun.cs`; reference not included in this snapshot) combines zero-based bonuses, one gift, every signed relic amount times tier and `2 × floor(equipped family slots / 2)` for each family. Speed and Reach are capped in the derived array. Other limits often apply only on use.
- Movement is the player's combat input. Battle (`../../Assets/_Game/Gameplay/Vigil/VigilBattle.cs`; reference not included in this snapshot) handles automatic independent copies, including separate readiness and wave resets. Contact (`../../Assets/_Game/Gameplay/Vigil/VigilBattle.Contact.cs`; reference not included in this snapshot), Ranged (`../../Assets/_Game/Gameplay/Vigil/VigilBattle.Ranged.cs`; reference not included in this snapshot), Elemental (`../../Assets/_Game/Gameplay/Vigil/VigilBattle.Elemental.cs`; reference not included in this snapshot) and Engineering (`../../Assets/_Game/Gameplay/Vigil/VigilBattle.Engineering.cs`; reference not included in this snapshot) decide what a contact, action, field or deployment actually does. Health (`../../Assets/_Game/Gameplay/Combat/Health.cs`; reference not included in this snapshot) limits accepted loss to remaining HP. ArrowPool (`../../Assets/_Game/Gameplay/Combat/ArrowPool.cs`; reference not included in this snapshot) supplies the incoming shot's speed, range and radius to Pan returns.
- Court (`../../Assets/_Game/Gameplay/Vigil/VigilBattle.Court.cs`; reference not included in this snapshot) distinguishes physical pickups from bank credit. Survival banks loose shards and pays Harvest. A physical unit, a match from bank and a Harvest unit each pay both a coin and an XP. Only physical units charge Drones. Loot comes before level rewards, then four market offers. **One quality roll covers all four distinct choices** at a pending level. Choices sample IDs 0–15. Each gives step × quality I–IV. Luck can affect subsequent rolls in the same intermission.
- A free slot takes a new copy. At capacity a matching purchase raises one equal ID and tier below IV. A manual merge removes a copy and can break a pair. The shop favors equipped active slots on its 40% override. Relics have individual copy limits across tiers, no bag limit and no exit or upgrade after acceptance. RewardPage and GearFace (`../../Assets/_Game/UI/RunOverlay.Vigil.cs`; reference not included in this snapshot) show effective level deltas and current-owner gear. Shop and BuildPage (`../../Assets/_Game/UI/RunOverlay.VigilShop.cs`; reference not included in this snapshot) do not predict the whole transaction.
- Six callings have six slots, Penitent two and Revenant eight. Starter lists do not constrain later shopping. Cleared-wave records unlock callings. There is no permanent shop currency. The campaign has 20 waves and optional Endless. Supply varies sharply by encounter. A spawned boss crate can disappear at cleanup. Do not equate an eligible roll with an acquired reward.

The [earlier scaling review](../WeaponDiversity/WEAPON_SCALING_SYNERGY_AUDIT_0_6_6_2.md) explains timing and duplicate trade-offs. Use the accepted audit for current protection, generated lives, reflections, previews, prices and income. The 0.8.1 audit used `5d1dbce`, which differs from this checkout only in documentation. No schedule, price, reward or balance adjustment is part of this discussion.

## 2. Desired build diversity

A build should change **where I move, which opening I wait for, what I buy next or what I willingly give up**. It needs a useful early form, an alternative when a partner never appears and a recognizable failure case. Compare choices at the same slot count. Six copies doing more work than two says little about the quality of a combination.

| Player intention | Play already possible | What would add a distinct decision |
|---|---|---|
| Keep attacking to survive | Stay close with Fists or maintain Laser sight. Direct contacts roll Leech. | Predictable contact progress lets a wounded player decide whether to risk one more pass. Renewal remains the retreat option. |
| Make a few hits count | Hold ground for Maul, open distance for Sniper or line up Pike. Revolver has a guaranteed sixth crit. | Trade ordinary hit strength for a stronger crit, or shorten a reload to see the sixth round more often. Each can still miss the important target. |
| Control a patch of ground | Hole groups, Lantern stops, Mortar punishes late, Hex stores direct loss. Timing and independent targeting can spoil the sequence. | Buy radius for tolerance of drift or a longer damage opportunity after freeze. Extending immobilization is a separate, much riskier choice. |
| Keep moving while damage continues | Slime stays attached, Boomerang follows the return route, Orbit sweeps the path. Only Slime deals periodic damage. | A short delayed portion of another attack could make attrition a cross-family strategy. Until then a periodic level card serves one weapon. |
| Build a route or a stronghold | Lay Mines on circuits, charge a Drone via pickups or stay within Turret coverage. | Choose protection of a wider route versus longer occupation of one position. Capacity alone does little if the route has no pickups. |
| Take a risk with HP or armor | Armor supports a stationary stance. Low HP has no intrinsic upside. | A limited armored strike after holding position or a bonus while wounded could reward opposite reactions to danger. Neither should make taking hits compulsory. |
| Invest in later choices | Harvest pays even with few kills. Luck improves some rolls. Magnet brings resources in sooner. | Make the time horizon and costs visible. Turning every income source into device fuel would erase the routing decision. |
| Mix roles | Laser feeds Hex in one family. Fists can feed it from another. Cracked prism bridges two damage families. | A shared blast radius, universal Power or a brief cross-family opening can repay giving up a pair. A mixed set should have a reason beyond a diversity quota. |

A quiet arena tests dependence on kills, a dense pack tests overlap and repeated contacts, and a single resistant enemy tests control dependence. These are thought experiments. A build may have bad matchups. It should have some action left and a way to pivot without a specific rare unlock.

## 3. Review of every existing characteristic

**Current** includes every direct gift and relic source, with signs. No named gift means none. All four family stats also receive pair points. Level steps in parentheses are live tier-I amounts. “All” for defense or economy means indirect usefulness with any loadout. Proposed changes and rejected alternatives are judgments.

### 0 · Vitality (+4)

**Current.** `max(1,25 + level + Vitality)`, full on wave entry. Gatekeeper +8, Pyromancer −5, Revenant −6. Briar crown and Wolf mantle add, Blackthorn and Hunter's oath subtract. All weapons, particularly Fists and a charging Maul.

**Keep** the burst buffer and free level growth. A player can afford a risky approach without committing to sustain. Extra capacity does little against repeated damage without recovery. Replacing it with percentage HP would scale with levels but make the same drawback change in absolute size as the character levels. Show next-wave maximum separately from healing. A wounded rule should use a fraction of that maximum.

### 1 · Renewal (+2)

**Current.** `0.1 × max(0, Renewal)` HP/s, whole points with a wave-local remainder, wasted at full. Tallow candle and Chapel bell add, Blood vial subtracts. All, especially Slime, Boomerang and Turret while disengaging.

**Keep** time as the independent recovery source. It rescues builds with no direct contact and rewards safe retreat, but can make empty stretches too forgiving. An alternative doubles recovery after a damage-free interval. That would reward evasion and punish close builds twice. Reserve that clause for an effect. Expose HP/s and the raw deficit after a vial.

### 2 · Leech (+3 percentage points)

**Current.** Blood knight +14, Blood vial positive. While ready, each eligible accepted hit rolls for one HP. A success spends a hero-wide 0.35 s lock even at full HP. Fists, Laser, pellets, direct blasts and both Boomerang legs get attempts. Pure Slime and Hex do not. This already supports a rapid sustain build. Feedback is noisy and extra hits eventually compete for the same lock.

**Prefer a contact meter** if sustain should inform movement. While wounded and ready, add `clamp(Leech,0,100)` points per accepted direct contact. At 100 spend 100, recover one HP, retain the fraction and start the same shared lock. Ignore contacts during the lock. Clear the fraction on reaching full or leaving the wave. No preloading. At 14, eight qualifying contacts from zero yield one HP and 12 points if still wounded. Five simultaneous pellets at 25 can pay once, with the fifth ignored. Slow heavy hits remain weak and the meter needs visible feedback. This changes the unit and random draw sequence, so it requires an explicit rules transition.

**Other viable directions.** Keep chance and skip full-health rolls for minimal change, accepting streaks. Or accumulate `min(loss per hit, credit cap) × rate` HP with a hero-wide payout ceiling per second. That rewards Sniper and Maul, but now Power, criticals, protection and crowd size also drive survival. Never pay on overkill. Do not reinterpret a saved 14 as 14% of damage. Prefer the meter because it gives rapid contact a purpose distinct from burst.

### 3 · Power (+6%)

**Current.** `max(0.15,1 + Power/100)` multiplies tier base plus flat family contribution for the 21 non-device weapons, including indirect bases. Grave robber −12, Penitent +95, Revenant −20. Blackthorn adds, Windlass and Ashen sickle subtract. It supports breadth and expensive high-base hits. Devices ignore both signs, making some costs disappear.

**Extend to all four families** once per source. Keep flat specialization. At neutral tier I, +2 Ranged raises Shotgun damage from 5 to 6 per pellet and a Sniper hit from 22 to 25. +6 Power instead gives 5 and 23 after rounding, but also boosts a 28 Mortar to 30 and can help another family. At tier IV the percentage acts on a larger base. These are isolated contacts. The distinction survives without special tiers. Universal Power restores device trade-offs but amplifies Penitent devices and penalizes Revenant and Grave robber devices. Retaining immunity gives devices an independent economy at the cost of a permanent exception. Applying half of both signs is a compromise with harder previews. Avoid a one-sided exemption.

### 4 · Melee (+2)

**Current.** Blood knight +6, Artificer −3, Whetstone and Chain glove positive. Flat ×0.5–1.5 on Sword, Spear, Maul, Fists, Kick, Orbit and Pan. It rewards pair commitment and repeated arcs, yet a short reach can prevent any return.

**Keep** flat damage. Expose the result on third hits and outer edges. Replacing it with proximity damage would welcome Shotgun but push Pike and edge play toward the wrong distance. Proximity is a better optional condition with a measured origin.

### 5 · Ranged (+2)

**Current.** Poacher +4, Hawk feather and Hunter's oath positive. Flat ×0.35–1.5 on Revolver, Shotgun, Rifle, Sniper, Boomerang, Slingshot, Mortar and Snowball. Repeated contacts reuse the term. It buys specialization across very different attack patterns but conceals pellet rounding.

**Keep** per-contact coefficients and show per-pellet plus possible contact count. Dividing a fixed bonus across all potential contacts would contain volleys but punish misses and give Boomerang an arbitrary divisor. Use a fixed total only for an optional split-shot effect.

### 6 · Arcane (+2)

**Current.** Pyromancer +5, Cinder salt and Cracked prism positive. Flat ×0.5–1 on Chain, Laser, Lantern, Slime, Hex and Hole. One investment covers direct hits, jumps, periodic ticks and the Hex base and storage ceiling. It never improves control.

**Keep** the damage family and use one player-facing name, Elemental. Splitting curses from direct magic would make Slime and Hex harder to start. Combining damage and freeze strength makes a single purchase improve both safety and output. Prefer separate opportunities to exploit control, even though a control specialist still needs a partner.

### 7 · Speed (+7%)

**Current.** Pyromancer +12, Penitent +45, Revenant +20. Windlass and Wolf mantle add, Chain glove subtracts. All 25 use `base interval / max(0.25,1 + min(Speed,150)/100 + 0.04 × (tier−1))`. The clock differs by row in section 7. A ready weapon can still lack a target, a charge or a free flight.

**Keep one action clock per weapon.** It governs Laser contacts, Slime's six ticks, Turret shots and Mine placement readiness. It never also shortens a fuse, reload, deployment life or pull pulse. This keeps fast builds intuitive but creates local ceilings and shorter Maul charge. Folding recovery into Speed would help magazines but erase the downtime choice. Reserve reload and vent recovery for a named modifier.

### 8 · Critical (+4 percentage points)

**Current.** Silver nail, Glass lens and Hunter's oath positive. `clamp(4 + Critical,0,75)%` for direct ×2 before defenses. All active weapons except Slime and Hex have at least one direct path. Revolver's sixth bypasses the roll. Shotgun rolls per pellet, Chain only on the first target.

**Keep chance**, offer severity separately through gear. High chance smooths direct damage but does nothing for a guaranteed round. Replacing chance with every Nth hit makes planning easier and all rapid weapons more alike. Keep that rhythm distinctive to Revolver and Fists. No automatic overflow conversion at cap.

### 9 · Engineering (+3)

**Current.** Artificer +8, Bellows and Cracked prism positive. Flat ×1 on Turret, Mines, Drone and Scarecrow. Strong family clarity, but no extra coverage, fuel or uptime. Taking an Artificer alternate such as Mortar grants no flat benefit.

**Keep** the flat term with universal Power as proposed above. Define a device by how it operates independently from its damage family. Converting Engineering to device efficiency would distinguish a builder, but longer lure, faster gun and cheaper fuel have no common unit. Keep those local and allow a support-oriented calling to change a specific rule.

### 10 · Reach (+10%)

**Current.** Hawk feather and Glass lens positive. Cap +60%, half benefit on Melee, Mines fixed. The other 24 use some aspect of range. Longer Laser sight helps focus, Sword's edge and Orbit's ring move away, Boomerang may take longer. Reach already expands the Maul disk and Lantern length.

**Clarify and keep** the individual dimensions in section 7. Add a positive minimum before distance checks for future penalties. Separate the radius of a placed effect from its placement distance. Splitting acquisition from attack length everywhere risks targeting unreachable enemies. Scaling all dimensions together would buy both safety and area in one step. The cost of the narrower solution is one more label on eligible weapons.

### 11 · Armor (+2)

**Current.** Gatekeeper +2, Poacher −3. Iron rosary and Chain glove add, Mourning veil and Cracked prism subtract. `max(1, round(hit × 25 / max(12,25 + Armor)))`. All weapons, particularly Maul and short-range Fists. Reliable mitigation helps every recovered HP but integer rounding hides marginal gains.

**Keep** mitigation and show examples against two reference hits. Converting flat Armor into flat damage reduction would make small hits trivial and large ones dominant. A capped conditional conversion to a single strike gives defense an offensive route without making Armor the default damage purchase.

### 12 · Dodge (+4 percentage points)

**Current.** Penitent +10, Mourning veil adds, Briar crown subtracts. `clamp(Dodge,0,45)%` per vulnerable incoming hit, shared 0.55 s immunity after a dodge or damage. All loadouts, especially exposed reloads and close passes. It can save a large hit but cannot be timed.

**Keep passive avoidance** distinct from Armor. A guaranteed evade after N threats is easier to read but encourages consuming small hits and tracking another counter. Allow an optional reward on an actual dodge, never on a blocked attempt during immunity. Negative points offset bonuses only, so a crown's cost can be dormant.

### 13 · Pace (+5%)

**Current.** Poacher +12, Blood knight −8. Pilgrim boots add, Iron rosary and Chapel bell subtract. Target `6.25 × (1 + Pace/100)` m/s with no Vigil clamp. Useful to all, especially Mines, Orbit, Boomerang and Sniper. It can abandon a Turret or spoil Maul charge.

**Keep** the player's steering stat. Protect a positive minimum and a tested maximum for steering, sweeps and pickup pursuit before introducing larger modifiers. More speed is not always easier to drive. Replacing speed with acceleration would aid short corrections but undermine route planning. Count actual travel separately from speed for movement effects.

### 14 · Luck (+6)

**Current.** Grave robber +22, Raven eye and Herbal pouch add, Wolf mantle subtracts. All builds benefit through quality and drops. Ordinary loot tests `U/(1 + Luck/100)` for crate then fruit, trees use `12 + trunc(Luck/6)` percent for a crate. Quality pressure is `min(1,(wave + 0.1 × Luck)/22)` with tier gates. No shard quantity or Drone fuel bonus. Orbit and devices bypass the ordinary tree attack route.

**Keep one fortune choice provisionally.** It offers a gamble distinct from guaranteed Harvest, but affects several rolls and quality can saturate while drops still improve. Show those channels separately and bound future negative inputs before division. At +20 Luck, quality pressure advances by two waves before saturation. Tier gates stay put. A wave-3 player still cannot roll tier III. Splitting find chance from quality would enable a fruit hunter but dilute level offers. A local fruit preference is a more targeted alternative.

### 15 · Harvest (+5)

**Current.** Artificer +5, Grave robber +10, Ashen sickle and Chapel bell positive. Pays current points in both coins and XP on survival, then grows by `ceil(0.025H)` through wave 19 or loses `ceil(0.08H)` from wave 20. Helps any future loadout, never charges Drone. Early investment can compound without a kill. Late investment has fewer useful payments.

**Keep** a survival income axis with a nonnegative payout and show next payment and subsequent change. A flat annuity would be clearer and reduce early compounding but lose the decision about time remaining. A coin-only alternative separates shopping from leveling at the cost of changing two progression curves. Leave the live economy untouched.

### 16 · Magnet (no level step)

**Current.** Lodestone positive. Attraction inside `2.35 × (1 + Magnet/100)` m, then travel at 17 m/s for shards, crates and fruit while wounded. All loadouts, especially Drone, distant Sniper kills and stationary Maul. It can redeem bank sooner, never creates yield or guarantees a late crate.

**Promote to a level option** for a routing alternative to Pace. Protect positive distance before squaring and show metres. This frees a stationary or device build from finding a single relic but dilutes other choices and can erase pickup routing if abundant. Keeping it on gear only protects that friction. Avoid adding pickup speed to the same purchase.

### 17 · Discount (no level step)

**Current.** Mercantile seal positive, one copy, up to 40% normally. All purchased families benefit, especially someone buying several copies. Purchase price falls before rounding, reducing resale and crate salvage too. Rerolls stay separate. A low-tier seal occupies the only slot.

**Keep gear-only** with a safe maximum below 100%, positive price and validated ownership before more sources. It rewards planning but can reduce a planned refund. Freezing resale at original spend would clarify investment but require price history and a rule for merged weapons. Prefer quoting current buy and refund together for now.

### 18 · Healing (no level step)

**Current.** Herbal pouch positive. `(6 + Healing) × fruit units`, bounded by missing HP. Any build, especially a moving Blood knight or a high-HP Gatekeeper. Luck and Magnet help availability and collection. No value without fruit or injury.

**Retain as Fruit healing** on gear with a nonnegative per-unit floor. A universal healing percentage supports more sources but compounds with Leech, Renewal and mitigation, and fractional one-HP payouts are hard to read. Keep source identity, accept a narrow row and show it only when relevant. Compare the alternative below.

### What the current relics reveal

All 24 are accounted for above. Whetstone and its counterparts demonstrate easy additive authoring. Chain glove changes the relative attraction of two Melee weapons. Cracked prism enables a split without a new family. Blood vial can borrow against future Renewal while Windlass currently gets a free drawback on pure devices. The first is a visible signed balance if explained, the second is a family exemption. A copy limit, both signs scaling with tier and no way to remove a relic make a hidden downside especially costly. Do not assume every trade has to hurt immediately. Show when it starts to hurt.

## 4. New characteristic candidates

These are independent design experiments. A **shared stat** has a common unit, multiple consumers and an aggregate value worth showing. A **local modifier** names the affected action even when delivered by gear. An **effect** changes a rule or remembers an event. A calling may grant a rule without making it a level card. Shared combat code enforces ownership and eligibility, it does not need a stat for each event.

For the tables, `x` is the sum of signed contributions in the specified unit, combined once before clamping. `F(x) = clamp(1 + x/100, low, high)` with separate positive limits per row. `N(b,x) = clamp(b + x, min, max)` uses whole units and a reviewed hard capacity. Negative percentages weaken the benefit, negative counts remove only optional capacity. Each base, bound, coefficient, timer and eligible action is a proposed tuning input. Illustrations pair possible item effects with existing callings, without assigning new gear or gifts.

### Damage, space and flight

| Candidate and home | Intended decision and eligible mechanics | Stacking, negatives and tuning | Item idea × calling, main risk |
|---|---|---|---|
| Critical damage · shared, gear only | Concentrate burst on direct crits including the sixth round. No jump, collision, release or tick inheritance. | `clamp(2 + x/100,1,maximum)` times damage. +25 means ×2.25. Below zero reduces the premium, never inverts it. | Trade chance for severity on a Poacher Revolver. Forced rounds bypass the cost part of the time. Overkill can waste the benefit. |
| Blast radius · shared, conditional level and gear | Make a larger patch useful to Mortar, Hex, Hole, Mines and Scarecrow. Use the same circle for each field's membership and damage. | `r = base metres × F(x)`. Negative shrinks, with a Mine blast floor at trigger distance. Visible radius and checks agree. | A larger but slower blast lets Artificer mix Mortar and Mines. +20% radius means +44% disk area before clipping, with more Hex inputs and recipients. |
| Projectile count · local | Trade concentration for coverage on Shotgun, optionally a dedicated split Revolver shot. No beams or automatic duplication of every projectile. | `n = N(base,x)`, minimum one, spread angle separately authored. Split a fixed volley budget among rays with deterministic rounding and a minimum viable share. Negative narrows count. | A fan attachment for Poacher can hit flanks but lose central damage. Extra attempts, first-contact snapshots, forced crits and fixed buffers make global count dangerous. |
| Penetration · local | Let Sniper or Rifle reach a second rank through a body. No wall bypass, no extra Boomerang leg. | `N(0,x)` extra distinct lives, floor zero. Hit j after the first gets `base × falloff^j`, 0 < falloff ≤ 1. Negative offsets bonuses. | Penitent can trade first-hit strength for a line shot. Count extensions as secondary, limit travel, avoid duplicate life hits and accidental second guaranteed crits. |
| Projectile speed · local or named group on gear | Hit moving targets sooner with Revolver, Sniper, Slingshot, Snowball, Boomerang or device bolts. Exclude instant rays and inherited Pan returns. | `v = v0 × F(x)`. Recompute lead, preserve distance limit and lifetime. Negative can cause early expiry. | Faster return for Revenant frees a flight sooner but reduces time to steer the catch. Guard sweep accuracy and cap Sniper credit by actual travel. |
| Bounce or chain count · local, separate units | Extend a Slingshot wall route or Chain Lightning sequence. A wall rebound need not hit anything. | `N(2,x)` walls or `N(3,x)` additional victims, floor zero. Keep total metres or hop delay and distinct-life rule. Negative shortens the sequence. | Pyromancer can exchange first-hit damage for an extra jump. Longer sequences block recast, extra jumps remain secondary. Capacity changes require review. |
| Damage against categories · effect | Build a dedicated Champion finisher with Laser or Sniper, or clear ordinary pursuers with Orbit. | One category per life, `damage × F(sum of matching points)` once. Negative is a declared penalty against that class. Define generated eligibility separately. | Penitent sacrifices crowd output for special damage. An elite that never appears makes the purchase feel empty. Avoid a stat per species. |

### Timing, control and devices

| Candidate and home | Intended decision and eligible mechanics | Stacking, negatives and tuning | Item idea × calling, main risk |
|---|---|---|---|
| Effect duration · local | Extend Turret deployment or Hex collection. Exclude fuse, control recovery and Slime tick count. | `seconds = base × F(x)` per named lifetime. Negative shortens occupation. Choose a minimum useful life and maximum overlap. | Long Turret duty for Artificer favors a stronghold but delays relocation. A longer Hex can release after enemies leave. |
| Periodic damage · local until more sources exist | Reward attaching Slime and moving away. Could include a future delayed damage portion, never direct Laser ticks. | `tick = base tick × F(x)` once, fixed tick count. Negative reduces each tick. For converted damage set one total before distribution. | Revenant trades initial damage for stronger residue. Stacking copies, rounding and refresh can multiply damage or discard remaining ticks. |
| Secondary damage · reject as a global row | Improve Chain jumps, Pan returns or Kick collisions by name. Hex needs its own cap. | `secondary base × F(x)` once on a listed path. Negative weakens only that path. No second application to stored loss. | A return bonus for Gatekeeper rewards intercepts. One global label would also boost unrelated Hex bursts and future generated attacks. |
| Control effectiveness · reject as a single number | Alter a Lantern follow-up window or a Hole pulse, without changing boss permission. | `window = clamp(base + x seconds,min,max)` or `step = min(remaining enemy allowance, base step × F(x))`. Negative shortens or weakens. | A Pyromancer gets more time to shatter after release. Combining movement, stopping time and recovery risks permanent lockdown. |
| Device capacity · local | Store more Drone fuel or keep another Mine, never add a firing copy implicitly. | `N(10,x)` fuel units with floor one shot cost, or `N(3,x)` Mines with floor one. Negative reduces storage. | Artificer saves a large pickup for a sparse stretch. Extra live devices multiply across slots and need separate pool budgets. |
| Device efficiency · local | Make scarce physical fuel last on Drone, independent of wallet and deployment pace. | `cost = clamp(5 − x,1,capacity)` integer units per successful shot. Negative raises cost. Resolve cost and capacity together. | A Grave robber can trade damage for cheaper shots. Each physical unit already charges each copy, so efficiency and duplicates compound. |
| Reload speed · named gear modifier | Shorten Revolver reload or Rifle vent explicitly, leaving shots and Maul charge alone. | `downtime = base / F(x)` with a positive time floor. Negative lengthens downtime. List both mechanisms if both qualify. | A Poacher alternates a shorter vent with a slower shot rhythm. Automatic acceleration and lost idle ramp complicate headline DPS. |

### Recovery, economy and additional directions

| Candidate and home | Intended decision and eligible mechanics | Stacking, negatives and tuning | Item idea × calling, main risk |
|---|---|---|---|
| Resource generation · effect, defer | Reward collecting ordinary physical shards with any weapon. Keep Harvest's dual income distinctive. | At wave end `min(limit, floor(eligible physical units × clamp(x,0,max)/100))` extra coins only. Negative offsets bonuses. No recursive credit. | Grave robber takes a collection dividend over Power. Separating ordinary units from stacked special drops would need provenance. Density compounds income. |
| Healing effectiveness · gear alternative | Improve Renewal, fruit and Leech together. Exclude wave refill. | `eligible heal × F(x)` once with fractional remainder per source, lost at full. Negative suppresses healing. Specify whether the Leech ceiling limits final HP. | Blood knight could favor recovery over maximum HP. A single stat can dominate all three sources or silently round to zero. Prefer source-specific choices. |
| Wounded damage · calling or item rule | Hold a risky HP band for attacks such as Sniper shots or Fists. | Enter at `HP/maxHP ≤ low` and exit at `HP/maxHP ≥ high`. Add signed x to conditional damage while active, with low < high. Negative makes injury a cost. | Revenant gains strength below a threshold but fruit can end it. Use hysteresis, disclose automatic recovery and never require a new input. |
| Armor conversion · effect | Turn a deliberate stationary opening into one heavier Maul or Pan swing. | After a stance time add `clamp(k × max(0,Armor),0,limit)` flat once to the chosen attack. Sum signed k first. Negative offsets conversion. | Gatekeeper trades Pace for armored offense. A passive all-hit conversion would reward the same stat for defense and every pellet. |
| Cross-family follow-up · shared event, optional effect | A hit from a different family exploits a brief opening on the same living target, e.g. Laser into Revolver. | One mark per life, one expiry and recovery. A different family hitting before expiry adds signed x to the conditional pool for that hit, then consumes the mark. Copies extend neither time nor uses. | Cracked prism could accompany a separate follow-up effect on Artificer's Turret and Laser. Eight slots can automate the condition and focus can split unpredictably. |
| Distance traveled · item or calling rule | Reward circling with Orbit, Mines or a moving Boomerang catch. | `charge = min(goal, charge + motor metres)`. At goal, the next eligible action gets `F(x)` damage and resets charge. Negative weakens that action. | Poacher trades stationary output for a charged return. Exclude teleports, pushes and idle motion noise. Avoid one charge per target swept. |

For a numerical sense of critical severity, +25 points at 4% chance raises the mean pre-defense factor on a normal direct hit from 1.04 to 1.05. On a guaranteed crit it changes 2 to 2.25. For the Revolver, ideal time from first shot to the next cylinder's first shot is `5 × interval + reload`. Tier I gives 2.65 s. Doubling shot rate alone gives 2.00 s. Halving reload alone gives 1.975 s. Neither calculation predicts hits. Both argue for showing the changed part.

## 5. Alternative characteristic architectures

Imagine finding a Mortar while carrying a Turret. Each architecture gives a different answer to “what should I buy next?”

| Decision | A · Compact globals | B · Specialized attack stats | C · Hybrid, preferred |
|---|---|---|---|
| Underlying model | One Power, one tempo, one range, defenses, movement and economy. Remove family flats from ordinary choices, express specialization in weapon tiers or gear. | Retain families and expose delivery tags such as projectile, field, periodic, reload, control and device, each with its own upgrades. | Retain families and broad stats. Admit only shared quantities with consistent units. Put changes of behavior on named effects. |
| Example purchase | Power for both, or better individual gear. Easy pivot. | Field radius for Mortar, bolt speed for Turret or duration if applicable. | Power helps both. Radius can bring Mines into the plan. A local deployment change favors staying put. |
| Understanding and mobile display | Few totals, little compatibility text, fewer visible reasons to specialize. | Precise for experts. Many zero rows, overlapping tags and exceptions require filters and explanation. | Short choices with affected weapon names, expandable local details. Requires clear eligibility wording. |
| Upgrade quality and diversity | Few misses but many runs buy the same broad multipliers. | Deep optimization when the right tags appear. Many misses or aggressive offer steering. | One relevant option protects a run while open choices preserve pivots. Possible bias toward starting kit. |
| Weapon and item identity | Authored weapons carry variety. Items must supply most surprises. | A single launch can scale count, damage, penetration and triggers. Weapons may converge on volume. | Local rules protect the sixth shot, wall route and decoy. Gear can bridge two roles without changing every attack. |
| Calling identity | Simple gifts, distinct play needs special rules early. | Tag affinity can define a calling but constrain later purchases. | Gifts supply a direction, an optional exception can change decisions without restricting the shop. |
| Tuning and maintenance | Small sheet, large consequences for any global adjustment. Removing family points requires a conversion policy. | Large interaction matrix, many capacity checks and saved values. Precise local tuning with costly combined verification. | More decisions about eligibility than A, fewer interacting multipliers than B. Requires explicit previews and ownership. |

Choose A if players should switch families almost freely. Choose B if detailed weapon construction is itself the main activity between waves. I favor C because movement and automatic targeting make a change of position easier to perceive than a chain of small multipliers. A useful fallback is C with unchanged Leech and gear-only radius if the extra feedback or level filtering proves too costly.

## 6. Recommended candidate characteristic roster

| Proposed access | Characteristics | Meaning of access |
|---|---|---|
| Broad level pool | Vitality, Renewal, Power, Speed, Armor, Dodge, Pace, Luck, Harvest, Magnet | General survival, development or attack options. Evaluate caps and actual eligibility. Magnet gains a level step, still undecided. |
| Build-dependent level pool | Melee, Ranged, Arcane, Engineering, Leech, Critical, Reach, Blast radius | Prefer a current beneficiary. Family choices may also signal a pivot. Radius requires a qualifying area. Leech and Critical require an eligible contact. |
| Shared values from gear or a gift | Discount, Fruit healing, Critical damage | Display on acquisition and relevant previews. No ordinary level slot. |
| Named modifiers or rules | All other ideas in section 4 | Available only through explicitly authored sources if selected later. No automatic new totals or tier bonuses. |

This candidate retains the identities of the current 19 and adds two shared values. Only Blast radius among the new ones enters level choices. This is a consequence of the roles above, not a target size. A smaller variant keeps Magnet on gear. A broader variant admits Critical damage once a build can force or reliably land crits, at the cost of making strong critical builds self-reinforcing.

### Progression choices

1. **Keep four distinct choices and one common quality.** Compare their functions at equal quality. Independent quality would create occasional exciting mismatches but could make a high roll decide the choice. Keep step × quality for simple signed values. Do not multiply a trigger, new projectile, device slot or exception by tier without an explicit schedule.
2. **Guarantee relevance, leave room to pivot.** Draw one option with a current, visible positive change, then three distinct open options without replacement. Mix the display order. Use the same candidate rules for every slot except that one open choice may name an unequipped family as a future investment. Exclude hard-zero gains from caps where possible. Label debt repayment, changes hidden by rounding and conditional ceilings. An Armor increase can be useful even if one example hit rounds the same. A ready Drone with no fuel is temporarily constrained, not incompatible.
3. **Use a bounded fallback.** Build eligible lists once per choice, with a stable order and no unlimited rerolls. Use general uncapped choices first if the relevant pool is empty. If fewer than four valid choices remain, allow clearly marked future investments or deficit reduction, then show fewer useful cards rather than invent currency. Never let a content combination strand a pending level. Maintain a guaranteed general fallback such as Vitality under any approved calling rules.
4. **Compare with uniform and fully tailored draws.** Today a named stat appears with probability 4/16. Simply adding two equally eligible rows would reduce that to 4/18. Full tailoring would keep an early mono-family player seeing that family and make later experimentation expensive. The compromise changes probabilities too. Keep it independent of market locks, rerolls and tier rolls and disclose that effect. For a Slime-only opening, Arcane can be the relevant card, with Pace, Renewal and a prospective Ranged investment beside it. Neither Leech nor Critical should be sold as immediate Slime upgrades.
5. **Keep pair points as the simplest specialization incentive provisionally.** They pay both different weapons and copies. An alternative pays only the first pair per family, encouraging two plus two instead of six alike, but disproportionately removes a benefit from eight-slot builds. Another counts distinct weapon IDs, rewarding variety but taxing duplicate and merge strategies twice. Prefer the existing rule with previews and cross-family effects first. Do not stack a universal diversity bonus on top.
6. **Keep merging a space decision.** Two neutral tier-I Swords alone get 16 each including their pair. Manual merge yields one tier-II 22, one fewer arc and a free slot. Buying a matching Sword at capacity instead upgrades in place and preserves occupancy. A second slot can hold Hex or Scarecrow instead of another arc. A guaranteed mechanical unlock on every merge risks making that choice automatic. Consider one local change only where it alters play.

### Economy and permanent access

**Current dependency.** A paid ordinary kill supplies one shard, a paid special twelve and a crate on the ground, generated lives none. A bank of eight and six physical units give 12 coins, 12 XP, bank two and six charge to each empty Drone. A Harvest payout of six adds six to both run ledgers and zero charge. Spending and salvage do not change XP. Luck affects quality, including level sets, without raising the number of shards. Discount affects current refunds and purchases, never rerolls. These distinctions create different builds even before introducing a new effect.

**Preferred boundary.** If permanent progression is chosen, let it change eligibility in later runs. Keep Power, Luck, Harvest, Discount, stat caps and run balances temporary. A permanent Luck bonus would change loot, market quality and level quality simultaneously, making an unlock look like several hidden difficulty changes. Keep any earned permanent currency outside collection, matching, device charge, salvage and Harvest events. A resumed shop must not reroll or retroactively lose an owned item when access changes.

- Achievement access could encourage unfamiliar routes. Guarantee that every required mechanic is first reachable from the available pool. Avoid requiring a locked periodic weapon to unlock the first periodic source.
- Earned direct selection gives control over the next build idea. Random containers add surprise but can dilute access or duplicate a reward. Favor a guaranteed route, with random access optional only if the owner values discovery. A simpler alternative unlocks thematic groups through play with no permanent currency, sacrificing targeted purchases.
- Adding eligible weapons dilutes the random part of the market, while equipped-slot preference can still favor duplicates. Opening new relics can change circular fallback weights. Preserve a broadly usable starting set and at least one route into each advertised interaction. Evaluate the smallest and largest available pools separately. No assumed profiles, prices, achievement requirements or final unlock model.

## 7. Compatibility matrix for all 25 weapons

**Proposal.** Keep one flat family per row. M = Melee, R = Ranged, A = Arcane, E = Engineering. Group by the damage investment a player would recognize. Independent tags describe how the attack operates. Power would affect every source base, including E. Speed changes only the clock shown. Reach changes only the listed dimension, with current half strength on M. **Blast** is the proposed radius stat. A dash means no Blast scaling. All unlisted new dimensions stay fixed unless a local option is explicitly chosen.

**Live hit classes retained.** D = direct, eligible for Critical and proposed Critical damage. Accepted direct loss also qualifies for Leech and Hex input. S = secondary and P = periodic, excluded from all four. An S or P base can still benefit from its family and Power once. The D flag describes eligibility, never a guaranteed payoff. Defensive and economic stats affect the hero normally, without becoming implicit per-hit bonuses. Last column describes optional changes beyond the preferred shared rules.

| ID · weapon / family | Keep and damage class | Speed clock · Reach dimension | Blast · exclusion or constraint | Optional change and reason |
|---|---|---|---|---|
| 1 · Sword / Falchion M | D arc, outer quarter ×1.5 | Swing · arc radius | — Keep angle, edge tracks range | Highlight the edge during attacks so a player can steer for it after a range purchase. |
| 3 · Spear / Pike M | D thrust, +20% per prior accepted hit up to ×2 | Thrust · length within radial limit | — Fixed width, no projectile pierce | A narrower, stronger deep thrust rewards lining up a column rather than covering flanks. |
| 7 · Warhammer / Maul M | D disk, stillness charges up to +50% | Swing · disk radius | — No double radius or faster charge | A stance bonus that survives swings but ends on motion would let fast stationary builds compete. |
| 8 · Fists M | D single, third accepted hit ×2 | Punch · contact distance | — No extra target or automatic crit | Allow a local third-hit bonus against a different family's marked target to encourage staying near one enemy. |
| 25 · Kick M | D primary, S collision with one other | Kick · target distance | — Fixed push, no inherited crit or chain push | Shorter push with a stronger collision could keep survivors inside nearby fields. |
| 26 · Orbit Blades M | D swept ring, repeats per life | Repeat lock · ring radius | — Fixed turn and thickness | A broader inward contact strip at a cost could help tight circuits without adding a blade. |
| 27 · Frying Pan M | D wide swing, S one reflected shot | Swing · arc and intercept radius | — Inherit flight from incoming shot, no extra returns | Reward a successful return with a stronger next ordinary swing to encourage intercept paths. |
| 9 · Revolver R | D, guaranteed sixth crit on landing | Round gap · aim and flight allowance | — Reload fixed, no double crit | Shorter reload for weaker early rounds makes the sixth a build goal. |
| 10 · Shotgun R | D per pellet, five first contacts sampled before damage | Volley · ray length | — No projectile speed, blast or automatic spread scaling | Choose a tighter fan for a single target or a wider sweep with the same volley budget. |
| 11 · Automatic Rifle R | D instant, sustained ramp then vent | Shot gap · ray length | — No flight speed, vent stays fixed | Retain some ramp after short repositioning at the price of a longer vent. |
| 12 · Sniper Rifle R | D, actual travel adds up to +60% | Launch · aim and flight limit | — No higher bonus ceiling, finite flights | One weaker S continuation behind the front rank trades first-hit power for a clearer lane. |
| 13 · Boomerang R | D outbound and return, distinct contacts per leg | Launch · outbound path | — One flight, fixed return speed and lifetime | A slower return with a stronger return hit buys steering time but delays relaunch. |
| 14 · Slingshot R | D first victim, two possible wall bonuses | Launch · total path | — No extra bounces from Reach | A banked shot could reward the first wall more and surrender the second, making one-wall routes useful. |
| 15 · Mortar R | D delayed blast | Mark placement cadence · placement distance | Blast disk only, fixed fuse and two marks | A smaller area with movement prediction could favor chasing packs over anchored targets. |
| 28 · Snowball R | D own eligible lethal grows future size and damage, five per copy per wave | Launch · aim and flight limit | — No Blast on projectile size or growth on assists | A separate capped single-target growth route could handle sparse waves without granting kill credit. |
| 16 · Chain Lightning A | D first, S distinct jumps | Cast · first target | — Hop distance, delay and count fixed | Trade a jump for a stronger first contact when building for isolated enemies. |
| 17 · Laser A | D repeating focus, up to +80% | Direct tick · acquire and maintain sight | — No periodic multiplier or beam width | Brief focus retention on the same life after leaving range could support weaving. No damage without sight. |
| 18 · Frost Lantern A | D cone, shared buildup and Lantern shatter | Cone · length | — Angle, stop and recovery fixed | Split shatter eligibility from immobilization for a slower single Lantern. |
| 19 · Sticky Slime A | P only, six ticks including attachment, one transfer of remaining ticks | Tick · initial acquisition | — No sustain procs, extra ticks or longer transfer | Spend remaining ticks faster after transfer to reward finishing its host with a partner. |
| 6 · Hex Totem A | S release, direct loss stored up to twice base | Recast · placement | Blast storage and release disk, one field, fixed life | Divide one contribution across overlapping stores if stacking crowds out placement decisions. |
| 20 · Black Hole A | D collapse after pull | Recast · placement | Blast field and collapse, no extra pull distance or pulses | Concentrate damage near center for a smaller effective kill zone. Resistant targets can still take collapse damage. |
| 21 · Turret E | D shots from a stationary base | Shot · aim from base and bolt allowance | — No more bases, longer life or shorter redeploy gap | Shorter duty with earlier relocation would suit a moving circuit. |
| 22 · Mines E | D proximity burst after travel | Placement readiness · none | Blast damage only, fixed trigger, arming, travel, count and expiry | Split trigger from damage radius so a pursuer can set off a wider ambush. |
| 23 · Collector Drone E | D paid shot from moving device | Shot · aim from device and bolt allowance | — No free charge, larger tank or extra device | A weak empty-state option could rescue a Drone-only loadout, with explicit fuel safeguards below. |
| 24 · Scarecrow E | D expiry burst, temporary diversion | Placement readiness · target and claim distance | Blast expiry only, no extra claims, duration or targets | Trade lure duration for earlier detonation to support a moving ambush. |

Keeping families here is a design choice. Mortar rewards placement like Hex but participates in a Ranged investment with Shotgun, covering the opposite distance. Moving it to Engineering would help Artificer starts and weaken that bridge. Hex and Hole are placed like devices yet exploit elemental focus and grouping. Moving them would remove the Laser pair incentive. Pan's main action is still a swing, and Snowball's growing shot is still a flight. Prefer sharing an area or follow-up effect across these boundaries to adding a second flat family per weapon. A dual-family alternative would need explicit split coefficients and a single pair affiliation to avoid double payment.

## 8. Potential weapon redesign proposals

These are separable decisions. Only the radius split and explicit action dimensions are dependencies of the recommended radius card. Timing and behavior variants can be rejected without losing the roster.

### Let area change the route

**Prefer a shared Blast radius over universal Area.** At +20%, a 2.5 m Mortar or Scarecrow blast becomes 3 m, a 2.2 m Hex becomes 2.64 m and a 3 m Hole becomes 3.6 m. A Mine still needs an enemy within 2 m but can hit nearby pursuers out to 2.4 m. Today its single radius governs both tests. Keep the negative Mine floor at trigger distance or explicitly reduce both together in a different design. The former prevents a visible trigger from routinely missing its activator but can make a penalty dormant.

A broader alternative scales Pike width, Lantern angle and Orbit thickness too. It reaches more of the catalog, but a wider cone and a larger disk have unlike returns, and Maul would have two stats buying the same radius. A narrower alternative affects only explosions and leaves Hex and Hole unchanged. That reduces overlap risk but removes the strongest cross-family positioning idea. Prefer one visible ring per field used consistently by membership, release, effects and preview.

### Give Lantern a timing choice without a longer stun

**Current arithmetic.** A lone tier-I Lantern at zero Speed repeats in 0.7 s. The next hit must arrive strictly inside 0.5 s, or 0.25 s for an elite. Even `0.7 / 2.62 ≈ 0.267` misses the elite window. A freeze starting alongside a 0.8 s Mortar fuse expires before the blast. A later freeze may help. Independent targeting never guarantees synchronization.

**Option.** Leave immobilization and recovery unchanged. Let an optional effect leave a visible brittle state after thaw, consumed once by the next Lantern hit before a separate deadline. For example, a total 0.85 s opportunity could let the ordinary 0.7 s follow-up connect. A boss can have a damage opening without being stopped. The enemy policy decides the allowed window. An alternative lets any heavy direct hit consume it, creating Mortar and Maul combinations but making attribution harder and risking theft by another slot. Prefer Lantern-only consumption first. Keep today's tight timing if duplicate Lanterns and high Speed should be prerequisites.

### Make sustained damage a choice beyond Slime

A hypothetical conversion could divide one eligible direct hit into immediate and delayed portions. With 20 pre-defense damage, a 40% delay and four ticks give 12 now and four lots of 2 before separate defenses. Only the 12 can crit, leech or feed Hex. The four ticks are periodic and may finish the target for ordinary credit. Splitting changes armor rounding and loses damage if the target dies early. Give it a reason to exist, such as a capped bonus on the last tick if the target survives, or reject it. Do not copy Slime transfer by default.

Prefer a single named conversion source over a global delay slider. If there is no second satisfying periodic path, keep periodic potency local. Similarly, test the idea of a Maul stance that survives a swing against today's reset. It removes the faster-swing tension but also makes holding position an easier default. My preference is to keep the tension unless a stance effect explicitly buys the exception.

### Decide what duplicates buy

- **Hex.** Today two base-10 disks covering 100 direct HP lost each store 15 and can each release 25 per remaining victim. An alternative splits the 15 credit evenly between covering disks, then caps and rounds each independently. It preserves two bases while reducing the benefit of perfect overlap. Lost credit at a full store must not be redistributed repeatedly. Prefer keeping independent capped stores initially, with no second multiplier on stored damage. Splitting becomes attractive if larger disks eliminate the incentive to spread.
- **Drone.** Today a player can recycle down to Drones without a source of initial kills. A warning preserves freedom but leaves an inert start. One free shot may fail to kill. A stronger alternative gives a Drone-only loadout one weak automatic fallback shot on a slow **hero-wide** timer while all copies lack fuel. Pick one copy deterministically, give no direct fuel, disable new on-hit effects, and allow ordinary rewards only on a legitimate lethal hit. Once a paid shot is possible, fallback stops. It still reduces the price of an extreme strategy. Prefer a clear warning first if an intentionally stranded loadout is acceptable, otherwise prefer the limited fallback over blocking valid saves or charging from Harvest.
- **Snowball.** A durable target may never supply a growth kill. Allow one temporary size step after repeated own direct hits on the same Champion, lost on target change. This supports single-target use without counterfeit kills. It weakens the contrast between a finisher and Laser. Prefer preserving the kill race and giving the player the option to bring a different partner.

## 9. Example item and character synergies

These are play sketches using live starters, later purchases and relics. The last column is hypothetical. None defines a new item, unlock requirement or permanent calling rule.

| Calling and live ingredients | What the player does and what can go wrong | One possible twist |
|---|---|---|
| Gatekeeper · Maul, later Scarecrow, Chain glove | Set a position just inside the lure route. Slow swings leave time to charge. A boss ignores the diversion and forces movement. | Convert part of Armor into one charged swing after standing still. A lure becomes an offensive setup. |
| Poacher · Revolver, later Shotgun, Hunter's oath | Kite for the sixth shot, then close for pellet overlap. The guaranteed shot can hit a weak front target. | Choose severity for the sixth or shorter reload for more chances. A split volley cannot inherit a sixth shot from another copy. |
| Pyromancer · Laser, later Hex, Cinder salt | Circle just inside sight to feed a disk while maintaining focus. Leaving range loses the ramp, killing the pack too early empties the burst area. | Trade some damage for a wider disk, or keep the small disk and buy brief focus retention instead. |
| Artificer · Mines, later Mortar and Turret, Bellows or Cracked prism | Run a loop past a fixed base. Mortar can hit followers outside the Mine trigger. A long retreat wastes the base. | Buy Blast radius across families or add Hole for the prism's Arcane side. Universal Power makes Windlass a real cost on the devices. |
| Blood knight · Sword, later Fists, Blood vial or Tallow candle | Approach for rapid contacts while wounded or back away and let time heal. Kick can push a target out of reach. | A visible near-full Leech meter invites one last pass. A wounded bonus would make that heal end the damage opportunity. |
| Grave robber · Slingshot, later Drone, Raven eye or Lodestone | Seek a rebound line or divert for shards to fire sooner. Harvest supports shopping even when no pickup appears. | A collection dividend rewards the detour. It cannot itself refuel the Drone. Universal Power also makes the starting penalty matter on that purchase. |
| Penitent · Sniper, one slot for Scarecrow or another Sniper, Glass lens | A second rifle buys a pair and two flight schedules. A decoy can create distance but sometimes draws a crowd too close. | A single weaker continuation can favor the decoy plan. Either choice must still deal with a lone boss. |
| Revenant · Slime, later Rifle, Snowball and duplicates, Wolf mantle | Move after attachment, use Rifle to prompt transfer or leave the finish to Snowball. Automatic partners may steal it. Eight slots compete for shared effects. | A periodic route rewards walking away. A cross-family opening instead rewards keeping several weapons on the same life. |

### One purchase, two ways to play the same kit

Imagine a two-slot Penitent who already has Mortar and Hex. Both marks target automatically. The 0.8 s Mortar can feed a 1.5 s Hex if the victim is inside at impact, but a lethal hit may leave nobody to receive the release. A radius upgrade lets the player kite in a wider arc and gather a second pack near the first. A Power upgrade makes the first impact stronger and raises the storage ceiling, yet it may remove the very targets the second burst needs. Against one durable enemy, keeping it inside both marks can matter more than reaching another pack. The preview can promise a larger disk or a higher base, never a successful overlap.

Now replace Hex with Mines. Both still use radius, but there is no stored damage. The player has a reason to run through a planned turn, lay a Mine and draw the pack back over it. This is the strongest argument for a shared radius stat. The same investment survives a weapon swap while the movement decision changes.

Two possible **calling rules** illustrate the difference from a gift. A calling could spend its one shared movement charge to relocate the oldest eligible deployment on the next safe placement, surrendering remaining uptime. Another could exchange a whole Leech payout for one temporary offensive opening while wounded, giving up that heal. Both alter the route or risk decision even at zero bonus points. Both need a viable starter, a fallback with incompatible weapons and a visible rule before selection. They do not imply new shop restrictions.

## 10. Shared combat-effect rules

### Who owns what

| Owner | State and limits | Example |
|---|---|---|
| Hero for this wave | Shared cooldown, meter and any explicitly shared trigger budget | Leech, one critical explosion effect even with multiple granting items |
| Equipped copy | Independent timing, model, combo, magazine, link, field, growth and local device limits | Two Revolvers never share a sixth round. A Turret shot belongs to its deploying copy. |
| Action or flight | Stable attack identity, source snapshot, contact history and expiry | A volley is one action with several contacts. Boomerang clears its victim set only for the return leg. |
| Target life | Health, protection, shared recovery and target marks keyed by actor and life generation | A recycled agent never inherits shatter, pull allowance or an old projectile's kill credit. |
| Run | Inventory, stat sources, ledgers, offer state and verified reward attribution | A combat callback cannot directly pay a shop refund, extra XP or permanent credit. |

### Proposed resolution order

1. **Start once.** Identify the equipped copy, action, original family, damage class, source position and any parent. Snapshot offensive parameters at commitment for delayed attacks. New Turret shots are new actions, existing fields keep their dimensions. Check sight, availability and resources first. Spend rounds or charge at the declared successful action, never on a failed pool allocation. A successfully fired miss can still cost a round.
2. **Build one base.** Preserve `max(1, round((B × (1 + 0.55 × (tier−1)) + family × coefficient) × max(0.15,1 + Power/100)))` with the proposed E change. Preserve authored weapon conditions and their rounding points. Combine new matching percentage conditions additively in one bounded group. Apply conversion once, distribute integer remainder deterministically and skip zero portions. One eligible crit multiplier follows on the direct portion. A guaranteed crit replaces the roll. Never multiply a parent's already scaled damage by Power again.
3. **Resolve against the live target.** Respect availability, directional protection, immunity, armor and remaining HP. Match contact origin to actual swing, incoming trajectory or blast center. Use accepted loss, never requested damage or overkill, for storage and damage-based credit. A rejected hit can consume an existing roll or tick, but grants no new proc. Keep pending damage an estimate, never a promise of lethal ownership.
4. **Separate intrinsic hits from generated effects.** D can crit, leech and feed Hex. S and P cannot. Laser ticks are D, Slime is P, a delayed Mortar explosion is D, a return from Pan is S. A deployed weapon's own shot follows its row. For legacy saves retain Tome bounce critical and Leech eligibility without storage and FireStaff direct splash. Enemy attacks and reflected player-owned damage have distinct attribution.
5. **Choose trigger granularity per effect.** Preserve existing per-contact criticals and storage. Default a new offensive trigger to once per initiating action plus a hero-wide cooldown where many copies could multiply it. For example, the first accepted critical in a Shotgun volley can create one bounded S burst. It cannot trigger another burst, crit, leech, charge Hex or repeat on a sibling pellet. An effect applying to each victim must say so and have a victim cap. Each Laser tick can be an action, so the shared cooldown still matters.
6. **Pay a death once.** A legitimate player D, S or P lethal can pay the existing reward once per eligible life. Only the qualifying Snowball copy advances on its own direct finish. Generated enemies still permit live direct interactions but pay no kill, loot or growth. No new on-kill benefit for unpaid lives, cleanup, enemy kills or detonation. Generated bonus damage may finish a paid life, but cannot create another combat trigger. No assist payout or double drop.
7. **Limit feedback.** For a new damaging proc allow one generation, fixed target and event limits, deterministic selection and a documented overflow policy. Built-in finite chains, transfer and returns keep their own budgets. Never discard primary damage or committed rewards to make room for optional effects. Admit optional work before consuming its cooldown, defer no unbounded backlog and never emit from healing into healing. Bound repeated grants by stacking magnitude or unlocking once, without independent listeners per copy.
8. **Respect defenses and lifetime.** Enemy policy decides boss immunity, reduced elite windows, displacement budgets, navigation and recovery. Overlapping Holes share travel limits, freezing can prevent pull, and decoys cannot claim Champions. Do not reset recovery on a rejected application. Clear transient histories on expiry, life reuse and wave exit. Keep death priority on simultaneous resolution, with no new post-cleanup attacks.
9. **Protect resource boundaries.** Physical pickup, match, survival payout, refund, salvage and permanent access are distinct reasons. Never send a derived reward back through pickup. A Drone's own paid kills may drop real shards under the existing rules. New discounts, generators and per-copy efficiency must not make refunds, free shots or recursively generated resources self-funding. Do not assume one shard funds only one copy.

**Worked attribution example.** Suppose a direct crit requests 40 against a target with 7 HP remaining and actually removes 7. A covering uncapped Hex gains 1.05 storage, Leech gets one eligible contact, and the lethal has one owner. A crit-triggered blast could kill a neighbor and pay that neighbor's ordinary reward once. Neither that secondary loss nor a later Hex release contributes more storage. If the first victim is generated, the direct loss still supplies the live contact mechanisms while its death pays nothing.

## 11. Configuration and maintainability recommendations

Only necessary if the corresponding ideas are approved. Keep the existing run, catalog, battle and UI responsibilities. A table of numbers and a few explicit consumers suffice until actual content demonstrates a need for more.

| Single place to edit | Data to find there | Behavior that stays separate |
|---|---|---|
| Characteristic definitions alongside `VigilCatalog` | Stable ID, display key, unit, step or no step, access, effective bounds, common base and signed policy | Run combines sources, then resolves derived values. Level eligibility no longer depends on a contiguous array prefix. |
| Shared progression and combat tuning | Tier gains, pair amount, power floor, critical base and ceiling, Leech threshold and lock, Reach factors, named group bounds | One evaluation path for real values and previews. Keep shop and quality formulas under Run's existing transaction and reward authority. |
| Each arm and its named mechanic | Family, coefficient, base values, clock and range dimension, blast radius if present, reload, fuse, pulse, falloff, contact and device limits | Weapon code selects targets, moves, resolves contacts and resets state. Keep physical capacity limits distinct from ordinary tuning. |
| Enemy policy | Eligibility, resistance, protection, displacement and recovery ceilings | Enemy code validates a requested effect and safe movement. A weapon cannot grant itself boss-control permission. |
| Relic and calling records | Stable ID, signed amounts, copy limit, tier behavior, optional named rule and its inputs | A small dedicated handler owns each approved exception. Avoid a general scripting language, reflection or a universal trigger graph. |

### Preview and authoring consequences

- Keep raw sources available after capping. Display effective totals by default and explain debt, partial benefit and overflow on inspection. For example, Reach 58 plus 10 gives 60, effective +2. Dodge −2 plus 4 gives 2%, starting at effective zero. Never silently turn unused points into another reward.
- A mobile choice needs a short name, current → next, affected weapons and at most one important caveat. One possible card reads **Blast radius +20%** / **Mortar 2.5 → 3.0 m** / **Mines 2.0 → 2.4 m, trigger unchanged**. Show base shot gap and fixed recovery separately. Use expandable groups for offense, survival, movement and rewards. The current two columns of ten rows cannot absorb arbitrary additions without layout review.
- Preview a candidate transaction through the same rules as Buy, Manage, Rebuild and Price without spending, advancing RNG or writing a checkpoint. Distinguish a free-slot addition, a full-slot merge, a manual merge and recycling. Include affected pairs, lost timers or capacities for the next wave, post-purchase discounts, refunds and limits. Keep locked prices wave-sensitive. For a neutral sole Sword, another tier I gives two 16s. At capacity with one Sword and unrelated families it instead becomes one 22. Never advertise these contact examples as DPS.
- Separate generation order from stable identity. Adding a local feature must not require a stat row, a new enemy type or a save field by default. Validate unknown IDs, missing eligibility, contradictory signs, impossible capacities, zero divisors and upgrades with no consumer. Names, help and mechanics should draw their numbers from the same definitions.

### Compatibility and technical costs

- Current v1 (`../../docs/SAVE_FORMAT.md`; reference not included in this snapshot) requires exactly 19 bonus positions. Appending a stat directly to Count breaks that length check. Preserve stat IDs 0–18, weapon IDs 0–28, relic and calling IDs independent of display order. Keep retired Bow 0, FireStaff 2, Tome 4 and Crossbow 5 valid in existing equipment and offers, including locks, pairs and merges. No fresh distribution. Reserve removed IDs and explicitly map their saved meaning.
- Prefer a versioned reader if persistent choices expand. Validate old shape first, map old bonuses by ID including Harvest drift, initialize new independent bonuses to zero and rebuild derived gifts, relics and pairs exactly once. Preserve cleared wave, seed, balances, offers, locks and sold placeholders as unavailable. Reject invalid owned tiers, unsafe arithmetic and impossible stacks under an explicit compatibility policy. Never overwrite the old checkpoint after a failed conversion or import unrelated profiles.
- **Semantic migration is a separate decision.** A contact meter, universal Power and changed draw rules affect an ongoing build even when integers still fit. Prefer retaining prior behavior for resumed old runs until they end when feasible. A disclosed one-time conversion is simpler but changes the owner's build. Never silently relabel chance as a fraction of damage. A gear-derived value alone need not add a saved bonus slot. Keep wave-local state out of shop saves.
- Today `Hit` has a gear reference on selected paths only. Effects needing source identity require that information on relevant rays, devices, fields and contacts. Avoid permanent event history. Retain deterministic slot and target order, independent streams for combat, loot, schedules, rewards and market, and explicit draw ordering. Removing Leech rolls would shift later crit and dodge draws on the existing hit stream. Version the draw policy or preserve legacy consumption for resumed runs.
- The five pellet snapshot, four Chain contacts, Boomerang histories, flight capacities, swept contacts and device slots are real bounds. An extra count is a storage, targeting, rendering and Android workload decision. Keep hot paths allocation-free, reuse bounded buffers and measure before raising limits. A radius change also affects the number of eligible victims. Preserve models, cooldowns, pooled lifetimes, navigation checks and Windows support.
- If approved later, the highest-value contract checks concern preview versus purchase, drawing with saturated stats, legacy restoration and sold offers, per-copy versus shared cooldowns, source identity after recycling, and physical-only Drone charge. Existing run tests (`../../Assets/_Game/Tests/EditMode/VigilTests.cs`; reference not included in this snapshot) and device cases (`../../Assets/_Game/Tests/PlayMode/VigilWaveTests.Engineering.cs`; reference not included in this snapshot) identify affected expectations. No tests, builds, simulations or gameplay experiments were run for this document.

## 12. Open design questions for the Project Owner

The first three decisions shape the whole discussion. The remainder can stay open while comparing the candidate as a complete picture.

| Decision | Preferred answer | Choose differently if… |
|---|---|---|
| 1. Should families determine specialization or should any weapon be an easy pivot? | Hybrid C with flat family points and universal signed Power | Choose compact A for frictionless swaps, or B for deep tag construction. Keep device immunity only if an independent damage economy is an intentional identity. |
| 2. Should sustain reward frequency, damage or uncertainty? | Predictable contact meter with a shared lock, no full-health banking | Choose capped actual-loss credit for heavy hits or keep the chance roll for variance and simpler migration. |
| 3. What should a larger attack mean? | Reach for existing dimensions, Blast radius for five placed effects, one circle per field | Limit it to explosions if Hex overlap is the concern, or broaden to cone and width if melee coverage matters more than a simple unit. |
| 4. How much should level choices follow equipment? | One relevant option, three open, room for one future family. Make Magnet available. | Prefer uniform draws for stronger improvisation or keep Magnet on gear to protect pickup friction. |
| 5. What should be the reward for duplicates? | Independent actions and existing pairs, shared recovery and proc limits | A first-pair-only rule favors several families. Shared Hex credit favors spatial separation. |
| 6. Should a lone Lantern be able to set up its own shatter? | Allow an optional longer damage opening without extending freeze | Keep the strict window if cooperation between copies is central. Broaden consumption only if other weapons should actively shatter. |
| 7. Should the game permit a stranded Drone-only build? | Warn explicitly, favor one shared weak fallback if autonomy requires a viable attack | Keep the hard fuel dependency if accepting that risk is a meaningful player choice. |
| 8. How much power should survive a run? | Future content access only, with a guaranteed route if permanent currency exists | Thematic unlock groups avoid a second currency. Random discovery can supplement direct access if desired. |
| 9. What should an existing run experience after rule changes? | Preserve legacy semantics for its remaining life where feasible | An explicit conversion reduces maintenance but needs a clear owner decision about changed builds. |

**Gate.** Stop at 0.8.2 for Project Owner review. The item and character examples illustrate dependencies only. Detailed item exploration, subsequent design, implementation and balancing remain outside this authorization.
