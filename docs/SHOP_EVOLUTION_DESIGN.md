# The Last Vigil — 0.8.5.4 Consolidated Design Specification

> Public consultation export, 2026-12-17. Gameplay/design content from the source snapshot; unavailable internal links are replaced with textual references. The 0.9 mechanics are approved design, not implemented gameplay. This consultation may challenge them; it does not authorize implementation. For current 0.8 runtime status and newer tuning see [CURRENT_BASELINE.md](CURRENT_BASELINE.md).

**Status: Project Owner approved the consolidated design and Z01–Z04 on 2026-12-15. Design scope frozen. The owner subsequently approved the twelve-task implementation plan and authorized documentation-only synchronization in 0.8.5.5. This design document alone does not authorize implementation; the active gate and separately approved task Issue govern execution.**

This document consolidates the owner's provisional decisions E01–E55, L01–L08, G01–G10, D01–D10, C01–C09, X01–X11 and Y01–Y08 (111 decisions), the earlier 0.8.2/0.8.3 principles and the 82-candidate catalog. The catalog is retained in full. Candidate numbers are starting points, not balance targets or measured outcomes. Closure decisions Z01–Z04 below are approved as design and preparation policies. Specific unset tuning values and edge-contract proposals still require approval before their owning implementation tasks. Where a new decision supersedes a historical report, the newer decision governs. This documentation-only synchronization does not represent a Unity change or runtime verification.

## 1. Scope and provenance

