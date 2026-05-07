# UESRPG 3ev4 — Attribute Keys for Active Effects (Foundry VTT v14)

- **Active Effects (AE)**: Item → *Active Effects* tab → *Changes* (or Actor effects), and
- any automation that emits Active Effects (talents, traits, powers, combat advantage, etc.)

If you set a key that the system never reads, nothing will happen (even if Foundry allows you to store it).

---

## How UESRPG reads Active Effects

- Only **ADD** and **OVERRIDE** are interpreted by the UESRPG evaluator.
- Values must be **numeric** (number or numeric string), except for **typed damage** (see below).
- Priority matters for OVERRIDE (highest priority wins). ADD always stacks.

These lanes usually live under `system.modifiers.*`.

### Direct boolean flags (also supported)
Some keys are **booleans** read straight from `actor.system` (Foundry applies the AE change to data; UESRPG then checks it).

Typical examples:
- `system.traits.immunity.*`
- `system.traits.movement.*`
- `system.traits.condition.*`

Use **OVERRIDE** for boolean flags. Value can be `true`, `false`, `1`, `0`, `"true"`, `"false"` (truthy/falsey is what matters).

### Context-gated effects (advanced)
Some temporary combat effects are only meant to apply in a specific context (e.g. “only vs this opponent”, “only melee attacks”).

Convention used by UESRPG:
- Put conditions in `effect.flags.uesrpg-3ev4.conditions` as an object, e.g.
  - `opponentUuid`
  - `attackMode` (`melee|ranged|magic`)
  - `itemUuid`
  - `requireIsolatedDuel` (special boolean; evaluated dynamically)

Legacy effects that still store conditions under `effect.flags.uesrpg.conditions` are read through the system's fallback helper, but new content should use the canonical `uesrpg-3ev4` flag scope.

> If an effect has `flags.uesrpg-3ev4.conditions`, **all present conditions must match**, or the change is ignored for that evaluation pass.

### Numeric value templates in AE Changes
UESRPG supports limited template interpolation in numeric Active Effect **Value** fields. These templates are used in the **Value** column, not the **Key** column.

Supported template roots:

| Root | Example | Notes |
|---|---|---|
| `actor` | `{{actor.system.characteristics.wp.value}}` | The actor currently being evaluated. |
| `item` | `{{item.system.level}}` | The item parent/source when available to the evaluator. |
| `effect` | `{{effect.flags.uesrpg-3ev4.spellStrengthValue}}` | The Active Effect being evaluated. This is the safest root for spell-created AE metadata. |

Rules for numeric templates:
- The resolved value must be numeric, a numeric string, or a simple numeric expression after interpolation.
- If any template cannot be resolved, the change is ignored for that evaluation pass.
- Unsafe path segments such as `__proto__`, `prototype`, and `constructor` are rejected.
- Simple arithmetic after interpolation is supported, e.g. `{{effect.flags.uesrpg-3ev4.spellStrengthValue}} + 2`.

## Key naming rules you’ll need

### Skill / profession lane key normalization
Anywhere you see **`<skillKey>`** or **`<professionKey>`** below, the system normalizes names as:

- lowercase
- remove spaces
- remove non `[a-z0-9_]`

Examples:
- `"Heavy Armor"` → `heavyarmor`
- `"Destruction Magic"` → `destructionmagic`
- `"Sneak"` → `sneak`

This matters for keys like `system.modifiers.skills.<skillKey>`.

### Hit location names for armor-rating keys
Location-specific armor rating keys use these canonical tokens:

- `Head`
- `Body`
- `RightArm`
- `LeftArm`
- `RightLeg`
- `LeftLeg`

### Creature type conditional suffixes
Most deterministic numeric modifier lanes can be made conditional by adding a final creature type suffix:

- Pattern: `<supportedNumericAEKey>.<creatureType>`
- Example: `system.modifiers.combat.attackTN.undead`
- The suffix matches the **opposing actor** in an interaction, not the actor carrying the effect.
- Existing unsuffixed keys continue to work and stack normally with matching suffixed keys.

NPC sheets store the selected creature type in `system.race`. The visible dropdown uses this canonical Rules Compendium / Inhabitants taxonomy:

