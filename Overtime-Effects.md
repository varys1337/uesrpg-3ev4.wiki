# UESRPG OverTime Setup Guide

## What is OverTime?

OverTime effects are timed, repeating spell payloads that fire automatically during combat — such as **damage-over-time (DoT)** or **heal-over-time (HoT)** effects. When a spell with an OverTime configuration is cast, a special entry is embedded into the resulting Active Effect's `changes[]` array. The OverTime Engine detects these entries each time combat advances and executes the configured payload.

---

## Setting Up OverTime on a Spell

### Step 1: Enable OverTime

1. Open the spell item sheet
2. In the **Engine** tab, find the checkboxes row
3. Check **OverTime**
4. The OverTime configuration fieldset appears below

### Step 2: Configure the OverTime Fields

| Field | Description | Options / Values |
|-------|-------------|-----------------|
| **Trigger** | When the payload fires each tick | `Turn Start`, `Turn End`, `Round Start`, `Round End`, `World Time` |
| **Every** | Cadence interval number | Integer ≥ 1 (e.g., `1` = every round, `2` = every 2 rounds) |
| **Unit** | Cadence time unit | `Rounds` or `Seconds` |
| **Max** | Maximum number of ticks before auto-removal | Integer ≥ 1, or blank for unlimited |
| **Payload** | What happens each tick | `Damage`, `Heal`, `End Effect`, `Save Then Apply` |
| **Formula** | Dice/number expression for damage or healing | e.g., `1d6`, `4`, `2d8+3` |
| **Dmg Type** | Damage type (for damage payloads). Set to `healing` on a Damage payload for a Heal-over-Time that routes through the damage path. Set to `temporaryHealing` on a Heal payload to grant temp HP instead of regular HP. | Any system damage type (fire, frost, shock, poison, healing, temporaryHealing, etc.) |
| **Ignore Reduction** | When checked, damage bypasses armor/resistance/toughness (raw HP subtraction). When unchecked, damage is reduced normally. | Checkbox (default: off) |
| **Label** | Display name in chat messages | e.g., "Burning", "Regeneration" |
| **Chat Log** | Whether to post chat messages on each tick | Checkbox (default: on) |

#### Save-Based Fields (visible when Payload = "Save Then Apply")

| Field | Description |
|-------|-------------|
| **Save** | Characteristic used for the save (STR, END, AGI, INT, WP, PRC, PRS, LCK) |
| **TN** | Target number for the save roll |
| **Pass** | What happens on a successful save: `End Effect`, `Halve Dmg`, `Negate` |
| **Fail** | What happens on a failed save: `Damage`, `Condition` |

### Step 3: Using Presets (Optional)

Click a preset button to instantly populate all OverTime fields:

| Preset | Description |
|--------|-------------|
| **DoT** | Damage each turn start (1d6 fire) |
| **HoT** | Heal each turn end (1d6) |
| **Save Each Round** | Save vs END each turn end, damage on fail (poison) |
| **End After Rounds** | Damage for 3 rounds then auto-remove |

---

## Common Configurations

### Regeneration (HoT)
```
Trigger:     Turn Start
Every:       1 Round
Payload:     Heal
Formula:     4        (or use SS×2 scaling)
Max:         (blank — unlimited, controlled by Upkeep)
Label:       Regeneration
Chat Log:    ☑
```

### Burning (DoT)
```
Trigger:     Turn Start
Every:       1 Round
Payload:     Damage
Formula:     2d6
Dmg Type:    Fire
Max:         3        (burns for 3 rounds)
Label:       Burning
Chat Log:    ☑
```

### Poison (Save to End)
```
Trigger:     Turn End
Every:       1 Round
Payload:     Save Then Apply
Formula:     1d6
Dmg Type:    Poison
Save:        END
TN:          50
Pass:        End Effect
Fail:        Damage
Max:         10       (max 10 rounds)
Label:       Poisoned
Chat Log:    ☑
```

### Slow Drain (Every 2 Rounds)
```
Trigger:     Turn Start
Every:       2 Rounds
Payload:     Damage
Formula:     1d4
Dmg Type:    Magic
Max:         (blank)
Label:       Mana Drain
Chat Log:    ☑
```

