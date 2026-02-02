# UESRPG 3ev4 — Active Effects Guide (Foundry VTT v13.351)

This page documents the **Active Effects (AE)** framework implemented for **UESRPG 3ev4** on **Foundry VTT v13.351**.

Use this as:

- A reference for content creators (items, talents, traits)
- A debugging guide for maintainers
- A roadmap marker distinguishing implemented vs deferred AE lanes

---

## Core semantics

### ADD vs OVERRIDE

For every supported modifier key:

- **ADD** — stack-safe summation
- **OVERRIDE** — deterministic replacement (highest-priority OVERRIDE wins)


### Transfer semantics (locked)

Effects transfer is intentionally constrained:

- **Weapons / Armor:** apply effects **only if** `item.system.equipped === true`
- **Talents / Traits:** always apply
- **Spells:** **WIP** (transfer rules not yet finalized/introduced) - target bound by default.

---

## Supported AE keys by subsystem

### 1) Characteristics

| Lane | Key |
|---|---|
| STR | `system.modifiers.characteristics.str` |
| AGI | `system.modifiers.characteristics.agi` |
| END | `system.modifiers.characteristics.end` |
| PER | `system.modifiers.characteristics.per` |
| WIL | `system.modifiers.characteristics.wil` |
| INT | `system.modifiers.characteristics.int` |
| CHA | `system.modifiers.characteristics.cha` |
| LUC | `system.modifiers.characteristics.luc` |

---

### 2) Combat & Rolls

#### 2.1) Combat Target Numbers (TN)

**Attacker**

- `system.modifiers.combat.attackTN`

**Defender**

- `system.modifiers.combat.defenseTN.total`
- `system.modifiers.combat.defenseTN.evade`
- `system.modifiers.combat.defenseTN.block`
- `system.modifiers.combat.defenseTN.parry`
- `system.modifiers.combat.defenseTN.counter`

Applies to:

- Opposed combat
- Unopposed combat-style rolls (parity guaranteed)
- UI: **full provenance** shown in the TN breakdown (collapsible)

#### 2.2) Skills (roll-time lanes only)

Global lanes (apply to **all** skills, including Magic Skills):

- `system.modifiers.tests.all`
- `system.modifiers.skills._all`

Per-skill lane:

- `system.modifiers.skills.<skillKey>`

> **Important:** These apply **at roll-time only** and **never mutate stored skill values**.

#### 2.3) Spellcasting TN (casting test)

Evaluated inside `computeMagicCastingTN()` and summed into the TN breakdown.

Global lanes (apply to all casting):

- `system.modifiers.tests.all`
- `system.modifiers.skills._all`
- `system.modifiers.magic.castingTN._all` *(virtual lane; supported even if not present in template data)*

School-specific lanes (spell `system.school`):

Supported school keys:
`alteration`, `conjuration`, `destruction`, `illusion`, `mysticism`, `necromancy`, `restoration`

Author either of:

- `system.modifiers.skills.alteration`
- `system.modifiers.skills.conjuration`
- `system.modifiers.skills.destruction`
- `system.modifiers.skills.illusion`
- `system.modifiers.skills.mysticism`
- `system.modifiers.skills.necromancy`
- `system.modifiers.skills.restoration`

And/or the casting-only equivalents:

- `system.modifiers.magic.castingTN.alteration`
- `system.modifiers.magic.castingTN.conjuration`
- `system.modifiers.magic.castingTN.destruction`
- `system.modifiers.magic.castingTN.illusion`
- `system.modifiers.magic.castingTN.mysticism`
- `system.modifiers.magic.castingTN.necromancy`
- `system.modifiers.magic.castingTN.restoration`

---

### 3) Damage system

#### 3.1) Attacker-side modifiers

**Bonus damage**

- `system.modifiers.combat.damage.dealt`

Supports:

- Numeric: `+3`
- Typed: `3[fire]`, `2[frost]`, etc.


**Penetration**

- `system.modifiers.combat.penetration`

> Note: Penetration effectively reduces target armor by increasing penetration. (even if not strictly RAW in all interpretations.)

#### 3.2) Defender-side modifiers

- Damage taken: `system.modifiers.combat.damage.taken`
- Flat mitigation: `system.modifiers.combat.mitigation.flat`

#### 3.3) Armor rating & resistances

**Armor Rating**

- `system.modifiers.combat.armorRating`
- `system.modifiers.combat.armorRating.<LocationKey>`
  - `system.modifiers.combat.armorRating.Head`
  - `system.modifiers.combat.armorRating.Body`
  - `system.modifiers.combat.armorRating.RightArm`
  - `system.modifiers.combat.armorRating.LeftArm`
  - `system.modifiers.combat.armorRating.RightLeg`
  - `system.modifiers.combat.armorRating.LeftLeg`

**Resistances**

- Fire: `system.resistance.fireR` / `system.modifiers.resistance.fireR` / `system.traits.resistance.fire`
- Frost: `system.resistance.frostR` / `system.modifiers.resistance.frostR` / `system.traits.resistance.frost`
- Shock: `system.resistance.shockR` / `system.modifiers.resistance.shockR` / `system.traits.resistance.shock`
- Poison: `system.resistance.poisonR` / `system.modifiers.resistance.poisonR` / `system.traits.resistance.poison`
- Disease: `system.resistance.diseaseR` / `system.modifiers.resistance.diseaseR` / `system.traits.resistance.disease`

- Magic: `system.resistance.magicR` / `system.modifiers.resistance.magicR`
- Silver: `system.resistance.silverR` / `system.modifiers.resistance.silverR`
- Sunlight: `system.resistance.sunlightR` / `system.modifiers.resistance.sunlightR`
- Physical: `system.resistance.physicalR` / `system.modifiers.resistance.physicalR`