| ID | Label | Common aliases and profile terms |
|---|---|---|
| `humanoid` | Humanoid | men, mer, beast-race, playable race names such as Nord, Breton, Argonian, Khajiit |
| `beast` | Beast | bestial, animal, wildlife, Call of Nature profiles such as wolf, bear, giant spider, dreugh, troll, giant |
| `daedra` | Daedra | dremora, atronach, scamp, clannfear, daedroth, xivilai, aureal, mazken, other Summon Daedra profiles |
| `construct` | Construct | flesh atronach, hulking flesh atronach, automaton, dwemer construct |
| `undead` | Undead | unded, undeath, skeletal, skeleton, zombie, ghost, wraith, vampire, lich |
| `spirit` | Spirit | hero of sovngarde, ancestor spirit, shehai |
| `dragon` | Dragon | dov, dovah |
| `shadow` | Shadow | creature of the dark, shadow horror, sliver of umbra'keth |

Blank, `Any Race`, `any`, and similar empty values produce no creature type. Legacy/free-text values are normalized at runtime, so older actors remain backward-safe. Unknown valid slugs are still preserved for runtime matching, but they are not shown as dropdown options.

Actors with existing trait/profile data can also resolve creature types even when the race field is blank. For example, an undead trait still resolves `undead`, a Bestial trait resolves `beast`, and Creature of the Dark resolves `shadow`.

Creature type suffixes are only evaluated when the active workflow has a clear opposing actor, such as attacker/defender, caster/target, or opponent. Passive prepared stats and generic resource/preparation effects do not guess a target. Boolean and string keys, including capability flags and condition flags, do not support creature type suffixes.

---

# Attribute Key Reference

## 1) Test & Skill TN modifiers

These keys affect **Target Number (TN)** computations for most tests.

### Global test lanes

| Key | Type | What it affects |
|---|---:|---|
| `system.modifiers.tests.all` | number | All tests (skills + characteristic tests) |
| `system.modifiers.tests.fear` | number | Fear tests |
| `system.modifiers.tests.social` | number | Social tests |
| `system.modifiers.tests.observe` | number | Observe / perception-style tests |

### Skill lanes

| Key | Type | What it affects |
|---|---:|---|
| `system.modifiers.skills._all` | number | All skill tests |
| `system.modifiers.skills.<skillKey>` | number | One specific skill (by normalized skill name) |
| `system.modifiers.skills.<professionKey>` | number | Skill tests belonging to that profession key (system uses a profession key lane if present) |

**Special skill lanes (used by automation):**

| Key | Type | What it affects |
|---|---:|---|
| `system.modifiers.skills.frenziedPenalty` | number | “Frenzied” penalty lane (applied to most non-physical skills) |
| `system.modifiers.skills.physicalExertion` | number | “Physical Exertion” bonus lane (STR/END-based skills only; not Combat Style) |

### Characteristic test lanes (TN modifiers, not stat changes)

These keys apply when a test is based on a characteristic.

| Characteristic | Key |
|---|---|
| Strength | `system.modifiers.characteristics.str` |
| Endurance | `system.modifiers.characteristics.end` |
| Agility | `system.modifiers.characteristics.agi` |
| Intelligence | `system.modifiers.characteristics.int` |
| Willpower | `system.modifiers.characteristics.wp` |
| Perception | `system.modifiers.characteristics.prc` |
| Personality | `system.modifiers.characteristics.prs` |
| Luck | `system.modifiers.characteristics.lck` |

---

## 2) Combat TN modifiers

These keys affect combat TN calculations (unopposed checks and/or opposed workflows).

| Key | Type | What it affects |
|---|---:|---|
| `system.modifiers.combat.attackTN` | number | Attacker-side attack TN (general) |
| `system.modifiers.combat.defenseTN.total` | number | Defender-side defense TN (general) |
| `system.modifiers.combat.defenseTN.evade` | number | Evade TN |
| `system.modifiers.combat.defenseTN.block` | number | Block TN |
| `system.modifiers.combat.defenseTN.parry` | number | Parry TN |
| `system.modifiers.combat.defenseTN.counter` | number | Counter TN |
| `system.modifiers.combat.opposed.attackTN` | number | **Opposed-only** attack TN lane (used by “Advantage” effects like Press Advantage / Overextend) |

