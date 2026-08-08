To allow tools to show trims or modify which trim a tool receives, create a client trim overlay at `assets/<namespace>/overlay/trim_material/<path>.json` and its associated textures. At runtime, the item model will be combined with the specified trim model.

Note the item must be included in the `#tooltrims:trimmable_tools` item tag to allow trimming in the smithing table. By default it includes all `#minecraft:swords`, `#minecraft:pickaxes`, etc.

For example, Bob's Mod adds a new scythe weapon.

`assets/bobsmod/tooltrims/trim_overlay/scythe.json`

```jsonc
{
  // Items this overlay should apply to
  "items": [
    "bobsmod:wooden_scythe",
    "bobsmod:copper_scythe",
    "bobsmod:iron_scythe",
    "bobsmod:golden_scythe",
    "bobsmod:diamond_scythe",
    "bobsmod:netherite_scythe"
  ],

  // Item model definition/client item for just the trim part of the texture
  // Can use the normal minecraft:select, minecraft:range_dispatch, etc.
  // See https://minecraft.wiki/w/Items_model_definition for more info
  "model": {

    // tooltrims:trims is a special item model type that only works in trim overlays.
    // It will generate `minecraft:select` cases for every material & pattern found.
    "type": "tooltrims:trims",

    // Item model parent
    "parent": "minecraft:item/handheld",

    // Texture key to apply the paletted trim texture to. Optional, defaults to `layer0`.
    "texture_key": "layer0",

    // Base path of the trim textures, combined with pattern suffix (see below)
    "base_path": "bobsmod:trims/items/scythe"
  }
}
```

For each use of the `tooltrims:trims` model and supported trim pattern, you must include a texture `<base_path>_<pattern.suffix>`. For example, to support the base mod's patterns, this will require the follow textures to be present:

- `assets/bobsmod/textures/trims/items/scythe_linear.png`
- `assets/bobsmod/textures/trims/items/scythe_tracks.png`
- `assets/bobsmod/textures/trims/items/scythe_charge.png`
- `assets/bobsmod/textures/trims/items/scythe_frost.png`

Note that tool trims use a [different palette](https://github.com/ThePotatoArchivist/ToolTrimsMod/blob/main/src/main/resources/assets/tooltrims/textures/trims/color_palettes/key.png) from vanilla's, and your trim textures must follow the same palette.

Mods/datapacks/resourcepacks separately adding [[client trim materials|Client Trim Material]] and client trim overlays will automatically be compatible with each other and display correctly.

See [the source code](https://github.com/ThePotatoArchivist/ToolTrimsMod/tree/main/src/main/generated/assets/tooltrims/tooltrims/trim_overlay)  for more examples.