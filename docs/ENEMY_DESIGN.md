# Enemy and wave design · 0.7.7

> Documentation snapshot: source references not included here are historical references, not accessible evidence. Gameplay data is retained. For the current provisional design decisions, read [APPROVED_DECISIONS.md](../APPROVED_DECISIONS.md). Use the newer audit for any superseded implementation details.

This is the design reference for The Last Vigil in SurvivorsRun (`../Assets/_Game/Scenes/SurvivorsRun.unity`; reference not included in this snapshot). It builds on the accepted 0.7.1 audit (`../Reports/EnemyDiversity/ENEMY_WAVE_AUDIT_0_7_1.md`; reference not included in this snapshot). The 0.7.4 baseline (original private revision) has the same gameplay as the audited revision. The owner accepted 0.7.4 (original private revision), Group A (`../Reports/EnemyDiversity/ENEMY_DIVERSITY_0_7_5_1.md`; reference not included in this snapshot), Group B (`../Reports/EnemyDiversity/ENEMY_DIVERSITY_0_7_5_2.md`; reference not included in this snapshot), Group C (`../Reports/EnemyDiversity/ENEMY_DIVERSITY_0_7_5_3.md`; reference not included in this snapshot) and Group D (`../Reports/EnemyDiversity/ENEMY_DIVERSITY_0_7_5_4.md`; reference not included in this snapshot). Group E (`../Reports/EnemyDiversity/ENEMY_DIVERSITY_0_7_5_5.md`; reference not included in this snapshot) and all 20 ordinary identities are accepted.

| Status | Meaning |
|---|---|
| Approved in 0.7.2–0.7.3 | The identities in Groups A–E, six elites, three bosses with the listed phase order and ten wave concepts. Twins are one identity with two bodies. Children and the shadow are variants of existing bodies. |
| Fixed constraints | Movement alone, automatic combat, 32 active enemies at most, 20 timed waves, intermissions, shop and optional Endless. Keep elite encounters at 5, 10 and 15 and the boss encounter at 20. Preserve the completion rules below. |
| Provisional design | All new numbers, geometry, interactions, reward policy, composition and scheduling below are implementation targets for review. Existing values serve as starting points. Balance and comprehensive gameplay effectiveness testing belong to 0.10. |
| Approved selection | The owner accepted all 29 enemy identities and the seed-based special policy below. The owner accepted the integrated waves in 0.7.7 (`../Reports/EnemyDiversity/ENEMY_DIVERSITY_0_7_7.md`; reference not included in this snapshot). See the 0.7.8 (`../Reports/EnemyDiversity/ENEMY_DIVERSITY_0_7_8.md`; reference not included in this snapshot) technical evidence. |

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

## Implementation order

Resolve dependencies in the first group that needs them. Extend the existing Vigil enemy state, spawn loop, hit path and warnings. Keep the inherited EnemyBrain disabled. No universal AI framework, advance construction of later systems, generator run or asset replacement.

| Stage | Scope | First dependency and focused evidence for that stage |
|---|---|---|
| 0.7.5.1 | Group A | Characterize preserved pursuit and shooting. Add directional hit context, a timed disc and readable fan gaps. Check coverage, shared control and rear hits. |
| 0.7.5.2 | Group B | Add bounded lane travel, landing checks, temporary eligibility and all-life counting. Check blocked travel, reacquisition and reuse. |
| 0.7.5.3 | Group C | Distinguish enemy damage from player credit. Add finite patches, remote marks and swept rings as needed. Check chain deaths, slow removal and safe routes. |
| 0.7.5.4 | Group D | Reserve child slots and suppress generated rewards. Bound heals and aura coverage. Check full population, one generation, lost recipients and overlapping sources. |
| 0.7.5.5 | Group E | Add hostile reflection, paired life links and retaliation cooldown. Check corner expiry, Pan, partner recycling and simultaneous hits. |
| 0.7.6.1 | Elites | Reuse ordinary actions with special control, sequences, summons and one short path buffer for Echo. Check single HUD identity, support and interruption. |
| 0.7.6.2 | Bosses | Compose phases and preserve boss immunity. Check transition cleanup, reachable close openings and unchanged completion. Use the approved selection at integration. |
| 0.7.7 | Wave diversity and integration | Integrate timing, placement, quotas, encounter labels and deterministic selection within approved scope. Check all 20 rows, v1 resume, shop, timeout and Endless. |
| 0.7.8 | Technical finalization | Verify navigation, combat and economy regressions, life cleanup, retained pools, allocations, warning readability and Android horde budgets with Windows support. Record evidence and remaining limits. |

Future checks should extend wave and targeting (`../Assets/_Game/Tests/PlayMode/VigilWaveTests.cs`; reference not included in this snapshot), elemental (`../Assets/_Game/Tests/PlayMode/VigilWaveTests.Elemental.cs`; reference not included in this snapshot), engineering (`../Assets/_Game/Tests/PlayMode/VigilWaveTests.Engineering.cs`; reference not included in this snapshot) and contact and Snowball (`../Assets/_Game/Tests/PlayMode/VigilWaveTests.Final.cs`; reference not included in this snapshot) coverage by risk. The roadmap (`ROADMAP.md`; reference not included in this snapshot) reserves comprehensive balance and gameplay acceptance for 0.10. Stop at the current gate (`PROJECT_STATE.md`; reference not included in this snapshot).