Creature type examples:
- `system.modifiers.combat.attackTN.undead` → attack TN bonus against undead defenders.
- `system.modifiers.combat.defenseTN.evade.daedra` → Evade TN bonus against daedra attackers.
- `system.modifiers.combat.attackTN.beast` → attack TN bonus against Beast / Bestial defenders.

---

## 3) Magic casting TN modifiers

Casting TN lanes:

| Key | Type | What it affects |
|---|---:|---|
| `system.modifiers.magic.castingTN._all` | number | All casting TNs |
| `system.modifiers.magic.castingTN.alteration` | number | Alteration casting TN |
| `system.modifiers.magic.castingTN.conjuration` | number | Conjuration casting TN |
| `system.modifiers.magic.castingTN.destruction` | number | Destruction casting TN |
| `system.modifiers.magic.castingTN.illusion` | number | Illusion casting TN |
| `system.modifiers.magic.castingTN.mysticism` | number | Mysticism casting TN |
| `system.modifiers.magic.castingTN.necromancy` | number | Necromancy casting TN |
| `system.modifiers.magic.castingTN.restoration` | number | Restoration casting TN |

> The system also treats each school as a “skill lane” (`system.modifiers.skills.<school>`) in some contexts.

Creature type examples:
- `system.modifiers.magic.castingTN.necromancy.undead` → Necromancy casting TN bonus when the current target is undead.
- `system.modifiers.magic.castingTN._all.daedra` → any-school casting TN bonus when the current target is daedra.
- `system.modifiers.magic.castingTN.mysticism.spirit` → Mysticism casting TN bonus when the current target is a spirit.

---

## 4) Magic cost modifiers

Spell cost lanes:

| Key | Type | What it affects |
|---|---:|---|
| `system.modifiers.magic.cost._all` | number | All spell costs |
| `system.modifiers.magic.cost.<schoolKey>` | number | Spell cost for that school (normalized school name) |
| `flags.uesrpg-3ev4.magic.stuntedMagicka` | boolean | Stunted Magicka ( do not restore MP) |

Examples of `<schoolKey>`: `destruction`, `restoration`, etc.

Creature type examples:
- `system.modifiers.magic.cost.restoration.undead` → restoration spell cost modifier when the current target is undead.
- Multi-target workflows only apply target-specific suffixes when the system has a single unambiguous target context.

 Spell defense modifiers

| Key | Type | What it affects |
|---|---:|---|
| `system.modifiers.magic.spellReflect` | number | Spell Reflect chance/bonus (system-specific) |
| `system.modifiers.magic.spellAbsorption` | number | Spell Absorption chance/bonus (system-specific) |

Creature type examples:
- `system.modifiers.magic.spellReflect.undead` → reflect bonus against undead casters.
- `system.modifiers.magic.spellAbsorption.daedra` → absorption bonus against daedra casters.

## 5) Spell-created Active Effect value templates
Spell-created Active Effects receive spell/cast metadata under `effect.flags.uesrpg-3ev4`. These paths are intended for scalable spell automation where the same embedded AE should change value depending on the spell's resolved cast context.

Use these paths in numeric **Value** fields:

| Template | Use |
|---|---|
| `{{effect.flags.uesrpg-3ev4.spellStrengthValue}}` | Resolved numeric Spell Strength for this cast. Prefer this for scalable spell effects. If the spell has no explicit Spell Strength formula, the cast context resolves the fallback from the caster's Willpower Bonus. |
| `{{effect.flags.uesrpg-3ev4.spellLevel}}` | Static/base spell item level. Use this only when the AE should remain tied to the spell item's base level. |
| `{{effect.flags.uesrpg-3ev4.baseLevel}}` | Base level recorded in the cast context. Usually the same practical value as `spellLevel`, but stored as cast metadata. |
| `{{effect.flags.uesrpg-3ev4.castLevel}}` | Actual selected cast/scaling level. Falls back to base level when the spell was not upcast/scaled. |
| `{{effect.flags.uesrpg-3ev4.actualCost}}` | Resolved spell cost for this cast. |
| `{{effect.flags.uesrpg-3ev4.costPaid}}` | Cost paid/stored for upkeep or origin tracking. |
| `{{effect.flags.uesrpg-3ev4.upkeepCost}}` | Upkeep cost stored on target spell effects/tracker effects. |
| `{{effect.flags.uesrpg-3ev4.durationSeconds}}` | Canonical duration in seconds, when applicable. |
| `{{effect.flags.uesrpg-3ev4.durationRounds}}` | Canonical duration in rounds, when applicable. |
| `{{effect.flags.uesrpg-3ev4.durationStartTime}}` | World-time anchor for duration tracking, when applicable. |
| `{{effect.flags.uesrpg-3ev4.durationStartRound}}` | Combat-round anchor for duration tracking, when applicable. |
| `{{effect.flags.uesrpg-3ev4.durationStartTurn}}` | Combat-turn anchor for duration tracking, when applicable. |


