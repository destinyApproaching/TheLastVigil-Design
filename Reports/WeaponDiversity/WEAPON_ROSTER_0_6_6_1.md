# Vigil active weapon roster · 0.6.6.1

> Documentation snapshot: source references not included here are historical references, not accessible evidence. Gameplay data is retained. For the current provisional design decisions, read [APPROVED_DECISIONS.md](../../APPROVED_DECISIONS.md). Use the newer audit for any superseded implementation details.

The Project Owner accepted 0.6.5.5 (`WEAPON_DIVERSITY_0_6_5_5.md`; reference not included in this snapshot) at `08a2e559509975666bb3ef49ff48ff329bd1b399`. Implementation, Core and the Windows player use `e91aa1a7d01a23e77f7f4bb7a1f9a09cdc27eb6d` on main. Owner verification pending.

## Acquisition

| Family | Active identities and checkpoint IDs |
|---|---|
| Melee (7) | Sword 1, Spear 3, Warhammer 7, Fists 8, Kick 25, Orbit Blades 26, Frying Pan 27 |
| Ranged (8) | Revolver 9, Shotgun 10, Automatic Rifle 11, Sniper Rifle 12, Boomerang 13, Slingshot 14, Mortar 15, Snowball 28 |
| Elemental (6) | Chain Lightning 16, Laser 17, Frost Lantern 18, Sticky Slime 19, Hex Totem 6, Black Hole 20 |
| Engineering (4) | Turret 21, Mines 22, Collector Drone 23, Scarecrow 24 |

VigilCatalog (`../../Assets/_Game/Gameplay/Vigil/VigilCatalog.cs`; reference not included in this snapshot) separates 25 ActiveWeapons from 29 Arms. VigilRun.Roll (`../../Assets/_Game/Gameplay/Vigil/VigilRun.cs`; reference not included in this snapshot) draws uniformly from the active list. The 40% owned preference selects uniformly among eligible slots, including duplicates. An all-legacy inventory keeps the original active draw. At most eight stack entries, no rejection sampling. Initial stock, wave refresh, paid reroll and fallback when all relics are capped share this path. Crates give relics or coins and levels give stats. No other normal weapon source. Streams, slot probabilities, tier rules and economy are unchanged. Identical state and seed replay within this revision. Earlier sequences may differ.

**Retired from new distribution** · Longbow/Bow 0 (Yew bow), Cinder Staff/FireStaff 2 (Ember rod), Oath Tome/Tome 4 (Storm book), Crossbow 5 (Arbalest). Checkpoint v1 (`../../docs/SAVE_FORMAT.md`; reference not included in this snapshot) keeps existing equipment, tiers, duplicate contributions, combat, offers and locks. Buy, combine and recycle as usual. An unlocked refreshed or sold offer cannot generate another legacy arm. Unknown IDs still fail. No conversion, replacement, compensation or reset. No changes to models, rig references, shared WeaponKind or historical modes.

## Starter cards in display order

| Calling | Unlock / slots | First page | More Arms |
|---|---|---|---|
| Gatekeeper | Open / 6 | Sword, Fists, Warhammer | Kick, Orbit Blades, Frying Pan |
| Poacher | Open / 6 | Automatic Rifle, Revolver, Shotgun | — |
| Pyromancer | Open / 6 | Laser, Frost Lantern, Chain Lightning | — |
| Artificer | Open / 6 | Turret, Mines, Scarecrow | Hex Totem, Black Hole, Mortar |
| Blood knight | Wave 3 / 6 | Sword, Spear, Frost Lantern | — |
| Grave robber | Wave 6 / 6 | Scarecrow, Slingshot, Boomerang | — |
| Penitent | Wave 10 / 2 | Laser, Sniper Rifle, Shotgun | — |
| Revenant | Wave 15 / 8 | Snowball, Sticky Slime, Automatic Rifle | — |

Sword, Spear and Warhammer display as Falchion, Pike and Maul. Five same-family substitutions preserve every other card, gift and limit. Ten pages cover all 24 eligible starters. Choose one tier I weapon. Scarecrow replaces the solo Drone on Artificer. The Drone remains shop-only, starts empty and needs five physical shard units per shot. The starter warning is removed. Recycling other arms can still leave a Drone without a source of kills.

## Validation · Windows, Unity 6000.3.29f1 · 2026-12-13

| Check | Result | Wall time | Local evidence under Logs/ |
|---|---|---:|---|
| Focused EditMode, VigilTests during implementation | 42/42 | 13.8 s | Validation/20261213-224422-Focused |
| Core once, clean e91aa1a | 68/68 EditMode + 67/67 PlayMode | 109.5 s | Validation/20261213-224537-Core |
| VigilWindows, one build | Succeeded, 120,805,066 reported bytes, zero errors | 8.94 s build, 18.165 s runner | WeaponDiversity0661/VigilWindows.log |
| Isolated legacy shop, seed 713 | Exit 0, Bow, locked Crossbow II kept across reroll and bought, Collector Drone on refresh, wave 2 with 49 coins and 7 stored | 7.69 s | WeaponDiversity0661/vigil-roster-smoke.log |
| Isolated fresh start, live seed | Exit 0, Gatekeeper Sword, 25 kills, 22 shards, 3 stored, upgrade, second Sword purchased, lock and wave 2 | 26.46 s | WeaponDiversity0661/vigil-smoke.log |

**Player** · `Builds/TheLastVigil/WeaponDiversity0661/Windows/TheLastVigil.exe`

No test failures, skips or inconclusive results. EditMode (`../../Assets/_Game/Tests/EditMode/VigilTests.cs`; reference not included in this snapshot) covers all IDs and starter eligibility, 128 seeds, restored rerolls, slot weighting, exhausted relics, rejected IDs and all four legacy transaction fixtures. Windows checks (`../../docs/TESTING.md#application-identity`; reference not included in this snapshot) use scripted input at 1280×720 on RTX 3080. The legacy fixture stages v1 data in an isolated profile. No owner checkpoint used. Three existing WorldNavigation obsolescence warnings and a DX12 info queue query failure in both player logs. Unity MCP was unavailable. Repository batch runners provided compilation and test evidence.

Full was outside this local acquisition change. Shared combat, serialization and economy paths were untouched. Previous Full 473/473 belongs to 0.6.5.5. No captures, presentation review, Web, Android, sustained performance or balance testing. Comprehensive regression remains scheduled for 0.6.7.3.
