To allow tool trims to show custom trim materials, create a client trim material at `assets/<namespace>/tooltrims/trim_material/<path>.json`. The namespace and path should match the id of the trim material.

For example, Bob's Mod adds a new trim material `bobsmod:aluminium`. 

`assets/bobsmod/tooltrims/trim_material/aluminium.json`

```jsonc
{
    // Texture id of the material's color palette.
    "asset_name": "bobsmod:trims/color_palettes/aluminium",

    // Color palettes paths are different in 26.3 and above:
    // "asset_name": "bobsmod:trim/aluminium",
    

    // A suffix used to generate assets. Should be a valid identifier path and be unique to your material.
    "suffix": "bobsmod_aluminium"
}
```

Mods/datapacks/resourcepacks separately adding client trim materials and [[client trim overlays|Client Trim Overlay]] will automatically be compatible with each other and display correctly.

See [the source code](https://github.com/ThePotatoArchivist/ToolTrimsMod/tree/main/src/main/generated/assets/minecraft/tooltrims/trim_material) for more examples.