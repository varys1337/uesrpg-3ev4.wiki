# Rule Elements (Automation) — User Guide (UESRPG 3ev4)

> **Applies to:** UESRPG 3ev4 on Foundry VTT v13  
> **Audience:** GMs & players who want to configure Traits / Talents / Powers without writing code  
> **Where it lives in the UI:** **Trait / Talent / Power** item sheet → **Automation** tab → **Rule Elements**

---

## Table of contents

- [What Rule Elements are](#what-rule-elements-are)
- [Enable the Rule Elements runtime (GM)](#enable-the-rule-elements-runtime-gm)
- [Where Rule Elements work](#where-rule-elements-work)
- [Automation tab overview](#automation-tab-overview)
- [Create your first Rule Element](#create-your-first-rule-element)
- [Workflows and phases](#workflows-and-phases)
- [Conditions vs. Predicate](#conditions-vs-predicate)
- [Roll options reference](#roll-options-reference)
- [Rule Element types reference](#rule-element-types-reference)
- [Examples: “Rule Element versions” of automated talents](#examples-rule-element-versions-of-automated-talents)
- [Troubleshooting & debugging](#troubleshooting--debugging)

---

## What Rule Elements are

**Rule Elements** are small, configurable “automation blocks” that live on **Traits / Talents / Powers**.  
They can:

- modify **Target Numbers (TN)** for tests
- grant **Degrees of Success (DoS)** bonuses or replacements
- add **damage bonuses**
- change **wound threshold (WT)** values
- grant **reroll eligibility**
- add **passive modifiers** (flat bonuses, flags, overrides)
- attach **notes** to the roll output / UI

Rule Elements are designed to be:

- **safe** (schema-checked before they run)
- **gated** (workflow + phase + predicate/conditions)
- **deduplicated** (built-in talent automation can “yield” to a rule element if you choose to override it)

---

## Enable the Rule Elements runtime (GM)

Rule Elements exist on items even if runtime is disabled — but they **won’t do anything** unless enabled.

1. Open **Game Settings → Configure Settings**
2. Open the **UESRPG: Debugging** menu
3. In **Rule Elements**:
   - ✅ **Enable Rule Elements Runtime**
   - (optional) ✅ **Rule Element Debug Logging** (for troubleshooting)

> **Tip:** If you want players to use the automation, enable the runtime as GM first.

---

## Where Rule Elements work

Rule Elements are available and evaluated only for these item types:

- **Trait**
- **Talent**
- **Power**

If you don’t see the **Automation** tab, you’re likely editing an item type that doesn’t support it.

---

## Automation tab overview

The Automation tab has two main parts:

### 1) Global automation settings (per item)

These options control how the system treats *this* feature item (trait/talent/power):

- **Apply Mode**
  - **Auto**: applies automatically when eligible
  - **Prompt**: asks before applying
  - **Off**: never applies

- **Prompt Mode**
  - **GM Only**: only GM sees prompts
  - **Everyone**: players can confirm prompts too

- **Target Policy**
  - **Attacker Only** / **Defender Only** / **Both**: controls who this item can affect in opposed workflows

- **Visibility**
  - **Public** / **Owner Only** / **GM Only**: controls who can see “what was applied” in chat/diagnostics

- **Stacking Override**
  - **Default (Per-Rule)**: each rule element’s own stacking policy applies
  - **Highest Only**: only the single strongest modifier applies across elements of this item

### 2) Rule Elements list

Each rule element has:

- **Type + label**
- an **Enabled** toggle
- **Workflow checkboxes**: Skill / Characteristic / Combat / Magic  
  - If none are checked, the element is treated as **All workflows** (the UI shows an **All** tag).
- **Type-specific fields** (expanded section)
- **Predicate** (roll-option or JSON predicate)
- **Conditions** (click **Add Condition** to add one or more)
- a **validation block** (shows errors/warnings if something can’t run)

> You can **drag-and-drop** rule elements to reorder them. Order matters when stacking/overrides are involved.

---


## Workflows and phases

### Workflows (what kind of roll this is)

Rule Elements can run in different subsystems:

- **Skill** (skill opposed workflow)
- **Characteristic** (characteristic opposed workflow)
- **Combat** (combat opposed workflow)
- **Magic** (magic opposed workflow)

If an element is scoped to Combat only, it won’t affect Magic, Skill, etc.

### Phases (when the rule runs)

Internally, rules execute in phases:

- **actorPrep** — passive prep/derived data (flat bonuses, flags, overrides)
- **preRoll** — before the d100 is rolled (TN changes, eligibility checks)
- **postRoll** — after the roll is known (DoS adjustments, replacements)
- **preDamage** — before damage is applied (damage bonus collection)
- **postDamage** — after damage resolution (notes / informational effects)

You don’t choose phases in the UI: **each rule element type runs in specific phases**.

---

## Conditions vs. Predicate

Rule Elements have **two** ways to gate themselves:

### Conditions (UI-driven)

Conditions are added via **Add Condition** and are generally easier.

- All conditions must pass (logical **AND**).
- Some conditions are evaluated purely from roll options.
- Some conditions need “real context” (like token proximity).

### Predicate (text-driven)

The **Predicate** box accepts:

- a single roll-option string (example: `state:hidden`)
- JSON predicate (example below)

Predicate is powerful when you want OR/NOT logic.

#### Predicate JSON examples

**OR** (“hidden OR in combat”):
```json
{ "or": ["state:hidden", "state:incombat"] }
```

**AND** (“combat + melee + defensive variant”):
```json
{ "and": ["workflow:combat", "attack:mode:melee", "attack:variant:defensive"] }
```

**NOT** (“any combat attack except ranged”):
```json
{ "and": ["workflow:combat", { "not": "attack:mode:ranged" }] }
```

Supported keys: `and`, `or`, `not`, `nor`, `nand`.

> If you paste invalid JSON, the system stores it as a plain string and will usually show a validation warning.

---

## Roll options reference

Rule Elements are primarily gated by a **Set of roll-option strings** built at roll time.

### Always available roll options

| Category | Example | Meaning |
|---|---|---|
| Test type | `test:type:attack` | Attack roll |
| Test type | `test:type:skill` | Skill opposed test |
| Test type | `test:type:characteristic` | Characteristic opposed test |
| Test type | `test:type:spell` | Spell casting test |
| Attack mode | `attack:mode:melee` / `attack:mode:ranged` / `attack:mode:magic` | What kind of attack |
| Attack variant | `attack:variant:precision` | Variant used |
| Defense type | `defense:type:parry` / `defense:type:evade` / `defense:type:block` | Defense mode |
| State | `state:incombat` | Actor currently in an active combat |
| State | `state:hidden` | Actor currently has the Hidden status |
| Target tag | `target:type:undead` | Target classification (when available) |

### Runtime-added roll options

During rule element evaluation, these are added:

| Category | Example | Meaning |
|---|---|---|
| Side | `side:attacker` / `side:defender` | Which side is being evaluated |
| Workflow | `workflow:combat` | Which workflow is active |
| Phase | `phase:preroll` | Which phase is executing |

> Tip: use `workflow:*` and `phase:*` when you want advanced gating.

---

## Rule Element types reference

Below is the full list of Rule Element types available in the current system build.

### Passive (actorPrep)

#### Flat Modifier
Adds a numeric bonus/penalty to a supported target (HP bonus, resistances, skill modifiers, etc.).

- **Target:** pick from the dropdown
- **Value:** number (positive/negative)
- **Stacking:** Add / Highest / None / Any

#### Boolean Flag
Sets a supported on/off flag on the actor (e.g., fatigue suppression flags).

- **Flag:** pick from dropdown
- **Active:** checkbox

#### Override Value
Overrides a derived value.

- **Target:** override target dropdown (e.g., “Magic Defense uses …”)
- **Characteristic:** which characteristic becomes the basis

---

### Test / Combat modifiers (preRoll / postRoll)

#### TN Modifier
Adds a TN bonus/penalty to the attacker/defender (or to a specific skill test).

- **TN Modifier Value**
- **Applies To**
  - Attacker (Self)
  - Defender (Target)
  - Skill Test (requires Skill Name)
- **Skill Name** (only if Applies To = Skill Test)

#### DoS Bonus
Adds DoS **after a successful roll**.

- **Bonus** (number)
- **Scope**
  - Any roll
  - Combat Style roll
  - Specific Skill roll (+ skill name)

#### DoS Replacement
Replaces rolled DoS with a **rank** from another source.

- **Use Rank Of**
  - Combat Style Rank
  - Skill Rank
- **Skill Name** (only when rank source is Skill)

> Use this for “Champion / Duelist / Wrestler”-style effects that replace DoS with a rank.

---

### Damage / Wounds (preDamage)

#### Damage Bonus
Adds bonus damage (flat or formula), optionally ignoring AR.

- **Formula**: a roll formula evaluated against `actor.getRollData()` / `actor.system` (missing values become 0)
- **Flat Value**: used if formula evaluates to 0
- **Damage Type**: physical / fire / frost / shock / poison / magic / silver / sunlight
- **Ignore AR**: checkbox

> If you need “scaling with a skill rank”, you may need to inspect `actor.getRollData()` to find a usable path (see troubleshooting).

#### WT Delta
Adds/subtracts wound thresholds.

- **Delta** (number; negative reduces WT)

---

### Rerolls / Defense (preRoll)

#### Reroll Eligibility
Grants reroll use limits for specific scopes.

- **Scope**
  - Any
  - Specific Skill (with Skill Name)
  - Endurance
  - Willpower
- **Max Uses** (minimum 1)

#### Defense Override
Allows a defense mode against a certain attack type, with a TN modifier.

- **Allow**: parry / evade / block
- **Against**: any / melee / ranged / magic
- **TN Modifier** (number)

---

### Magic modifiers (preRoll / preDamage)

#### Spell Modifier
Adjusts spell casting parameters.

- **Restraint WB Delta**
- **Effect Delta**
- **Cost Delta**
- **Spell School** (optional)
- **Spell Category** (optional)

---

### Informational

#### Sense Loss Reduction
Reduces sense penalties (used by senses-related talents).

- **Mode**: blind / deaf / etc. (from dropdown)

#### Note
Adds an informational note.

- **Text**: displayed in the output (visibility depends on the item’s Visibility setting)

---

## Create your first Rule Element

Example goal: “This talent gives **+10 TN** to the attacker in combat.”

1. Open the **Talent** item
2. Go to **Automation → Rule Elements**
3. In **Add Rule Element**, pick **TN Modifier**, then click **Add**
4. Expand the rule element (caret)
5. Configure:
   - **Workflows:** ✅ Combat
   - **TN Modifier Value:** `10`
   - **Applies To:** `Attacker (Self)`
6. (Optional) Add gating:
   - **Predicate:** `attack:mode:melee` (only for melee attacks)
   - or **Add Condition → Attack Mode = Melee**

Save — the item now contributes a TN change in the relevant rolls.

---

## Examples: “Rule Element versions” of automated talents

These examples show how to build **equivalent behavior** using Rule Elements.
They’re useful when you want to:
- create a homebrew talent that behaves like an existing one
- override or tweak a built-in automated talent (rule elements can be authoritative)

> **Important:** Some built-in talent logic is more specific than current rule element gating (for example, “requires a particular weapon quality”). If a detail can’t be expressed with conditions/predicate, the example notes the limitation.

---

### Example 1 — *Precise* (combat TN adjustment for Precision attacks)

**Goal:** cancel the default Precision penalty by giving the attacker **+20 TN** when the attack variant is **Precision**.

Create **TN Modifier**:

- Workflows: ✅ Combat
- TN Modifier Value: `20`
- Applies To: **Attacker (Self)**
- Add Condition → **Attack Variant = Precision**

Optional predicate equivalent:
- Predicate: `attack:variant:precision`

---

### Example 2 — *Lightning Reflexes* (allow parry vs ranged at -20)

Create **Defense Override**:

- Workflows: ✅ Combat
- Allow: **Parry**
- Against: **Ranged**
- TN Modifier: `-20`

> Limitation: this rule element can’t distinguish “weapon ranged” vs “spell ranged” unless your roll options include a custom tag you can predicate on.

---

### Example 3 — *Brawler* (+1 DoS with 2+ opponents in melee range)

Create **DoS Bonus**:

- Workflows: ✅ Combat
- Bonus: `1`
- Scope: **Combat Style**
- Add Condition → **Proximity**
  - Operator: `>=`
  - Count: `2`
  - Range: `Melee`

> Proximity checks require tokens on the canvas.

---

### Example 4 — *Crippling Strikes* (reduce target WT on melee attacks)

Create **WT Delta**:

- Workflows: ✅ Combat
- Delta: `-1`
- Add Condition → **Attack Mode = Melee**

---

### Example 5 — *Sneak Attack* (bonus damage while hidden)

Create **Damage Bonus**:

- Workflows: ✅ Combat
- Damage Type: `physical` (or your preferred type)
- Ignore AR: (optional)
- Add Condition → **Actor is Hidden**

Then choose one of:
- **Flat Value**: simple, always adds a constant bonus
- **Formula**: advanced scaling (see below)

Formula hint:
- The formula is evaluated against `actor.getRollData()` / `actor.system`.
- If you want it to scale with something like “Stealth rank”, first inspect roll data (see troubleshooting), then reference that path.

---

### Example 6 — *Creative* (spellcasting: +1 WB restraint for unconventional spells)

Create **Spell Modifier**:

- Workflows: ✅ Magic
- Restraint WB Delta: `+1`
- Spell Category: `Unconventional`
- Spell School: (Any)

---

## Troubleshooting & debugging

### “My rule doesn’t apply”
Check these in order:

1. **Runtime enabled** (GM): Debug Settings → Rule Elements → Enable runtime
2. **Rule element enabled** toggle is on
3. **Workflow gating**
   - If you only checked Combat, it won’t apply to Magic/Skill/etc.
   - If you unchecked everything, it becomes **All workflows**
4. **Validation warnings/errors**
   - Expand the element: the UI shows what failed
5. **Predicate/conditions**
   - If you used a predicate string, confirm the roll option exists
   - Prefer Conditions for simple gating

### Inspect what the actor exposes for formulas
If you want formulas that reference actor data:

1. Open **F12 → Console**
2. Run:
   ```js
   game.actors.getName("YOUR ACTOR NAME")?.getRollData?.()
   ```
3. Use the returned object paths in your formula (example: `@system.characteristics.str.value`).

### Use the Feature Inspector (great for passive mods)
Many sheets include a **Feature Inspector** panel that lists which traits/talents/powers contributed to derived totals.  
If you’re GM, you can use **Copy Debug JSON** to capture the exact contributions.

### Enable Rule Element Debug Logging
Debug Settings → Rule Elements → **Rule Element Debug Logging**  
This prints predicate checks and skip reasons to the console.

---

## Appendix: Notes on “authoritative override” for automated talents

For some built-in automated talents, the system can **yield** to rule elements of the same type.
This prevents double-stacking and allows safe overrides.

Practical takeaway:

- If a talent is already automated, and you add a rule element of the same lane/type to that talent item,
  the rule element becomes the *authoritative* behavior for that lane.

Use this carefully: prefer small changes and test in a sandbox scene before you deploy to a live campaign.
