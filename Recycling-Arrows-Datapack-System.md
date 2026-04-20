# Recycling Arrows Datapack System

`Recycling Arrows` supports a simple datapack-based drop override system.

This system allows you to control what an embedded arrow drops when the target dies.

It is designed for lightweight customization:

* recover the original arrow
* turn arrows into materials
* make some arrows unrecoverable
* preserve NBT for special arrows
* reuse another arrow type's drop logic

## Version

This system is available in **1.4.0 and above**.

## Basic Idea

When a mob dies, Recycling Arrows normally drops the stored arrow item back into the world.

From `1.4.0+`, you can override that behavior with datapacks.

For each stored arrow item, the mod looks for a matching JSON file under:

`data/<namespace>/recycling_arrows/<item_path>.json`

Examples:

* `minecraft:arrow` → `data/minecraft/recycling_arrows/arrow.json`
* `minecraft:tipped_arrow` → `data/minecraft/recycling_arrows/tipped_arrow.json`

If no matching JSON exists, the mod will automatically **fall back to the original resolved arrow item**.

## Config Interaction

This datapack system can be disabled in config.

When the config option is turned off, datapack overrides are ignored and all arrow drops always use the normal fallback result.

Default:

`enableDatapackDrops = true`

## File Format

Each file contains a root object with a `results` array.

Example:

```
{
  "results": [
    {
      "weight": 1,
      "items": [
        "minecraft:arrow"
      ]
    }
  ]
}
```

Each entry inside `results` is a **pool**.

When the arrow is dropped, the mod selects **one pool** using weighted random selection.

After one pool is chosen, that pool produces the final drop result.

## Pool Structure

A pool must contain:

* `weight`
* either `items`
* or a string `results` reference

### Option A: `items`

Use `items` when you want the chosen pool to directly produce drops.

Example:

```
{
  "weight": 3,
  "items": [
    "minecraft:stick",
    "minecraft:flint"
  ]
}
```

In this case, if this pool is selected, both items are dropped.

This is **additive inside the chosen pool**, but the overall system is still **one weighted pool chosen per arrow**.

### Option B: string `results`

Use string `results` when you want this pool to refer to another arrow type's logic.

Example:

```
{
  "weight": 1,
  "results": "minecraft:arrow"
}
```

If this pool is selected, the mod will resolve drops as if the stored arrow were `minecraft:arrow`.

This is useful when one arrow type should partially share another arrow type's behavior.

## Item Entry Types

Inside `items`, each entry can be either:

### 1. A plain item ID string

Example:

```
"minecraft:arrow"
```

This always drops that item.

### 2. An object

Example:

```
{
  "item": "minecraft:feather",
  "chance": 0.35
}
```

Supported fields:

* `item` — required
* `chance` — optional, default `1.0`
* `function` — optional

## Supported Functions

Currently supported:

### `copy_data`

Example:

```
{
  "item": "minecraft:tipped_arrow",
  "function": "copy_data"
}
```

This copies the stored arrow's NBT data onto the dropped item.

This is mainly useful for arrows whose item data matters, such as:

* tipped arrows
* modded arrows with custom NBT
* other data-sensitive projectile items

If the source arrow has no tag, nothing special is copied.

## Weighted Selection

The `results` array is a weighted pool list.

Example:

```
{
  "results": [
    {
      "weight": 1,
      "items": [
        "minecraft:arrow"
      ]
    },
    {
      "weight": 3,
      "items": [
        { "item": "minecraft:feather", "chance": 0.35 },
        "minecraft:stick",
        "minecraft:flint"
      ]
    },
    {
      "weight": 1,
      "items": []
    }
  ]
}
```

This means:

* weight 1 → recover the arrow intact
* weight 3 → recover materials instead
* weight 1 → recover nothing

The mod picks **one** of these three pools.

If the second pool is selected, it then processes all entries inside that pool.

So this is:

* **weighted choice between pools**
* **additive processing inside the chosen pool**

## Empty Drops

You can intentionally make a chosen result drop nothing:

```
{
  "weight": 1,
  "items": []
}
```

If this pool is selected, nothing is dropped.

This is treated as a valid explicit result. It does **not** trigger fallback.

## Fallback Behavior

Fallback only happens when the datapack system cannot provide a matching rule.

Fallback occurs when:

