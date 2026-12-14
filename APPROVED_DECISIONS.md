# Design decisions — 0.8.2 (provisional owner approval)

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

Vitality, Renewal, Leech, Armor, Dodge, Pace, Power, Melee, Ranged, Arcane, Engineering, Attack speed, Critical chance, Critical damage, Reach, Area, Luck, Harvest, Magnet. Periodic damage is an additional conditional candidate. The final roster may change after item and character design. Discount and Fruit healing remain specialized properties, not discarded mechanics.

## Current design directions for discussion, not additional approved decisions

- Life steal: use actual accepted HP loss, not requested or overkill damage. A shared, configurable healing-rate/burst budget should prevent unlimited sustain from crowds or duplicates. Exact limits, fraction/reset rules and generated-enemy eligibility are open. Contact-count healing could instead be a unique item or character rule.
- Reach versus Area: e.g. spear length versus width; mortar placement range versus blast radius; orbit radius versus contact thickness. Geometry coefficients, bounds, mine trigger consistency, Warhammer's radius and Snowball/Pan eligibility require explicit decisions. Do not automatically scale every weapon dimension.
- Periodic damage: explore renewable or bounded stacking effects and conversion of direct damage into periodic damage. Burning, poison, bleeding and curse are examples, not an approved status roster. A shared periodic damage stat should be justified by usable sources beyond Sticky Slime. Default nonrecursive effects and accurate attribution; detailed proc eligibility is open.
- Items may grant extra projectiles, penetration, projectile speed, bounces, chain count, named effect durations, reload speed, device capacity/efficiency, specific control or healing effects. These need not become global level-up characteristics.
- Possible weapon changes: Frost Lantern shatter window separate from freeze; Drone-only fuel-starvation fallback; local item modifiers for Sniper, Shotgun, Pan and Boomerang. No weapon redesign is approved yet beyond the implications of the twelve principles.
- Permanent progression proposal: unlock characters, weapons and items through achievements and earned permanent currency, with guaranteed access and optional random containers. This is exploratory. Prefer distinguishing unlocked eligibility from permanent run power. No final currency count, unlock price, achievement, container or profile policy.
- Separate balance numbers from mechanical rules. Avoid automatic chains of procs, duplicated formulas, inconsistent previews and speculative universal frameworks. Maintain Android performance. Existing saves need a deliberate compatibility decision before implementation.

## Scope

The current task is independent creative design of items and relics. Review all existing 24 relics and their actual signed effects, tiers, limits, and interactions from the audit. Challenge item categories, stacking, rarity, meaningful tradeoffs and synergies. Consider all 25 weapons and eight callings, and the proposed permanent unlock system. Do not fix final item counts or numerical balance, implement gameplay changes, or design later 0.10/1.0 milestones. The owner makes final decisions. Astra remains the implementation agent; outside models are design consultants.