For upcast/scaled spell effects, prefer:

```js
{{effect.flags.uesrpg-3ev4.spellStrengthValue}}
```

instead of:

```js
{{effect.flags.uesrpg-3ev4.spellLevel}}
```

because `spellStrengthValue` reflects the resolved cast profile, while `spellLevel` is the static/base spell item level.

Example numeric Value fields:

```js
{{effect.flags.uesrpg-3ev4.spellStrengthValue}}
{{effect.flags.uesrpg-3ev4.spellStrengthValue}} + 2
{{effect.flags.uesrpg-3ev4.castLevel}} * 2
-{{effect.flags.uesrpg-3ev4.spellStrengthValue}}
```
---

## 6) Stealth modifiers

| Key | Type | What it affects |
|---|---:|---|
| `system.modifiers.stealth.visual` | number | Visual stealth checks/logic |
| `system.modifiers.stealth.auditory` | number | Auditory stealth checks/logic |

---

## 7) Damage & penetration modifiers

### Flat / untyped numeric lanes

| Key | Type | What it affects |
|---|---:|---|
| `system.modifiers.combat.damage.dealt` | number or typed | Bonus to damage dealt (see typed syntax below) |
| `system.modifiers.combat.damage.taken` | number | Modifier to damage taken |
| `system.modifiers.combat.penetration` | number | Armor penetration bonus |
| `system.modifiers.combat.mitigation.flat` | number | Flat reduction applied during mitigation |

### Typed bonus damage syntax (supported on `damage.dealt`)
You can add typed bonus damage using:

- `"<number>[<type>]"`, e.g. `2[fire]`, `-1[shock]`

`<type>` is a damage type key used by the damage resolver (examples: `physical`, `fire`, `frost`, `shock`, `poison`, `disease`, `magic`, `silver`, `sunlight`).

Creature type examples:
- `system.modifiers.combat.damage.dealt.undead = 2[fire]` → adds a separate +2 fire component against undead defenders.
- `system.modifiers.combat.penetration.construct = 2` → +2 penetration against construct defenders.
- `system.modifiers.combat.mitigation.flat.undead = 2` → +2 flat mitigation against undead attackers.
- `system.modifiers.combat.damage.taken.daedra = -1` → reduce incoming damage from daedra attackers by 1.
- `system.modifiers.combat.damage.dealt.dragon = 2[shock]` → adds a separate +2 shock component against dragon defenders.
- `system.modifiers.combat.damage.dealt.shadow = 1[sunlight]` → adds a separate +1 sunlight component against shadow defenders.

---

## 8) Armor Rating (AR) modifiers

| Key | Type | What it affects |
|---|---:|---|
| `system.modifiers.combat.armorRating` | number | Global AR bonus (applies broadly) |
| `system.modifiers.combat.armorRating.<location>` | number | Location AR bonus (Head/Body/RightArm/LeftArm/RightLeg/LeftLeg) |

Example location key:
- `system.modifiers.combat.armorRating.RightArm` → +AR to Right Arm only.

Creature type examples:
- `system.modifiers.combat.armorRating.undead` → global AR modifier against undead attackers.
- `system.modifiers.combat.armorRating.RightArm.undead` → Right Arm AR modifier against undead attackers.

---

## 9) Resistances

There are **three families** used by current code. Prefer the **modifiers** lanes unless you are intentionally setting a base value.

### A) Base resistance values
These are “base” stats used by damage reduction.