- Unity 3D movement-only arena roguelite, 25 active weapons, four weapon families, eight existing callings, 20-wave campaign, optional Endless. Preserve independent weapon copies and automatic attacks. Android remains the primary target; Windows is a development/playtest target and Web remains secondary. Character redesign, global balancing and metaprogression belong to 0.9, 0.10 and 1.0 respectively.
- Public design reference: [pinned 0.8.3 decisions and catalog](https://github.com/destinyApproaching/TheLastVigil-Design/blob/0c1cf36ed492d987d7682a0bacb6532d017e1c4b/APPROVED_DECISIONS.md). Historical implemented baseline: [0.8.1 audit](https://github.com/destinyApproaching/TheLastVigil-Design/blob/0c1cf36ed492d987d7682a0bacb6532d017e1c4b/Reports/ShopEvolution/SHOP_STATS_ECONOMY_AUDIT_0_8_1.md). Geometry and weapon mechanics: [0.6.6.2 audit](https://github.com/destinyApproaching/TheLastVigil-Design/blob/0c1cf36ed492d987d7682a0bacb6532d017e1c4b/Reports/WeaponDiversity/WEAPON_SCALING_SYNERGY_AUDIT_0_6_6_2.md).
- Historical save baseline: v1 saves at shop boundaries; no active combat state. Current v1 relics have tiers, and legacy weapon IDs remain loadable. The approved replacement model uses the versioned compatibility boundary in Z01. See the current public baseline for the subsequent Save V2 delivery.
- Owner approvals after the pinned public snapshot come from the design conversation and are consolidated here. No claim of exhaustive combination testing or measured balance.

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

## 9. Approved closure decisions and remaining task prerequisites

**Z01 — Versioned checkpoint boundary (approved).** Use v2 for new runs; no automatic conversion of v1 tiered Relics, old Leech/Harvest/quality or retired weapon loadouts into the new design. Keep the v1 checkpoint unmodified and clearly report that the new build starts a new run; preserve existing best-wave record and settings. Do not import inherited ARPG/arena gear. Validate IDs, counts, finite values, capacity, paid bases, balances and pending operations; reject invalid saves without silently creating resources. V2 persists run seed and RNG stream/counters, level/XP/raw bonuses, calling and equipment with IDs/tiers/basis, Item instances, Relics/vow, capacity, wallet/bank/provenance, Hungry Crowd remainder, wave phase, reward payload and consumed IDs, shop slots including sold/lock/base price, special offer and reroll count. Persist at durable post-wave/reward/shop boundaries before presenting a reward that can be claimed, and atomically with claims/transactions. Restore exact pending selection rather than regenerate. At combat start preserve the pre-wave checkpoint, no active enemy/timer/projectile state. As with current design, interrupted combat may restart that wave from pre-wave state; this does NOT prevent all retry/force-close exploits. Never duplicate a committed reward. Platform durability and failed-write handling must be tested. No save keys or migration code authorized yet.

**Z02 — Initial tuning profile (approved policy; individual unset values open).** Keep all candidate effects, rarity/caps and event cadence as initial working profile where already specified; choose one explicit centralized baseline for currently unset numbers during 0.8.5.5, before the owning implementation task. No unapproved silent balance decisions by Codex. Required before respective tasks: stipend formula, bank rounding/cap/provenance, Drone passive interval/rate, price base table and moderate growth, weapon-tier and Item/level-quality probability tables, Luck response weights/drop probability and salvage amounts, reroll formula, level-up increments including Magnet/Area/Critical damage/Periodic, stat and geometry bounds, special reward schedule beyond campaign, compatible reward fallback. Candidates discussed but not approved as final: base refund 40%, Discount cap40%, 75/100% bank carry, 85/15 crate split; starting stipend 12+3(w−1) is one option, not an agreed formula. Separate tuning from mechanics; no global balancing until 0.10. Initial configuration must be explicit and reproducible, not "tune later" empty placeholders.

**Z03 — Technical edge-contract closure (approved process; specific open contracts require review).** Before owning coding task, resolve the exact damage final rounding/floors and fractional residue accounting, fixed defense/immunity rules, Ashen per-life pool cap/unit/admission and overlapping schedules (overflow D), Poison full-stack replacement, simultaneous event order, Hex synchronized Area extension vs fixed storage radius, Frost Shatter-window duration, Grail targeting/storage cap and bounded optional-event admission. Also specify geometry floors/angle caps and device/contact budgets for mobile. Recommended defaults for review: clamp nonpositive damage before acceptance, no artificial damage from zero P multiplier, fractional P retained only inside its life/effect; final accepted positive D may keep historical minimum 1 where intended, never bypass immunity. Extra Hex synchronized radius applies only to release, does not retroactively collect storage. Prefer deterministic weakest-stack replacement when stronger Poison arrives; otherwise refresh duration without changing existing strength. These are proposals, not prior approvals. If an edge cannot be resolved from approved contracts without altering gameplay, obtain owner decision rather than inventing a rule. No extra brainstorm round about already approved concepts.

**Z04 — Design freeze and staged handoff (approved).** The consolidated mechanics and whole 82-entry candidate catalog are approved for planned implementation, subject to separate task authorization. Freeze the scope, not the numerical balance. Resolve the specific Z02/Z03 prerequisites in task specifications and owner review. No implementation permission follows from design approval alone. Prepare the 0.8.6–0.8.9 task sequence and source-baseline verification in 0.8.5.5; only write repository documents/create issues with separate explicit authorization. Character changes, metaprogression, global numerical balancing and new catalog expansions outside scope.

## 10. Approved implementation order (execution not authorized)

| Gate | Intended scope | Acceptance focus |
|---|---|---|
| 0.8.6 Characteristics | Stable stat identities, raw/effective ledger, damage attribution, Leech/health, geometry, timing, critical/Periodic foundations; integrate with current combat. | Focused deterministic boundary tests; all 25 weapon rows, positive/negative/capped values; no duplicate defense, overkill heal or control bypass. Keep intermediate runtime coherent. |
| 0.8.7 Items & Relics | Data-driven 38 Items, 28 ordinary Relics, 12 Keystone, 4 vows, all explicit effect scopes and compatibility. | Each catalog entry individually exercised; high-risk combinations X01–X11, budget/ICD, no recursion; content wiring and UI preview, no free healing. |
| 0.8.8 Shop & Economy | Separate reward/quality streams, five-slot market, lock/reroll, historical cost basis, capacity, trophies, vows, economy ledger and versioned checkpoint. | Atomic transactions, failure/restore tests, exhausted pools, duplicate prevention, correct paid/physical/bank/XP/fuel accounting, campaign/Endless. |
| 0.8.9 Technical finalization | Integrated behavior and release validation. | Appropriate Core/Full suites, representative normal-speed runs, Android performance and physical-device validation status; actual results distinguished from staged tests. Owner acceptance separate. |

The approved detailed sequence is recorded in the twelve-task implementation plan (reference outside public snapshot). Each task requires a separate owner authorization and its resolved Z02/Z03 prerequisites.

Dependencies: stat/damage contracts before effect consumers; effect IDs and inventory/capacity interfaces coordinated before economy integration. Plan compatible intermediate states; do not make incomplete catalog live in normal runs without an approved transitional rule. Use one issue per approved task, pinned verified source SHA, clear scope and acceptance evidence. Follow repository AGENTS/TESTING/CODEX_WORKFLOW. No automatic commit/push or issue closure without authorization. Technical correctness is not a claim of fun or final balance; 0.10 follows 0.9.

## 11. Traceability index

E01–E07 foundational economy §5; E08–E15 shop §6; E16–E23 quality/Luck/level-up §6; E24–E30 special acquisition §5; E31–E38 capacity/pricing/refunds §6; E39–E46 controlled randomness §6; E47–E55 economic synergy/final contracts §5–6; L01–L08 healing §2–3; G01–G10 geometry §4; D01–D10 damage §3–4; C01–C09 stat limits/timing/preview §2–4; X01–X11 §7; Y01–Y08 §5–6 and approved save closure §9. Catalog §8 and prior A01–A06 §7. This grouped index is not a substitute for source review in specific technical issues. The 111 preliminary mechanical decisions are consolidated under the approved design freeze. Z01–Z04 add four closure decisions (115 total in these numbered groups). They are not implemented tests or independently verified mechanics.