---



## Debugging

### Enable Debug Logging

Open the UESRPG Debug Settings menu and enable **OverTime Debug**. This sends detailed logs to the console:

```
[UESRPG][OverTime] ═══ OverTime Tick START ═══
[UESRPG][OverTime] Collection Summary: 1 eligible | scanned 3 effects on 4 actors
[UESRPG][OverTime]   Skipped: disabled=0, upkeepAwaiting=0, stale=0, wrongTrigger=1, wrongActor=0, cadence=0, maxTicks=0
```

### Inspect an AE's OverTime Data

In the browser console:
```javascript
// Get an actor
const actor = canvas.tokens.controlled[0]?.actor;

// List all effects with OverTime changes
for (const ef of actor.effects) {
  const otChanges = ef.changes.filter(c => c.key.startsWith("flags.uesrpg-3ev4.OverTime"));
  if (otChanges.length) {
    console.log(ef.name, otChanges.map(c => JSON.parse(c.value)));
  }
}

// Check using API
game.uesrpg.magic.overTime.hasConfig(actor.effects.contents[0]);
game.uesrpg.magic.overTime.getConfig(actor.effects.contents[0]);
```

### Manually Add OverTime to an AE (API)

```javascript
// Build a change entry
const change = game.uesrpg.magic.overTime.buildChange({
  trigger: "turnStart",
  payloadType: "heal",
  formula: "1d8",
  label: "Custom Regen"
});

// Add to an existing AE
const effect = actor.effects.getName("My Effect");
const updatedChanges = [...effect.changes, change];
await effect.update({ changes: updatedChanges });
```

---

## Payload Types Reference

| PayloadType | Behavior |
|-------------|----------|
| `damage` | Rolls `formula`, delegates to the centralized `applyDamage()` pipeline. Respects `ignoreReduction`, damage type immunity, temp HP absorption, wound threshold, and dispatches `uesrpgDamageApplied` hook. If `damageType` is `healing`, automatically redirects to `applyHealing()` (dispatching `uesrpgHealingApplied` for Bleeding interaction). |
| `heal` | Rolls `formula`, delegates to the centralized `applyHealing()` pipeline (capped at max HP). Dispatches `uesrpgHealingApplied` hook. If `damageType` is `temporaryHealing`, grants temp HP instead (non-stacking, uses higher value). |
| `endEffect` | Removes the AE from the target. No roll. |
| `saveThenApply` | Rolls 1d100 vs `saveTN + characteristic bonus`. On pass: executes `saveSuccess` action. On fail: executes `saveFailure` action. The `halve` success action evaluates the formula first, then applies `floor(total / 2)` as damage. |

### Save Success Actions

| Value | Behavior |
|-------|----------|
| `endEffect` | Removes the AE from the target |
| `halve` | Applies half damage (formula ÷ 2) |
| `negate` | No effect this tick |

### Save Failure Actions

| Value | Behavior |
|-------|----------|
| `damage` | Applies full damage from formula |
| `condition` | Posts "condition persists" message (effect stays) |

---

## Trigger Reference

| Trigger | When it fires | Best for |
|---------|--------------|----------|
| `turnStart` | At the start of the affected actor's turn | DoT that should fire before they act |
| `turnEnd` | At the end of the affected actor's turn | HoT, save-to-end-at-end-of-turn |
| `roundStart` | At the start of each combat round | Round-based group effects |
| `roundEnd` | At the end of each combat round | Round-based cleanup effects |
| `worldTime` | When world time advances outside combat | Out-of-combat effects (use `seconds` cadence unit) |

---
## API Reference

Available at `game.uesrpg.magic.overTime`:

| Method | Description |
|--------|-------------|
| `createConfig(overrides)` | Create a default OverTime config object |
| `hasConfig(effect)` | Check if an AE has OverTime configuration |
| `getConfig(effect)` | Get the first OverTime config from an AE |
| `buildChange(config)` | Build a changes[] entry for AE creation |
| `CHANGE_KEY` | The AE changes key constant (`flags.uesrpg-3ev4.OverTime`) |