| Key | Type | What it affects |
|---|---:|---|
| `system.resistance.fireR` | number | Fire resistance |
| `system.resistance.frostR` | number | Frost resistance |
| `system.resistance.shockR` | number | Shock resistance |
| `system.resistance.poisonR` | number | Poison resistance |
| `system.resistance.diseaseR` | number | Disease resistance |
| `system.resistance.magicR` | number | Magic resistance |
| `system.resistance.silverR` | number | Silver resistance |
| `system.resistance.sunlightR` | number | Sunlight resistance |
| `system.resistance.physicalR` | number | Physical resistance |
| `system.resistance.natToughness` | number | Natural Toughness (used as flat DR component) |

### B) Resistance modifier lanes (recommended)
These are additive/override lanes read during resistance resolution.

| Key | Type | What it affects |
|---|---:|---|
| `system.modifiers.resistance.fireR` | number | Fire resistance modifier |
| `system.modifiers.resistance.frostR` | number | Frost resistance modifier |
| `system.modifiers.resistance.shockR` | number | Shock resistance modifier |
| `system.modifiers.resistance.poisonR` | number | Poison resistance modifier |
| `system.modifiers.resistance.diseaseR` | number | Disease resistance modifier |
| `system.modifiers.resistance.magicR` | number | Magic resistance modifier |
| `system.modifiers.resistance.silverR` | number | Silver resistance modifier |
| `system.modifiers.resistance.sunlightR` | number | Sunlight resistance modifier |
| `system.modifiers.resistance.physicalR` | number | Physical resistance modifier |
| `system.modifiers.resistance.natToughness` | number | Natural Toughness modifier |

Creature type examples:
- `system.resistance.magicR.undead = 2` → +2 magic resistance against undead attackers.
- `system.modifiers.resistance.magicR.undead = 2` → +2 magic resistance modifier against undead attackers.
- `system.modifiers.resistance.fireR.daedra = 1` → +1 fire resistance against daedra attackers.

### C) Legacy / compatibility lanes
These exist to support older data paths.

| Key | Type | Notes |
|---|---:|---|
| `system.resistances.poison` | number | Legacy poison lane read by damage reduction |
| `system.resistances.disease` | number | Legacy disease lane read by damage reduction |
| `system.resistances.magic` | number | Legacy magic lane read by damage reduction |
| `system.traits.resistance.fire` | number | Legacy trait lane (fire) used in resistance aggregation |
| `system.traits.resistance.frost` | number | Legacy trait lane (frost) used in resistance aggregation |
| `system.traits.resistance.shock` | number | Legacy trait lane (shock) used in resistance aggregation |
| `system.traits.resistance.poison` | number | Legacy trait lane (poison) used in resistance aggregation |
| `system.traits.resistance.disease` | number | Legacy trait lane (disease) used in resistance aggregation |
| `system.traits.resistance.physical` | number | Legacy trait lane (physical) used by damage reduction |

---

## 10) Resources (HP / Magicka / Stamina / Luck)

Resource modifiers are read with a common pattern:

- `system.modifiers.<resource>.base`
- `system.modifiers.<resource>.bonus`
- `system.modifiers.<resource>.max`
- `system.modifiers.<resource>.value`

Resources currently using this pipeline:
- `hp`
- `magicka`
- `stamina`
- `luck_points`

Example keys:
- `system.modifiers.magicka.max`
- `system.modifiers.stamina.value`

### Action Points (AP)
AP uses explicit lanes:

| Key | Type | What it affects |
|---|---:|---|
| `system.modifiers.action_points.max` | number | AP maximum |
| `system.modifiers.action_points.value` | number | AP current value (clamped to max) |

### Lucky / Unlucky active slot counts
These do **not** change the stored lucky/unlucky numbers; they only change how many slots are “active” for crit matching.

| Key | Type | What it affects |
|---|---:|---|
| `system.modifiers.lucky_numbers.max` | number | Active lucky slots (alias: `.value`) |
| `system.modifiers.lucky_numbers.value` | number | Alias of `.max` |
| `system.modifiers.unlucky_numbers.max` | number | Active unlucky slots (alias: `.value`) |
| `system.modifiers.unlucky_numbers.value` | number | Alias of `.max` |

---

## 11) Initiative & Speed

### Initiative Rating (IR)

