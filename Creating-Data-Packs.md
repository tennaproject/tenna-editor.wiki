# Creating data packs

Create a `.json` file with the required root fields and at least one data group entry:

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

Save the file, then import it from **Settings -> Data packs**. Open a save, activate the pack from **Overview -> Data packs**, and check that there are no errors.

## Choose a pack ID

The root string `id`, such as `"cool-mod"`, identifies the data pack inside Tenna Editor. It's used to replace the existing pack when updating, so it's crucial to keep it the same across releases of the same data pack.

Use `name` for the human-readable name. Use `modVersion` for the version of the mod or content described by the pack. Updating `name` or `modVersion` does not create a new pack when `id` is the same. It will simply update the existing pack effectively replacing the name and version.

Do not confuse the root pack `id` with an entry's numeric `id`, which is the real ID from the game or mod:

| Location | Example | Meaning |
| --- | --- | --- |
| Root `id` | `"cool-mod"` | Identifies the data pack in Tenna Editor. |
| Entry `id` | `450` | Identifies the consumable in the game or mod and is the value used by the save. |

## Match the game or mod IDs

Get each numeric ID from the game's data, save data, the mod's source code, or the mod's documentation.
IDs belong to their data group. Consumable ID `450` and flag ID `450` refer to different entities and can both exist in the same pack because they belong to different data groups.

## Add entries

The `data` object can contain these groups:

| Group | Use it for |
| --- | --- |
| `consumables` | Healing items, revive items, TP items, and party consumables |
| `keyItems` | Key items |
| `weapons` | Dark World weapons |
| `armors` | Dark World armor |
| `lightWorldItems` | Light World items and their Dark World counterparts |
| `phoneContacts` | Phone contacts |
| `spells` | Character spells and TP costs |
| `rooms` | Room names |
| `flags` | Named flags and value controls |

Each entry needs the `id` and a `displayName`. The object key is not written to the save, but for ease of maintenance it's recommended to name them in a way that makes them identifiable.

```json
{
  "consumables": {
    "RALSEI_SLOP": {
      "id": 450,
      "displayName": "RalseiSlop"
    }
  }
}
```

## Limit entries to specific chapters or characters

Use `chapters` when an entry should appear only for specific chapters:

```json
{
  "id": 450,
  "displayName": "RalseiSlop",
  "chapters": [3, 4]
}
```

Weapons, armors, and spells can use `characters` to list who may use or equip them. Supported names are `kris`, `susie`, `ralsei`, and `noelle`.

## Override a built-in entry

If a mod changes or repurposes a built-in entry, use that entry's existing game ID. For example, if Cool Mod replaces `TVSlop` instead of defining a separate consumable, its game code would use `TVSlop`'s ID `37`. So the pack would be:

```json
{
  "version": 1,
  "id": "cool-mod",
  "name": "Cool Mod",
  "modVersion": "1.0.0",
  "data": {
    "consumables": {
      "RALSEI_SLOP": {
        "id": 37,
        "displayName": "RalseiSlop",
        "chapters": [3, 4],
        "heal": 150,
        "tpGain": 80
      }
    }
  }
}
```

Set an optional field to `null` when the mod removes the built-in value. For example, this removes `TVSlop`'s built-in description:

```json
{
  "id": 37,
  "displayName": "RalseiSlop",
  "description": null,
  "chapters": [3, 4],
  "heal": 150,
  "tpGain": 80
}
```

`id`, `displayName`, and `chapters` cannot be nulled.

## Conflicts

IDs must be unique within each data group in a pack. Two packs also cannot be active simultaneously when they use the same ID in the same data group.

## Format reference

See [Data Pack Format Reference](Data-Pack-Format-Reference) for every accepted field, numeric range, and current limitations.
