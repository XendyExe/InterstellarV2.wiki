# Interstellar.json Schema
The `interstellar.json` found in your root folder is the core of any Interstellar resource pack.
Remember that all paths in Interstellar are relative, use `~/` to return to root.

## Example `interstellar.json` (Strawberry Jam's)
```
{
    "name": "Strawberry Jam",
    "id": "interstellar.internal",
    "creator": "Xendy, SJ Collab Team, DMR Team",
    "icon": "icon.jpg",
    "description": "A variety of modded Celeste backgrounds and textures. See https://gamebanana.com/mods/424541. Also contains Darkmoon Ruins, see https://gamebanana.com/mods/393245",
    "zones": {
        "The Nest": "./Lobby/zone.json",

        "Hummingbird": "./BeginnerHeartside/zone.json",
        "Finch": "./IntermediateHeartside/zone.json",
        "Sparrow": "./AdvancedHeartside/zone.json",

        "Raven": "./ExpertHeartside/zone.json",
        "Falcon": "./GrandmasterHeartside/zone.json",

        "The Pits": "./Clockwork/zone.json",
        "Vulture": "./DarkmoonRuins/zone.json",
        "Canary": "./Paint/zone.json",

        "Super Special Event Zone": "./WorldAbyss/zone.json",
        "Combat Simulator": "./ExpertHeartside/combatsim.json"
    },
    "audio": {
        "comms_blip.webm": "./sfx/comms.webm",
        "hit.webm": "./sfx/hit.webm",
        "pewpew_low.webm": "./sfx/botfire.webm",
        "fire.webm": "./sfx/fire.webm",
        "death.webm": "./sfx/break.webm",
        "reload.webm": "./sfx/reload.webm",
        "pickup.webm": "./sfx/cargo.webm",
        "build_tile.webm": "./sfx/fastbreak.webm",
        "build_machine.webm": "./sfx/longwrench.webm",
        "no_ammo.webm": "./sfx/failFire.webm"
    },
    "menu": ["Raven", "Falcon"],
    "font": "Lexend-VariableFont_wght.ttf"
}
```
## Required elements:
These keys are required for the JSON to work:
### [String] `name`: The name of your mod
### [String] `id`: The ID of your mod.
- It's recommended to do `yourname.modname` format. Ids cannot start with `interstellar.` since this is reserved for internal mods.
### [String] `creator`: Who made this mod
### [String] `description`: Description of the mod
### [Boolean] `texture_pack`: Is this mod a vanilla texture pack
- While not truely required, if your mod is a vanilla texture pack and you want an `interstellar.json` to make the mod have an entry in the mod manager you must set this to `true`
## Optional elements:
None of these are required
### [Map] `zones`: Pointers to zone jsons in the format of `"zone name": "path to json"`
See Zones.json schema for information on that.
### [Map] `audio`: Modded audio

### [Array] `menu`: What zones to display in the menu
- Example: `["zone in new us", "zone in old us"]`
- Use full names of the zones when writing this, like `The Nest` or `Falcon`
### [String] `font`: Path to a custom font
### [String] `icon`: Path to an icon for this mod
Icons are recommended to be square pngs.
### [String] `scripting`: The scripting type of this mod
Currently, we only support `commonjs` scripting.
### [String] `entrypoint`: Entrypoint of scripting mod
This file should have a default export of a class extending `InterstellarScriptingMod`