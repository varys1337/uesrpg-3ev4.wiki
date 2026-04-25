# UESRPG 3ev4 Localization Setup Guide


Official Foundry references:

- Foundry VTT localization article: <https://foundryvtt.com/article/localization/>
- Foundry VTT v14 `Localization` API: <https://foundryvtt.com/api/v14/classes/foundry.helpers.Localization.html>

---

## Current System State

The system already has a `lang/` folder with English  localization files:

```text
uesrpg-3ev4/
├── lang/
│   ├── en.json
```

The `system.json` has one existing languages:

```json
"languages": [
  {
    "lang": "en",
    "name": "English",
    "path": "lang/en.json"
  },
]
```
---


## Adding a New Language

To add a new localization, use `lang/en.json` as the source file for any additional language.

Example: adding Brainrot localization.

### Step 1: Copy the English file and place the new one in the same folder

```text
lang/en.json -> lang/brnrt.json
```

Expected folder structure:

```text
uesrpg-3ev4/
├── lang/
│   ├── en.json
│   ├── brnrt.json
└── system.json
```

### Step 2: Translate the file

**Translate values only. Do not rename keys.**

Correct:

```json
{
  "UESRPG": {
    "Common": {
      "Cancel": "Boop"
    }
  }
}
```

Incorrect:

```json
{
  "UESRPG": {
    "Common": {
      "Boop": "Boop"
    }
  }
}
```

The key remains `Cancel`. Only the value changes.

### Step 3: Register the language in `system.json`

Add a new entry to the `languages` array:

```json
{
  "lang": "brnrt",
  "name": "Brainrot",
  "path": "lang/brnrt.json"
}
```

Full example:

```json
"languages": [
  {
    "lang": "en",
    "name": "English",
    "path": "lang/en.json"
  },
  {
    "lang": "brnrt",
    "name": "Brainrot",
    "path": "lang/brnrt.json"
  },
]
```

### Step 4: Enjoy
<img width="1722" height="1252" alt="{73C64393-AB55-45B0-AE7A-B41A59F35CA7}" src="https://github.com/user-attachments/assets/af1946d4-31a0-4e50-9944-6c168408bc1a" />