**Natural Toughness (RAW-aligned)**

- `system.modifiers.resistance.natToughness`

> Natural Toughness reduces all damage types. It functions like AR but does **not** count as armor.

---

### 4) Derived stats

#### 4.1) Initiative

- `system.modifiers.initiative.base`
- `system.modifiers.initiative.bonus`

Not supported (by design):

- `initiative.value` *(initiative is derived)*

#### 4.2) Speed

- `system.modifiers.speed.base`
- `system.modifiers.speed.bonus`
- `system.modifiers.speed.value`

---

### 5) Resources (Max values only)

Supported:

- `system.modifiers.hp.max`
- `system.modifiers.stamina.max`
- `system.modifiers.luck_points.max`

#### Magicka (derived max/value adjustments)

- `system.modifiers.magicka.base`
- `system.modifiers.magicka.bonus`
- `system.modifiers.magicka.max`
- `system.modifiers.magicka.value`

**Guidance:** Prefer these `system.modifiers.magicka.*` lanes over directly changing `system.magicka.max/value`, because Magicka max/value are derived and clamped during actor preparation.

**Behavior:** Max values are derived. Current values are clamped only if exceeding max. No direct mutation of current values via AE unless a supported `.value` lane exists (see [.value semantics](#value-semantics-current-values)).

---

### 6) Wound threshold & wound immunities

- `system.modifiers.wound_threshold.bonus`
- `system.modifiers.wound_threshold.value`

Passive wound penalty suppression:

- `system.traits.immunity.passiveWounds` *(boolean)*

> Applies after form/trait adjustments.

---

### 7) Carry & encumbrance

#### 7.1) Carry capacity

- `system.modifiers.carry.base`
- `system.modifiers.carry.bonus`
- `system.modifiers.carry.override`

#### 7.2) Encumbrance penalty lanes (RAW-aligned)

Test penalty:

- `system.modifiers.encumbrance.testPenalty`

Legacy alias (still supported):

- `system.modifiers.encumbrance.penalty`

Speed penalty:

- `system.modifiers.encumbrance.speedPenalty`

Stamina penalty:

- `system.modifiers.encumbrance.staminaPenalty`


**Encumbrance → Fatigue conversion (RAW)**

If encumbrance penalties would reduce Stamina max below 0:

- Stamina max is clamped to 0
- Excess converts into fatigue bonus
- Conversion is derived-only and reversible

---

### 8) Fatigue / Exhaustion

Bonus lane:

- `system.modifiers.fatigue.bonus`
- Alias: `system.modifiers.exhaustion.bonus`

Penalty lane:

- `system.modifiers.fatigue.penalty`
- Alias: `system.modifiers.exhaustion.penalty`

Application order:

1. Encumbrance overflow (derived)
2. Fatigue bonus AE
3. Fatigue level calculation
4. Base fatigue penalty
5. Fatigue penalty AE

---

### 9) Condition immunities ( Use `1` for values to activate)

| Condition (UI / rules text) | AE Key |
|---|---|
| Paralysis | `system.traits.immunity.paralysis` |
| Stunned | `system.traits.immunity.stunned` |
| Unconscious | `system.traits.immunity.unconscious` |
| Prone | `system.traits.immunity.prone` |
| Fear / Panic | `system.traits.immunity.fear` |
| Horror | `system.traits.immunity.horror` |
| Charm / Mind Control | `system.traits.immunity.charm` |
| Bleeding | `system.traits.immunity.bleeding` |
| Burning | `system.traits.immunity.burning` |
| Poisoned | `system.traits.immunity.poisoned` |
| Disease | `system.traits.immunity.disease` |
| Fatigue | `system.traits.immunity.fatigue` |
| Exhaustion | `system.traits.immunity.exhaustion` |

---

### 10) Initiative Rating (IR)

Current / override + special formula replacement lanes:

- `system.modifiers.initiative.bonus` *(ADD / OVERRIDE)*
- `system.modifiers.initiative.base` *(ADD / OVERRIDE)*
- `system.modifiers.initiative.value` *(ADD / OVERRIDE)*

Special-formula (deterministic) support:

- `system.modifiers.initiative.mult.agi` *(ADD / OVERRIDE; default 1; ADD treated as delta on top of 1)*
- `system.modifiers.initiative.mult.int` *(ADD / OVERRIDE; default 1; ADD treated as delta on top of 1)*
- `system.modifiers.initiative.mult.prc` *(ADD / OVERRIDE; default 1; ADD treated as delta on top of 1)*
- `system.modifiers.initiative.flat` *(ADD / OVERRIDE; default 0)*

Computed as:

```
IR = AB*mAgi + IB*mInt + PcB*mPrc + flat + bonus
```

Then:

1. Legacy item-based replacement (`replace.ini`) still runs
2. `system.modifiers.initiative.value` applies last (ADD/OVERRIDE)

---

### 11) Action Points

- `system.modifiers.action_points.max` *(ADD / OVERRIDE)*
- `system.modifiers.action_points.value` *(ADD / OVERRIDE)*

---

### 12) Lucky / Unlucky Numbers (crit matching only)

- `system.modifiers.lucky_numbers.max` *(ADD / OVERRIDE)*
  - Alias: `system.modifiers.lucky_numbers.value`
- `system.modifiers.unlucky_numbers.max` *(ADD / OVERRIDE)*
  - Alias: `system.modifiers.unlucky_numbers.value`

---

## Deferred / Not implemented (by design)

These are explicitly not implemented yet and safe to ignore until future updates:

- Spell targeting & spell AE transfer logic
- Economy modifiers
- Armor mobility penalties as explicit AE lanes (currently handled internally, not AE-exposed)
- Initiative “current value” overrides
- Any AE mutating stored document data

---