| Key | Type | What it affects |
|---|---:|---|
| `system.modifiers.initiative.base` | number | IR base |
| `system.modifiers.initiative.bonus` | number | IR bonus |
| `system.modifiers.initiative.value` | number | IR total |
| `system.modifiers.initiative.flat` | number | Flat IR add-on |
| `system.modifiers.initiative.mult.agi` | number | Multiplier for AGI contribution |
| `system.modifiers.initiative.mult.int` | number | Multiplier for INT contribution |
| `system.modifiers.initiative.mult.prc` | number | Multiplier for PRC contribution |

### Speed

| Key | Type | What it affects |
|---|---:|---|
| `system.modifiers.speed.value` | number | Ground speed |
| `system.modifiers.speed.swimSpeed` | number | Swim speed |
| `system.modifiers.speed.flySpeed` | number | Fly speed |

---

## 12) Carry & Encumbrance

### Carry capacity

| Key | Type | What it affects |
|---|---:|---|
| `system.modifiers.carry.base` | number | Carry base |
| `system.modifiers.carry.bonus` | number | Carry bonus |
| `system.modifiers.carry.override` | number | Carry override (use OVERRIDE) |

### Encumbrance penalties

| Key | Type | What it affects |
|---|---:|---|
| `system.modifiers.encumbrance.testPenalty` | number | Penalty to tests from encumbrance |
| `system.modifiers.encumbrance.speedPenalty` | number | Speed penalty from encumbrance |
| `system.modifiers.encumbrance.staminaPenalty` | number | Stamina penalty from encumbrance |
| `system.modifiers.encumbrance.penalty` | number | **Legacy alias** (treated like a test penalty) |

---

## 13) Fatigue / Exhaustion

| Key | Type | What it affects |
|---|---:|---|
| `system.modifiers.fatigue.bonus` | number | Fatigue bonus lane |
| `system.modifiers.fatigue.penalty` | number | Fatigue penalty lane |
| `system.modifiers.exhaustion.bonus` | number | Alias of fatigue bonus |
| `system.modifiers.exhaustion.penalty` | number | Alias of fatigue penalty |

---

## 14) Wound threshold & wound immunity

| Key | Type | What it affects |
|---|---:|---|
| `system.wound_threshold.bonus` | number | Wound threshold bonus |
| `system.wound_threshold.value` | number | Wound threshold total |
| `system.traits.immunity.passiveWounds` | boolean | Ignore passive wound penalties |

---

## 15) Movement traits

| Key | Type | What it affects |
|---|---:|---|
| `system.traits.movement.waterBreathing` | boolean | Can breathe underwater |
| `system.traits.movement.waterWalking` | boolean | Can walk on water |
| `system.modifiers.movement.fallDamage` | number | Fall damage modifier |

---

## 16) Condition immunities (boolean)

Use: `system.traits.immunity.<conditionKey>`

Common condition keys used by the condition engine include (non-exhaustive, but these are the ones wired to immunities in the current codebase):

- `bleeding`
- `burning`
- `charmed`
- `deafened`
- `feared`
- `frenzied`
- `frozen`
- `grappled`
- `hidden`
- `horrified`
- `incapacitated`
- `intoxicated`
- `invisible`
- `paralyzed`
- `petrified`
- `poisoned`
- `prone`
- `silenced`
- `stunned`
- `unconscious`
- `panicked` / `panic` (legacy naming appears in some trait logic)

> If you’re authoring new content, prefer the exact condition keys used by the system’s condition engine.

---

## 17) Condition state flags (boolean)

These are boolean “state” flags some rules check directly.

| Key | Type | What it affects |
|---|---:|---|
| `system.traits.condition.silenced` | boolean | Silenced state |
| `system.traits.condition.invisible` | boolean | Invisible state |
| `system.traits.condition.blinded` | boolean | Blinded state |
| `system.traits.condition.paralyzed` | boolean | Paralyzed state |
| `system.traits.condition.frenzied` | boolean | Frenzied state |
| `system.traits.condition.calmed` | boolean | Calmed state |
| `system.traits.condition.panicked` | boolean | Panicked state |
| `system.traits.condition.horrified` | boolean | Horrified state |

---

## 18) Degree modifiers

Degree modifier lanes adjust DoS/DoF after the base roll result is known. They are deterministic numeric lanes and can use creature type suffixes when the roll context has an opposing actor.

