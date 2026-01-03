# Backgrounds:
### `width` (required)
The width of your background in pixels
```
{
    "width": 320
}
```
### `height` (required)
The height of your background in pixels
```
{
    "width": 180
}
```
### `isPixelArt`
Is this background a pixel art background? Pixel art backgrounds will disable texture interpolation, making sure that the pixels themselves stay sharp.
```
{
    "isPixelArt": true
}
```
### `sprites`:
A list of sprites of this background. Sprites at the top are rendered above sprites at the bottom.
```
{
    "sprites": [
        {
            "path": "biiiig_planet.png",
            "x": -25,
            "y": 0,
            "boby": 4,
            "bobt": 30,
            "bobo": 2.3
        },
        {
            "animated": {
                "sprites": [
                    "star8fps00.png",
                    "star8fps01.png",
                    "star8fps02.png",
                    "star8fps03.png",
                    "star8fps04.png",
                    "star8fps05.png"
                ],
                "fps": 8
            },
            "x": 5,
            "y": -20
        },
        {
            "path": "smal.png",
            "x": -30,
            "boby": 3,
            "bobt": 10
        },
        {
            "path": "planet.png",
            "x": -10,
            "boby": 2,
            "bobt": 5,
            "bobo": 1.04
        },
        {
            "animated": {
                "spritesheet": {
                    "image": "./EHSBlackHole.png",
                    "json": "./EHSBlackHole.json",
                    "animation_name": "EHSBlackHole"
                },
                "fps": 24
            },
            "x": 160,
            "y": 90
        }
    ]
}
```
> Example from the Starfruit Supernova Heartside background in the Strawberry Jam mod

# Background sprites
Background sprites are the main images of your background. They can be static images, or animated.
### `path`
Specifying a `path` will tell interstellar to load this as a static image. Do not specify both `path` and `animated`.
```
{
    "path": "sprite.png"
}
```
### `animated`
Animated sprite data, which can be loaded from a spritesheet or a list of images. See `AnimatedSprite` at the bottom of this wiki.
### `x`
The x position of this sprite. The top left of the screen is (0, 0)
```
{
    "x": 0
}
```
### `y`
The y position of this sprite. Positive Y is up.
```
{
    "y": 0
}
```
### `tile`
Is this sprite tiling? Available options:
| tile | description                       |
| ---- | --------------------------------- |
| `x`  | Tiles horizontally                |
| `y`  | Tiles vertically                  |
| `xy` | Tiles horizontally and vertically |

Currently, tiling animated sprites are not supported.
```
{
    "tile": "x"
}
```
### `px`
Horizontal parallax multiplier. Parallax is calculated by `player_position * px`. 1 world tile is 8 units of `player_position`.
```
{
    "px": 0.05
}
```
### `py`
Vertical parallax multiplier. Parallax is calculated by `player_position * px`. 1 world tile is 8 units of `player_position`.
```
{
    "py": 0.05
}
```
### `mt`
How many seconds between each move tick
```
{
    "mt": 1
}
```
### `mx`
How many pixels to move horizontally every time a movement tick is called
```
{
    "mx": 1
}
```
### `my`
How many pixels to move vertically every time a movement tick is called
```
{
    "my": 1
}
```
### `bobx`
The horizontal amount to bob (moving smoothly up and down, in a sine wave)
```
{
    "bobx": 10
}
```
### `boby`
The vertical amount to bob (moving smoothly up and down, in a sine wave)
```
{
    "boby": 10
}
```
### `bobt`
How long between bobs. Bobs are calculated using `Math.sin(time * TWOPI * bobt + bobo);` where time is in seconds
```
{
    "bobt": 5
}
```
### `bobo` 
Offset of the bob. Bobs are calculated using `Math.sin(time * TWOPI * bobt + bobo);` where time is in seconds
```
{
    "bobo": 2.4
}
```
# Animated Sprites
To make your sprite animated, you have two options. You can load the frames of the animation from multiple PNGs, or use a spritesheet.
### `sprites`
This is for loading a animated sprite with just frames. Specify a list of paths of the frames to your animation
```
{
    "sprites": [
        "star8fps00.png",
        "star8fps01.png",
        "star8fps02.png",
        "star8fps03.png",
        "star8fps04.png",
        "star8fps05.png"
    ]
}
```
### `spritesheet`
This is for loading a animated sprite using spritesheets. See [pixijs's documentation](https://pixijs.com/7.x/guides/components/sprite-sheets) on how to create these. Spritesheets consists of three parts: `image` (path to the spritesheet), `json` (path to the spritesheet data), `animation_name` (name of the animation you gave in the json)
```
{
    "spritesheet": {
        "image": "./EHSBlackHole.png",
        "json": "./EHSBlackHole.json",
        "animation_name": "EHSBlackHole"
    }
}
```
### `fps`
What fps to play your animation at
```
{
    "fps": 8
}
```