* there is no JSON for that arrow item
* datapack drops are disabled in config
* a cyclic reference is detected

Fallback does **not** occur when:

* a valid JSON exists and selects an empty `items` pool
* a valid JSON exists and intentionally produces no drops

Fallback means the mod drops the original resolved arrow item, the same as the pre-datapack behavior.

## Reference Chains

A pool may refer to another arrow type:

```
{
  "weight": 1,
  "results": "minecraft:arrow"
}
```

This can chain across files.

For example:

* `modded_arrow.json` refers to `minecraft:tipped_arrow`
* `tipped_arrow.json` refers to `minecraft:arrow`

The mod will continue resolving until it reaches a real item pool.

### Cyclic references

Do **not** create cycles like this:

* `a` → `b`
* `b` → `a`

If a cycle is detected, the mod stops and falls back to the original resolved arrow item.

## Example: Normal Arrow

File:

`data/minecraft/recycling_arrows/arrow.json`

Contents:

```
{
  "results": [
    {
      "weight": 1,
      "items": [
        "minecraft:arrow"
      ]
    },
    {
      "weight": 3,
      "items": [
        { "item": "minecraft:feather", "chance": 0.35 },
        "minecraft:stick",
        "minecraft:flint"
      ]
    },
    {
      "weight": 1,
      "items": []
    }
  ]
}
```

Interpretation:

* sometimes you recover the whole arrow
* more often you only recover materials
* sometimes the arrow is completely lost

## Example: Tipped Arrow

File:

`data/minecraft/recycling_arrows/tipped_arrow.json`

Contents:

```
{
  "results": [
    {
      "weight": 1,
      "items": [
        { "item": "minecraft:tipped_arrow", "function": "copy_data" }
      ]
    },
    {
      "weight": 1,
      "results": "minecraft:arrow"
    }
  ]
}
```

Interpretation:

* half the time, recover the tipped arrow with its original data
* half the time, use the normal arrow recovery logic instead

## JSON Rules and Notes

### File names

The file name must match the item path.

Examples:

* `minecraft:arrow` → `arrow.json`
* `minecraft:tipped_arrow` → `tipped_arrow.json`

### Namespace

The namespace must also match the item ID you want to override.

Examples:

* `minecraft:arrow` → `data/minecraft/recycling_arrows/arrow.json`
* `spartanweaponry:bolt` → `data/spartanweaponry/recycling_arrows/bolt.json`

### Valid object item entry

This is valid:

```
{
  "item": "minecraft:tipped_arrow",
  "function": "copy_data"
}
```

This is **not** valid JSON:

```
{
  "minecraft:tipped_arrow",
  "function": "copy_data"
}
```

### Comments

Normal JSON does not support comments.

If you want to annotate files, use a dummy field such as:

```
"__comment__": "text here"
```

The current parser ignores unknown root fields, but you should still keep comments minimal and avoid relying on them for logic.

## Design Recommendations

A few practical patterns:

### Full recovery

Use one pool with the original arrow item.

```
{
  "results": [
    {
      "weight": 1,
      "items": [
        "minecraft:arrow"
      ]
    }
  ]
}
```

### Partial recovery

Mix intact arrow recovery with material breakdown and empty result pools.

### Special arrow preservation

Use `copy_data` when the arrow's tag matters.

### Reuse common logic

Use string `results` references to avoid repeating the same recovery rules across many arrow types.

## Troubleshooting

### Nothing changes

Check:

* the config did not disable datapack drops
* the file path matches the item ID exactly
* the JSON is valid
* the resource pack/datapack is loaded

### Drops are always default fallback

Check:

* there is actually a matching JSON for that arrow item
* the namespace and path are correct
* the file is named correctly
* there is no cyclic reference

### Tipped arrow data is lost

Check:

* you used an object entry, not a plain string
* the entry uses `"function": "copy_data"`

Correct:

```
{
  "item": "minecraft:tipped_arrow",
  "function": "copy_data"
}
```

## Summary

The Recycling Arrows datapack system is intentionally small.

It gives you a simple way to define:

* which arrow types are recoverable
* whether recovery is full, partial, or impossible
* whether special arrow data should be preserved
* whether one arrow type should inherit another arrow type's recovery logic

If no rule is present, the mod safely falls back to the normal arrow item result.