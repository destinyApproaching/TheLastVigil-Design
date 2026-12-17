# 0.9 Character Identity — Revised / Design Freeze

**Owner approved R01–R12, including R09.1 and F01–F09, 2026-12-17.** This supersedes the original 0.9.2/0.9.3 design at revision `76607ced76dea27ab104d7060a3fcdc93aec2374`. Design approval is not runtime, balance or release acceptance. All numerical values are the initial approved tuning profile; later changes require evidence and owner approval. Follow the [implementation plan](CHARACTER_IDENTITY_IMPLEMENTATION_PLAN.md). Retain accepted 0.8 shared contracts except explicitly superseded here; report source/specification conflicts before affected implementation.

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
