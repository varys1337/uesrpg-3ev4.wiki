> **Legend**
>
> - **Automated** — implemented in system code and triggers through listed entrypoints  
> - **Automation not needed** — rules/UI-only or handled manually  
> - **Not Automated** — not implemented yet  
> - **Mechanics entrypoints** — primary file paths where automation lives  

---

## Table of Contents

- [Awareness Talents](#awareness-talents)
- [Combat Talents](#combat-talents)
- [Crafting](#crafting)
- [General](#general)
- [Intellectual](#intellectual)
- [Mobility](#mobility)
- [Resilience](#resilience)
- [Social](#social)
- [Spellcasting](#spellcasting)
- [Weapon Expertise](#weapon-expertise)
- [Racial](#racial)
- [Expanded Racial Talents](#expanded-racial-talents)
- [WIP Matrix — Traits](#wip-matrix--traits)

---

## Awareness Talents

| Talent | Automation status | Mechanics entrypoints |
|---|---|---|
| **Combat Senses** | Automated | `src/core/documents/combat.js` |
| **Honed Senses** | Automated | `src/core/traits/awareness-talents.js` |
| **One with All** | Automated | `src/core/traits/awareness-talents.js` |
| **Observant** | Automation not needed | — |
| **Hyper Awareness** | Automated | `src/core/traits/awareness-talents.js` (logic); `src/core/traits/combat-talents.js` (shared DoS choice helper) |
| **Keen Intuition** | Automated | `src/core/traits/awareness-talents.js` |
| **Invisible** | Automation not needed | — |
| **Light Sleeper** | Automation not needed | — |
| **Danger Sense** | Automation not needed | — |

---

## Combat Talents

| Talent | Automation status | Mechanics entrypoints |
|---|---|---|
| **Arms Master** | Automation not needed | — |
| **Berserker** | Automated | `src/core/conditions/frenzied.js` |
| **Controlled Anger** | Automated | `src/core/conditions/frenzied.js` |
| **Rage-fueled Frenzy** | Automated | `src/core/conditions/frenzied.js` |
| **'Tis But a Scratch** | Automated | `src/core/conditions/frenzied.js` |
| **Gladiator** | Automated | `src/core/combat/opposed-workflow.js` + `src/ui/apps/talents-settings.js` + `src/hooks/init.js` |
| **God of War** | Automated | `src/core/traits/combat-talents.js` |
| **Crackshot** | Automated | `src/core/combat/damage-automation.js` |
| **Crippling Strikes** | Automated | `src/core/combat/damage-resolver.js` + `src/core/traits/combat-talents.js` |
| **Killing Blow** | Automated | `src/core/stamina/stamina-dialog.js` |
| **Dauntless Bulwark** | Automation not needed | — |
| **Defender** | Automated | `src/utils/degree-roll-helper.js` + `src/core/combat/opposed-workflow.js` |
| **Duelist** | Automated | `src/core/traits/combat-talents.js` |
| **Exploit Advantage** | Automated | `src/core/combat/opposed-workflow.js` |
| **Champion** | Automated | `src/core/traits/combat-talents.js` |
| **Dual Fighter** | Automated | `src/core/combat/attack-tracker.js` |
| **Eye of Vengeance** | Automated | `src/core/combat/damage-resolver.js` + `src/core/traits/combat-talents.js` |
| **Fearsome** | Automated | `src/core/combat/opposed-workflow.js` + `src/core/combat/tn.js` + `src/core/traits/combat-talents.js` |
| **Follow-up Strike** | Automated | `src/core/combat/opposed-workflow.js` + `src/ui/apps/talents-settings.js` + `src/hooks/init.js` |
| **Lightning Reflexes** | Automated | `src/core/documents/combat.js` + `src/core/traits/combat-talents.js` |
| **Mighty Cleave** | Automated | `src/core/combat/opposed-workflow.js` + `src/ui/apps/talents-settings.js` + `src/hooks/init.js` |
| **Perfect Hit** | Automated | `src/core/combat/damage-automation.js` |
| **Precise** | Automated | `src/core/traits/combat-talents.js` |
| **Quick Draw** | Automation not needed | — |
| **Skirmisher** | Automation not needed | — |
| **Slash and Stash** | Automation not needed | — |
| **Sneak Attack** | Automated | `src/core/combat/damage-resolver.js` + `src/core/traits/combat-talents.js` |
| **Assassinate** | Automated | `src/core/combat/damage-resolver.js` + `src/core/traits/combat-talents.js` |
| **Shadow Strike** | Automation not needed | — |
| **Cutthroat** | Automated | `src/core/combat/damage-resolver.js` |
| **Thunder Charge** | Automated | `src/core/combat/opposed-workflow.js` |
| **Tricky Fighter** | Automated | `src/core/traits/combat-talents.js` |
| **Rapid Reload** | Automated | `src/ui/sheets/actor-sheet.js` + `src/ui/sheets/npc-sheet.js` |
| **Teamwork** | Automated | `src/core/traits/combat-talents.js` |
| **Back to Back** | Automation not needed | — |
| **Unarmed Prowess** | Automated | `src/core/combat/damage-resolver.js` |
| **Unrelenting** | Automation not needed | — |
| **Unstoppable Might** | Automated | `src/core/combat/opposed-workflow.js` |
| **Brawler** | Automated | `src/core/traits/combat-talents.js` |
| **Wrestler** | Automated | `src/core/traits/combat-talents.js` |

---

## Crafting

| Crafting Talent | Automation status | Mechanics entrypoints |
|---|---|---|
| **Alchemist (School)** | Automation not needed | *Deferred at the current dev stage — might be set up when crafting UI is introduced* |
| **Manifold Enchanter** | Automation not needed | *Deferred at the current dev stage — might be set up when crafting UI is introduced* |
| **Procedural Enchanting** | Not Automated | — |
| **Master Alchemist** | Automation not needed | *Deferred at the current dev stage — might be set up when crafting UI is introduced* |
| **Nothing Ventured, Nothing Gained** | Automation not needed | *Deferred at the current dev stage — might be set up when crafting UI is introduced* |
| **Trial and Error** | Automation not needed | *Deferred at the current dev stage — might be set up when crafting UI is introduced* |
| **Salvage Energy** | Automation not needed | *Deferred at the current dev stage — might be set up when crafting UI is introduced* |

---

## General

| General Talent | Automation status | Mechanics entrypoints |
|---|---|---|
| **Expert (Specialization)** | Not Automated | — |
| **Grandmaster (Skill)** | Not Automated | — |
| **Untouchable** | Not Automated | — |

---

## Intellectual

| Intellectual Talent | Automation status | Mechanics entrypoints |
|---|---|---|
| **Attention to Detail** | Automation not needed | — |
| **Businessman** | Not Automated | — |
| **Blending** | Automation not needed | — |
| **Interrogator** | Not Automated | *Create toggle to relate to interrogation test* |
| **Prediction** | Not Automated | — |
| **Scholar** | Automation not needed | — |
| **Tactician** | Not Automated | *Should be tracked by the group actor to refer to “allies”* |

---

## Mobility

| Mobility Talent | Automation status | Mechanics entrypoints |
|---|---|---|
| **Armored Agility** | Not Automated | — |
| **Assassin Strike** | Not Automated | — |
| **Catfall** | Automation not needed | — |
| **Ghost** | Automation not needed | — |
| **Hard Target** | Not Automated | *Should be activated manually by using the talent* |
| **Leap Up** | Automation not needed | — |
| **Step Aside** | Not Automated | — |
| **Swashbuckler** | Not Automated | — |
| **Unnaturally Agile** | Automation not needed | — |

---

## Resilience

| Resilience Talent | Automation status | Mechanics entrypoints |
|---|---|---|
| **Die-Hard** | Not Automated | — |
| **Unstoppable** | Not Automated | — |
| **Enduring** | Not Automated | — |
| **Iron Jaw** | Automation not needed | — |
| **Iron Will** | Not Automated | *Special toggle for an appropriate test* |
| **Meditation** | Not Automated | — |
| **Rapid Recovery** | Not Automated | — |
| **Stubborn** | Automation not needed | — |
| **Fearless** | Automation not needed | — |
| **Wall of Steel** | Not Automated | — |

---

## Social

| Social Talent | Automation status | Mechanics entrypoints |
|---|---|---|
| **Big Words** | Automation not needed | — |
| **Charlatan** | Automation not needed | — |
| **Into the Fire** | Not Automated | *Should be tracked by the group actor to refer to “allies”* |
| **Inspire Heroism** | Not Automated | *Should be activated manually by using the talent* |
| **Questioning** | Not Automated | *Special toggle for an appropriate test* |

---

## Spellcasting

| Spellcasting Talent | Automation status | Mechanics entrypoints |
|---|---|---|
| **Bend Reality** | Not Automated | *Should be activated manually by using the talent* |
| **Bladecaller** | Not Automated | *Requires Spells Milestone completed* |
| **Weapon Echo** | Not Automated | *Requires Spells Milestone completed* |
| **Creative** | Not Automated | — |
| **Cryomancer** | Not Automated | — |
| **Control** | Not Automated | — |
| **Depth of Understanding** | Automation not needed | — |
| **Electromancer** | Not Automated | — |
| **Living Armory** | Not Automated | *Upkeep workflow extension* |
| **Magicka Cycling** | Not Automated | — |
| **Master of Magicka** | Not Automated | — |
| **Flow of Magicka** | Not Automated | *Should be activated manually by using the talent* |
| **Healer** | Not Automated | *Should be activated manually by using the talent* |
| **Mage Guard** | Not Automated | — |
| **Arcane Defender** | Not Automated | — |
| **Methodical** | Not Automated | — |
| **Overcharge** | Not Automated | — |
| **Pyromancer** | Not Automated | — |
| **Spell Sword** | Not Automated | *Requires Items Milestone completed* |
| **Strong Willed** | Not Automated | — |
| **Seasoned Conjurer** | Not Automated | — |
| **Unfettered Conjuration** | Not Automated | *Requires Spells Milestone completed* |
| **Taskmaster** | Not Automated | *Requires Spells Milestone completed* |
| **Master of the Hordes** | Not Automated | *Requires Spells Milestone completed* |
| **Trickster** | Automation not needed | — |
| **Void Channeler** | Not Automated | *Requires Spells Milestone completed* |
| **The Mending Tides of Oblivion** | Not Automated | *Requires Spells Milestone completed* |

---

## Weapon Expertise

| Weapon Expertise Talent | Automation status | Mechanics entrypoints |
|---|---|---|
| **Bearded Warrior** | Not Automated | *Should be activated manually by using the talent* |
| **Beast of Steel** | Not Automated | *Should be activated manually by using the talent* |
| **Blademaster** | Not Automated | *Should be activated manually by using the talent* |
| **Bruiser** | Not Automated | *Should be activated manually by using the talent* |
| **Cleaver of Men** | Not Automated | *Should be activated manually by using the talent* |
| **Daisho** | Not Automated | — |
| **Death by a Thousand Cuts** | Not Automated | — |
| **Dart Thrower** | Not Automated | — |
| **Executioner** | Not Automated | — |
| **Firing Line** | Not Automated | — |
| **From Oblivion's Heart** | Not Automated | — |
| **Halberdier** | Not Automated | *Should be activated manually by using the talent* |
| **Hammerblow** | Not Automated | — |
| **Kensai** | Not Automated | — |
| **Knife Fighter** | Not Automated | — |
| **Monster Hunter** | Not Automated | — |
| **Point Blank** | Not Automated | — |
| **Power Draw** | Not Automated | — |
| **Pugilist** | Not Automated | — |
| **Red Legion Throw** | Not Automated | — |
| **Rip and Tear** | Not Automated | — |
| **Riposte** | Not Automated | — |
| **Simple, Yet Effective** | Not Automated | — |
| **Slinger's Wail** | Automation not needed | — |
| **Staff Mastery** | Not Automated | — |
| **Viper’s Eye** | Not Automated | — |
| **The Whirling School** | Not Automated | *Should be activated manually by using the talent* |

---

## Racial

| Racial Talent | Automation status | Mechanics entrypoints |
|---|---|---|
| **Altmer — Blood of Aldmeris** | Automation not needed | *Can be set up with Activation tab of a Talent* |
| **Altmer — Highborn** | Automation not needed | *Can be set up with Activation tab of a Talent* |
| **Argonian — Child of the Sap** | Not Automated | *Can be partially set up with Activation tab of a Talent* |
| **Argonian — Histskin** | Not Automated | *Should be activated manually by using the talent + toggle for respective tests* |
| **Bosmer — Nature’s Blessing** | Not Automated | *Can be set up with Activation tab of a Talent* |
| **Bosmer — Lord of the Hunt** | Automation not needed | — |
| **Breton — Lionheart** | Automation not needed | *Can be set up with Activation tab of a Talent* |
| **Breton — Dragonskin** | Not Automated | *Should be activated manually by using the talent* |
| **Dunmer — Ancestor’s Protection** | Automation not needed | *Can be set up with Activation tab of a Talent* |
| **Dunmer — Ancestor’s Wrath** | Automation not needed | *Can be set up with Activation tab of a Talent* |
| **Imperial — Red Diamond** | Not Automated | *Requires Character Generation milestone completed* |
| **Imperial — Imperial Luck** | Not Automated | *Requires Character Generation milestone completed* |
| **Khajit — Eye of Night** | Not Automated | — |
| **Khajit — Eye of Fear** | Automation not needed | *Can be set up with Activation tab of a Talent* |
| **Nord — Sons of Skyrim** | Not Automated | — |
| **Nord — Woad** | Automation not needed | *Can be set up with Activation tab of a Talent + Active Effect* |
| **Orsimer — Wrothgarian** | Automation not needed | *Can be set up with Activation tab of a Talent + Active Effect* |
| **Orsimer — Malacath's Fury** | Not Automated | *Should be activated manually by using the talent* |
| **Redguard — High Men** | Automation not needed | *Can be set up with Activation tab of a Talent + Active Effect* |
| **Redguard — Adrenaline Burst** | Not Automated | *Should be activated manually by using the talent* |

---

## Expanded Racial Talents

> Out of scope of current development.

---
