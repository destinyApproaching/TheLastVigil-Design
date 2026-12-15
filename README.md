# The Last Vigil — Design context

This standalone, documentation-only snapshot is for independent game-design review.
It is not the Unity project, a source-code export, or a request to implement changes.
Historical implementation audit source revision: `bb4855657565ed33429de9a961b5ac65cf18a9d3`.

## Read first

1. [Current decisions and 82-candidate Items & Relics catalog](APPROVED_DECISIONS.md) — provisional owner decisions through 0.8.3; supersedes older design proposals where they conflict. Start here for 0.8.4 economy review.
2. [0.8.1 source-based audit](Reports/ShopEvolution/SHOP_STATS_ECONOMY_AUDIT_0_8_1.md) — implemented characteristics (19), active weapons (25), relics (24), callings (8), progression, economy, market, persistence and wave/resource exposure.
3. [Enemy and wave design](docs/ENEMY_DESIGN.md) — ordinary enemies (20), elites (6), bosses (3) and wave archetypes.
4. [0.8.2 original brainstorming report](Reports/ShopEvolution/CHARACTERISTICS_BRAINSTORM_0_8_2.md) — historical proposals, NOT final design or implementation.
5. [Weapon roster](Reports/WeaponDiversity/WEAPON_ROSTER_0_6_6_1.md) and [weapon scaling audit](Reports/WeaponDiversity/WEAPON_SCALING_SYNERGY_AUDIT_0_6_6_2.md) — supporting historical context; prefer the newer 0.8.1 audit for current rules.

## Game overview

The Last Vigil is a Unity 3D arena action roguelite with automatic, independently timed weapon attacks and player-controlled movement. Android is the primary target; Windows is used for development and playtesting. A run consists of 20 campaign waves, with optional Endless continuation. Players acquire weapons, passive relics and characteristic upgrades. Weapon families, slot limits, positioning, enemy mechanics and resource collection shape the build.

## Status and reviewer instructions

0.7 is technically accepted; poor sustained enemy density and uneven resources remain deferred gameplay concerns. 0.8.1 is a static audit. 0.8.2 characteristics and 0.8.3 Items & Relics have been provisionally agreed in design discussion. All 82 candidates remain for further review; no gameplay implementation follows from these approvals. The current independent consultation is 0.8.4 — Shop, Rarity & Economy. Shop structure, rarity odds, prices, reward schedules, capacity and economy rules are still open. Consolidated design approval precedes implementation; character identity is a later design topic. Do not design 0.10 or 1.0 at this time.

Distinguish implemented behavior, provisional decisions, speculative examples and untested balance hypotheses. Challenge economic tradeoffs and identify contradictions, but do not silently override provisional owner decisions. Focus on meaningful choices and controllable movement in an automatic combat system. Do not set final tuning values or implement anything. Read all relevant documents before advising; identify evidence by relative file and section. No repository write access is needed.

This reviewed export retains the gameplay content of the original reports from the indicated revision. Editorial changes: unavailable links are converted to labeled textual references, two private repository URLs are removed, the one absolute Windows path is made relative, and historical context notes are added. References outside this snapshot are not accessible evidence. The decisions document is a separate editorial summary of the owner's subsequent discussion. No source code or assets are included. This snapshot is for design consultation; it does not grant a license to reuse the game or its documentation.
