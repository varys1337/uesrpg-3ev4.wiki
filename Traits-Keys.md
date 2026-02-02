# Trait Keys Reference

This page documents **trait keys**, parameters, and values consumed by the UESRPG automation layer.

Set these on **Trait / Talent / Power** items via:

- `system.traitKey`
- `system.traitParam`
- `system.traitValue`

---


## Data model

### Fields

| Field | Meaning | Typical values |
|---|---|---|
| `system.traitKey` | Trait identifier / namespace | `resistance`, `weakness`, `immunity`, `undead`, `regeneration`, ... |
| `system.traitParam` | Optional sub-key | A damage type like `fire`, or a mode like `bloodless` |
| `system.traitValue` | Numeric value (if applicable) | Integer / percent / threshold |

### Conventions

- For **boolean traits**, `traitValue` is ignored.
- For **typed traits** (resistance/weakness/immunity), the type can be expressed either:
  - as a dotted key: `resistance.fire`, or
  - as `traitKey: resistance` + `traitParam: fire`

---

## Damage type categories

### Resistance

Two equivalent authoring forms:

- `traitKey: resistance.fire` with `traitValue: X`
- `traitKey: resistance` + `traitParam: fire` + `traitValue: X`

Meaning:

- Treat as **Resistance (X)** to that damage type.

### Weakness

Two equivalent authoring forms:

- `traitKey: weakness.fire` with `traitValue: X`
- `traitKey: weakness` + `traitParam: fire` + `traitValue: X`

Meaning:

- Treat as **Weakness (X)** to that damage type.

### Immunity

Two equivalent authoring forms:

- `traitKey: immunity.fire` *(boolean; `traitValue` ignored)*
- `traitKey: immunity` + `traitParam: fire` *(boolean; `traitValue` ignored)*

Meaning:

- Treat as **immune** to that damage type.

### Notes (roll dialogs)

- Resistance values also feed the **Resistance Bonus** checkboxes in roll dialogs (**+10 per X**).

---

## Supported damage types

Use one of the following type keys:

- `fire`
- `frost`
- `shock`
- `poison`
- `magic`
- `silver`
- `sunlight`
- `disease`

---

## Boolean traits

These traits treat `traitValue` as irrelevant.

| `traitKey` | `traitParam` | Effect (summary) |
|---|---|---|
| `incorporeal` | — | Defender: non-magic sources deal **0 damage**; Attacker: physical attacks ignore **non-magic armor** |
| `undead` | — | Applies standard undead immunities |
| `undead` | `bloodless` | Disables bleeding / blood loss |
| `skeletal` | — | Applies undead immunities and a ranged attack penalty |

---

## Numeric traits

These traits consume `traitValue`.

| `traitKey` | `traitValue` meaning | Behavior (summary) |
|---|---|---|
| `diseaseResistance` | Percent | Stacks with `system.resistance.diseaseR` |
| `diseased` | TN modifier | Applied to Endurance TN; triggers after natural weapon damage `> 0` |
| `regeneration` | Heal amount | Heal amount on successful round-start Endurance test |
| `resistNormalWeapons` | Flat reduction | Flat reduction after mitigation vs non-magic sources |
| `silverScarred` | Flat bonus damage | Applied after mitigation if source counts as silver |
| `sunScarred` | Flat bonus damage | Applied after mitigation if source counts as sunlight |
| `spellAbsorption` | d10 threshold | On success: magic typed components are negated and MP restored (up to spell cost) |
| `vicious` | STR bonus override | Overrides STR bonus for Crushing/Splitting/Slashing bonus damage |
| `weakBones` | Wound threshold delta | Reduces wound threshold by X |

---

## Item tokens / qualities used by trait automation

These tokens are read from item **qualities**, **tags**, and **activation traits**.

| Token / tag | Meaning |
|---|---|
| `handToHand` | Marks natural weapons (used by `diseased`) |
| `magic` | Counts as a magic source |
| `silver` / `silvered` | Counts as a magic source; triggers `silverScarred` |
| `sunlight` | Triggers `sunScarred` |

---

## Authoring examples

### Example: Fire Resistance (X = 2)

```json
{
  "system": {
    "traitKey": "resistance",
    "traitParam": "fire",
    "traitValue": 2
  }
}
```

### Example: Poison Immunity (boolean)

```json
{
  "system": {
    "traitKey": "immunity",
    "traitParam": "poison",
    "traitValue": 0
  }
}
```

> `traitValue` is ignored for immunities.

### Example: Regeneration (heal 3)

```json
{
  "system": {
    "traitKey": "regeneration",
    "traitParam": "",
    "traitValue": 3
  }
}
```