Common key families:
- `system.modifiers.degrees.success.<scope>`
- `system.modifiers.degrees.minimumSuccess.<scope>`
- `system.modifiers.degrees.failure.<scope>`

Useful scopes include broad lanes such as `_all`, `combat`, and `magic`, plus more specific lanes used by roll workflows such as `combat.attack`, `combat.defense`, and school/skill scopes where available.

Creature type examples:
- `system.modifiers.degrees.success.combat.attack.undead = 1` → +1 DoS on successful combat attacks against undead defenders.
- `system.modifiers.degrees.success.magic.necromancy.undead = 1` → +1 DoS on successful necromancy rolls against undead targets.
- `system.modifiers.degrees.failure.combat.defense.daedra = -1` → adjust DoF for combat defenses against daedra attackers.

---

# Practical Examples (copy/paste ready)

## Example A — “Press Advantage” (like the built-in combat option)
Applies a +10 (or +20) bonus to the attacker’s **next melee** attack TN against a specific opponent.

Change:
- Key: `system.modifiers.combat.opposed.attackTN`
- Mode: **ADD**
- Value: `10`
- Priority: `20`

Advanced (context gating):
- Put this in the effect’s flags:
  - `flags.uesrpg.conditions.opponentUuid = <target actor uuid>`
  - `flags.uesrpg.conditions.attackMode = "melee"`

## Example B — “Resist Fire +2”
Change:
- Key: `system.modifiers.resistance.fireR`
- Mode: **ADD**
- Value: `2`
- Priority: `20`

## Example C — “Cheaper Conjuration spells (−1 cost)”
Change:
- Key: `system.modifiers.magic.cost.conjuration`
- Mode: **ADD**
- Value: `-1`
- Priority: `20`

## Example D — “Bonus damage: +2 Fire”
Change:
- Key: `system.modifiers.combat.damage.dealt`
- Mode: **ADD**
- Value: `2[fire]`
- Priority: `20`

## Example E — “Water Breathing”
Change:
- Key: `system.traits.movement.waterBreathing`
- Mode: **OVERRIDE**
- Value: `true`
- Priority: `20`

## Example F — “Smite Undead: +2 Fire Damage”
Adds typed fire damage only when the defender resolves as undead.

Change:
- Key: `system.modifiers.combat.damage.dealt.undead`
- Mode: **ADD**
- Value: `2[fire]`
- Priority: `20`

## Example G — “Ward Against Undead Magic”
Adds magic resistance only when the incoming magic damage comes from an undead attacker.

Change:
- Key: `system.modifiers.resistance.magicR.undead`
- Mode: **ADD**
- Value: `2`
- Priority: `20`

## Example H — “Hunter of Constructs”
Adds penetration only when damaging construct defenders.

Change:
- Key: `system.modifiers.combat.penetration.construct`
- Mode: **ADD**
- Value: `2`
- Priority: `20`

## Example I — “Oakflesh / Shield: AR scales with Spell Strength”
Use this on a spell's embedded Active Effect when the spell should grant a defensive bonus equal to the resolved Spell Strength for that cast.

Change:
- Key: `system.modifiers.combat.armorRating`
- Mode: **ADD**
- Value: `{{effect.flags.uesrpg-3ev4.spellStrengthValue}}`
- Priority: `20`

Optional Body-only variant:
- Key: `system.modifiers.combat.armorRating.Body`
- Mode: **ADD**
- Value: `{{effect.flags.uesrpg-3ev4.spellStrengthValue}}`
- Priority: `20`

Optional stronger version:
- Key: `system.modifiers.combat.armorRating`
- Mode: **ADD**
- Value: `{{effect.flags.uesrpg-3ev4.spellStrengthValue}} + 2`
- Priority: `20`

Use `spellStrengthValue` rather than `spellLevel` here so the same AE scales correctly when the spell is upcast or uses a custom Spell Strength formula.

---

## Notes for maintainers (why some keys look duplicated)
You may see both “new” and “legacy” keys (e.g. `system.resistance.*` and `system.resistances.*`). These exist because the codebase still supports older data shapes; content authors should prefer the **modern modifier lanes** under `system.modifiers.*` unless the feature explicitly calls for editing a base value.

