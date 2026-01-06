# Zones
Zone jsons are what enables you to have different things in each zone.
### `name` (required)
Name of the zone. This is displayed on gates and in the top left of the screen.
```
{
    "name": "Starfruit Supernova Heartside"
}
```
### `description` (required)
Description of the zone. This is displayed on gates and in the top left of the screen.
```
{
    "description": "Anarchic - Expert Heartside [Raven]"
}
```
### `color` (required)
The color of the zone, displayed on gates and the top left of the screen. Colors should be in hex.
```
{
    "color": "#ff7aac"
}
```
### `cycle_style`
If you want your zone to cycle between several subzones, use this to specify the order in which to cycle in. The numbers are the indexes of what you specified in `subzones`.
```
{
    "cycle_style": [0, 0, 1, 2, 3, 3, 2, 1]
}
```
### `cycle_time`
How long between each transition in seconds
```
{
    "cycle_time": 60
}
```
### `use_nav`
Instead of cycle zones, you can also use nav destinations to choose your subzone
| Index  | Zone          |
| ------ | ------------- |
| 0      | Hummingbird   |
| 1      | Finch         |
| 2      | Sparrow       |
| 3      | Raven         |
| 4      | Falcon        |
```
{
    "use_nav": true
}
```
### `nav_default`
When the nav zone cannot be determined for some reason, which subzone do we use as a default?
```
{
    "nav_default": 0
}
```
### `smooth_transition`
Should we fade between subzone transitions or use the glitch effect to transition?
```
{
    smooth_transition: true
}
```
### `music`
The path to the music file that should play in this zone. Music will be seamlessly looped.
- Music is recommended to be 48000 hz
- Mp3s do not seamlessly loop due to the format of the file.
```
{
    "music": "path/to/music.ogg"
}
```
### `music_start`
Where to start the music in seconds. Having music start set to 10 will start playing the music at 10 seconds.
```
{
    "music_start": 10
}
```
### `textures`
A map of drednot textures to replace while in this zone.
```
{
    "textures": {
        "tiles_overworld.png": "./Textures/tiles_overworld.png",
        "ball.png": "./Textures/ball.png",
        "loot_sign.png": "./Textures/loot_sign.png"
    }
}
```
### `filters`
A map of filters to apply to this zone. You are given access to all of pixi-filters filters, and can change properties of them in their dictionary.
```
{
    "filters": {
        "AdvancedBloomFilter": {
            "threshold": 0.9,
            "blur": 20,
            "quality": 10,
            "bloomScale": 0.1
        },
        "AdjustmentFilter": {
            "gamma": 1.05
        }
    }
}
```
### `background`
The path to a background.json to display in this zone
```
{
    "background": "path/to/background.json"
}
```
### `theme`
The path to a theme.json to use for this zone
```
{
    "theme": "path/to/theme.json"
}
```

# Subzones
A zone can contain multiple zones inside of it. Subzones will inherit properties from their parent if a property is not defined.
### `name` (required)
Name of the zone. This is displayed on gates and in the top left of the screen.
```
{
    "name": "Starfruit Supernova Heartside"
}
```
### `description` (required)
Description of the zone. This is displayed on gates and in the top left of the screen.
```
{
    "description": "Anarchic - Expert Heartside [Raven]"
}
```
### `color` (required)
The color of the zone, displayed on gates and the top left of the screen. Colors should be in hex.
```
{
    "color": "#ff7aac"
}
```
### `music`
The path to the music file that should play in this zone. Music will be looped.
- Music is recommended to be 48000 hz
- Mp3s do not seamlessly loop due to the format of the file.
```
{
    "music": "path/to/music.ogg"
}
```
### `music_start`
Where to start the music in seconds. Having music start set to 10 will start playing the music at 10 seconds.
```
{
    "music_start": 10
}
```
### `textures`
A map of drednot textures to replace while in this zone.
```
{
    "textures": {
        "tiles_overworld.png": "./Textures/tiles_overworld.png",
        "ball.png": "./Textures/ball.png",
        "loot_sign.png": "./Textures/loot_sign.png"
    }
}
```
### `filters`
A map of filters to apply to this zone. You are given access to all of pixi-filters filters, and can change properties of them in their dictionary.
```
{
    "filters": {
        "AdvancedBloomFilter": {
            "threshold": 0.9,
            "blur": 20,
            "quality": 10,
            "bloomScale": 0.1
        },
        "AdjustmentFilter": {
            "gamma": 1.05
        }
    }
}
```
### `background`
The path to a background.json to display in this zone
```
{
    "background": "path/to/background.json"
}
```
### `theme`
The path to a theme.json to use for this zone
```
{
    "theme": "path/to/theme.json"
}
```