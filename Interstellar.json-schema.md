# Interstellar.json Schema
The `interstellar.json` found in your root folder is the core of any Interstellar resource pack.
Remember that all paths in Interstellar are relative, use `~/` to return to root.

## Required elements:
These keys are required for the JSON to work:
### `name`
This is the name of your mod
```
{
    "name": "Your Mod Name"
}
```
### `id`
This is the id of your mod, ids should be in all lowercase english letters, and can include numbers.
```
{
    "id": "author.modname"
}
```
### `creator`
The author of the mod
```
{
    "creator": "Xendy"
}
```
### `description`
A description of your mod
```
{
    "description": "This is a very cool mod that adds strawberries."
}
```
### `texture_pack`
This is not strictly required, but if your mod is a vanilla texture pack and you want an `interstellar.json` to make the mod have an entry in the mod manager you must set this to `true`
```
{
    "texture_pack": true
}
```
## Optional elements:
While none of these are required, you likely want them as these are the main ones that add features to your resource pack.
### `icon`
> Default: interstellar logo

Icons are recommended to be square pngs.
```
{
    "icon": "./path/to/your/icon"
}
```
### `zones`
Link zone jsons to zones. Zone names should be the full name of the zones.
```
{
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
    }
}
```
> Example from the Strawberry Jam resource pack

### `audio`
Specify different audio to use for drednot.
```
{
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
    }
}
```
> Example from Strawberry Jam resource pack

### `menu`
The indexes of this array specifies which server is what background
```
{
    "menu": ["Raven", "Falcon"]
}
```
### `font`
Path to a custom font. This should support .ttf and .woff
```
{
    "font": "./Lexend-VariableFont_wght.ttf"
}
```
### `scripting`
What type of scripting is this. Supported scripting methods include:
- `commonjs`: CommonJS style imports and exports using `require()` and `exports`
```
{
    "scripting": "commonjs"
}
```
### `entrypoint`
Entrypoint of the scripting mod. This should be a file that has a default export of a class extending `InterstellarScriptingMod`
```
{
    "entrypoint": "./dist/index.js"
}
```