# Data pack format reference

This page documents every field used by the data pack format version `1`. For a step-by-step guide, see [Creating Data Packs](Creating-Data-Packs).

## Root object

```json
{
  "version": 1,
  "id": "cool-mod",
  "name": "Cool Mod",
  "modVersion": "1.0.0",
  "data": {
    "consumables": {
      "RALSEI_SLOP": {
        "id": 450,
        "displayName": "RalseiSlop",
        "chapters": [3, 4],
        "heal": 150,
        "tpGain": 80
      }
    }
  }
}
```

| Property | Required | Description |
| --- | --- | --- |
| `version` | Yes | Must be `1`. |
| `id` | Yes | Stable unique identifier for this pack. That is how the editor identifies it. It's used to correctly replace data packs when updating. |
| `name` | Yes | Human-readable pack name. |
| `modVersion` | No | Version of the mod or content. |
| `data` | Yes | Object with one or more data groups. Each group contains one or more entries. |

Properties `id`, `name`, and `modVersion` must contain non-empty text.

## Common entry fields

These are used by all data groups.

```json
{
  "example_item": {
    "id": 9002,
    "displayName": "Example Item",
    "description": "An item added by a data pack.",
    "chapters": [3, 4, 5]
  }
}
```

| Property | Required | Description |
| --- | --- | --- |
| `id` | Yes | Positive integer ID that represents a real ID from the game. |
| `displayName` | Yes | Display name |
| `description` | No | Description |
| `chapters` | No | Non-empty array containing chapter numbers `1` through `5`. |

Entry keys can only contain letters, numbers, and underscores. An ID can't be repeated in the same group of data. For example, you can't have two consumables represented by the ID `37` in the same data pack. I think it's pretty obvious why.

## Data groups

### `keyItems`, `phoneContacts`, and `rooms`

These groups use only the common entry fields explained [above](#common-entry-fields).

```json
{
  "keyItems": {
    "example_key": {
      "id": 9100,
      "displayName": "Example Key"
    }
  },
  "phoneContacts": {
    "example_contact": {
      "id": 9200,
      "displayName": "Example Contact"
    }
  },
  "rooms": {
    "example_room": {
      "id": 9300,
      "displayName": "Example Room",
      "description": "A room added by a data pack."
    }
  }
}
```

### `weapons` and `armors`

| Property | Description |
| --- | --- |
| `stats` | Object with integer `attack`, `defence`, and `magic` values from `-999` to `999`. All three properties are required when `stats` is present. |
| `ability` | Ability text |
| `characters` | Non-empty array of character names: `kris`, `susie`, `ralsei`, or `noelle`. |
| `icon` | Equipment icon ID supported by the editor. |

```json
{
  "weapons": {
    "example_weapon": {
      "id": 9001,
      "displayName": "Example Weapon",
      "stats": {
        "attack": 12,
        "defence": 0,
        "magic": 3
      },
      "ability": "A short ability description.",
      "characters": ["kris"]
    }
  }
}
```

### `spells`

| Property | Description |
| --- | --- |
| `characters` | Non-empty array of `kris`, `susie`, `ralsei`, or `noelle`. |
| `tpCost` | Integer from `0` to `100`. |

```json
{
  "spells": {
    "example_spell": {
      "id": 9400,
      "displayName": "Example Spell",
      "description": "A spell added by a data pack.",
      "characters": ["ralsei"],
      "tpCost": 25
    }
  }
}
```

### `consumables`

| Property | Range or value |
| --- | --- |
| `heal` | Whole number from `0` to `999`. |
| `healPercent` | Integer from `0` to `100`. |
| `healByCharacter` | Object that maps character names to heal values from `0` to `999`. |
| `healPercentByCharacter` | Object that maps character names to percentages from `0` to `100`. |
| `tpGain` | Integer from `0` to `100`. |
| `revivePercent` | Integer from `0` to `100`. |
| `healsParty` | `true` or `false`. |
| `overworld` | Object with the four healing fields above. |
| `extraHeal` | Object with `host` and `character` being character names, and `amount` being an integer from `0` to `999`. |

```json
{
  "consumables": {
    "example_potion": {
      "id": 9500,
      "displayName": "Example Potion",
      "heal": 40,
      "healPercentByCharacter": {
        "kris": 10,
        "susie": 15
      },
      "tpGain": 5,
      "healsParty": false,
      "overworld": {
        "heal": 50
      }
    }
  }
}
```

### `lightWorldItems`

| Property | Range or value |
| --- | --- |
| `weapon` | `true` or `false`. |
| `armor` | `true` or `false`. |
| `attack` | Integer from `-999` to `999`. |
| `defence` | Integer from `-999` to `999`. |
| `heal` | Integer from `0` to `999`. |
| `darkWorldWeapon` | Integer ID of the linked Dark World weapon. |
| `darkWorldArmor` | Integer ID of the linked Dark World armor. |

```json
{
  "lightWorldItems": {
    "example_light_item": {
      "id": 9600,
      "displayName": "Example Light Item",
      "weapon": true,
      "attack": 4,
      "darkWorldWeapon": 9001
    }
  }
}
```

### `flags`

| Property | Description |
| --- | --- |
| `volatile` | `true` or `false`. |
| `valueType` | One of `boolean`, `number`, `map`, or `color`. |
| `valueRules` | Optional object controlling the editor field. |

`valueRules` can contain:

| Property | Description |
| --- | --- |
| `min`, `max` | Integer bounds. |
| `allowedValues` | Array of allowed integers. |
| `map` | Object that maps integer values to non-empty labels. JSON object keys must contain integers. |
| `unusedValues` | Array of integer values shown as unused. |
| `invertedBoolean` | `true` or `false` for an inverted boolean flag. |
| `booleanMap` | Object with `trueValues` and `falseValues` being arrays of integers, and `writeTrue` and `writeFalse` being integers. |

Example:

```json
{
  "flags": {
    "example_mode": {
      "id": 9700,
      "displayName": "Example Mode",
      "valueType": "map",
      "valueRules": {
        "map": {
          "0": "Off",
          "1": "On",
          "2": "Debug"
        },
        "unusedValues": [2]
      }
    }
  }
}
```

For a `booleanMap`, `trueValues` and `falseValues` must be arrays of integers, and `writeTrue` and `writeFalse` must be integers:

```json
{
  "valueType": "boolean",
  "valueRules": {
    "booleanMap": {
      "trueValues": [1, 2],
      "falseValues": [0],
      "writeTrue": 10,
      "writeFalse": 11
    }
  }
}
```

## Clearing built-in metadata

You can effectively replace a built-in data entry with your own by setting the ID to the real ID from the game. In this example, we are using the consumable ID `37`, which is `TVSlop`. This replaces only the specified values, so if you want to delete something then you have to set it to `null` for that specific property.

```json
{
  "consumables": {
    "RALSEI_SLOP": {
      "id": 37,
      "displayName": "RalseiSlop",
      "description": null,
      "chapters": [3, 4],
      "heal": 150,
      "tpGain": 80
    }
  }
}
```

## Current limitations

These are somewhat opinionated arbitrary limits. If you find them restrictive I encourage you to propose changes in an issue or pull request.

- File size: 1 MiB maximum.
- Entries: 5,000 maximum across the whole pack.
- Display name: 200 characters maximum.
- Description: 2,000 characters maximum.
- Ability: 100 characters maximum.
- Equipment attack, defence, and magic: `-999` to `999`.
- Healing values: `0` to `999`.
- Percentages, TP gain, and TP cost: `0` to `100`.

Object properties that are unknown are rejected. This can save you a headache when you, for example, misspell some name.
