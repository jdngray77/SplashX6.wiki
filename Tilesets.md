`com.shinkson47.splashx6.tiles`

Splash X6 uses tilesets from [FreeCiv](www.freeciv.org). They can be found [in the project](https://github.com/Pheonix-org/SplashX6/tree/dev/rendering/rsc/tilesets)

Tile sets are composed of two files:
* `*.tileset` - The tile set's data. This is the file which is loaded.
* `*.png` - The tile sheet image containing all tiles for this tile set. This file is linked to inside the the `*.tileset` data file.

The tile data files are based on PList XML files, containing two dictionaries:

## `data` dictionary
The data dictionary contains data about the entire data set. The keys are as follows:

| Key           | Value Type |                                                   Use                                                   |
|---------------|------------|:-------------------------------------------------------------------------------------------------------:|
| set_name      | string     |        User friendly display name. Note that this name is NOT used to reference to this tileset.        |
| tile_sheet    | string     | Tileset resource identifier. identifies the name of tile sheet PNG, and is used to reference tiles in this set. |
| tile_type     | string     |           Defines the behaviour of these tiles in-game. See `tiles.TileType` for valid values.          |
| tile_width    | int        |    Specifies the width, in pixels, of the tiles in the tile sheet image. Used when slicing the sheet.   |
| tile_height   | int        |   Specifies the height, in pixels, of the tiles in the tile sheet image. Used when slicing the sheet.   |
| sheet_columns | int        |  Number of columns in the linked tile sheet image. Used for calculation and parity when slicing sheet.  |

## `tiles` dictionary
The tiles dictionary contains resource identifier strings for each tile within the tile sheet.

#### Key
Tile key's are equal to their `x,y` (row, column) position in the tile sheet, and specifies a resource identification string that can be used to reference that tile in-game.

When loading a tile at tile set import, X6 looks up the tile's x,y position in this dictionary to find it's resource name. This dynamic lookup permits keys to be in any order.

#### Value
Values in the `tiles` dictionary are known as the `resource identifier` of the *tile*. There are a few different formats for this identifier, depending on the type of tile in the sheet.

* Regular tiles

Four sections separated by an underscore, where each section is the name of another tileset's resource identifier. This identifies what is being displayed within each of the four quadrants of the tile (north, east, south, west), and is used to determine what tiles can be placed next to that one. 

The format is `north_east_south_west`

For example,
let a = resource identifier for a water tileset,
let b = resource identifier for a grass tileset.

Tile 0,0 on tileset a is pure water, that is to say it has water on all four quadrants of the tile. It's resource identifier would be `a_a_a_a`.

![aaaa](https://user-images.githubusercontent.com/50697488/112461974-6ec56200-8d58-11eb-8868-459fc77bfcaf.png)

Tile 0,1 on tileset a is similar to 0,0, but the north quadrant is grass. It's resource identifier would be `b_a_a_a`.

![baaa](https://user-images.githubusercontent.com/50697488/112461972-6e2ccb80-8d58-11eb-9126-20965d8b7e3b.png)


#### Referencing a tile
To reference a tile within the game, a fully qualified tile identifier is required. A fully qualified identifier contains the identifier of the sheet before the identifier of a tile, separated by a period.

For example, the map would store the example above as `a.b_a_a_a`.

This fully qualified naming scheme applies for all tile name formats.

* Cities

Cities are similar, however they contain different data. 

The first section stores the name of the civilisation that the city belongs to. 

Second is the city size (Representing population / size of growth - not tile size. i.e population size 8) from which this tile will be used. When a city grows, it will pick the tile equal to or below the cities size. For example;

Given tiles for population of 8, 16, 32 and 64, a city of size 15 will use the size 8 tile. Once it reaches 16 it will being using the size 16 tile.

The binary last segment identifies city tiles with and without a defensive wall built. Every city should have a walled tile, but X6 will default the no-wall tile if it isn't available.

i.e

`america_16_wall` = america, from the population of 16, has defensive wall

![wall](https://user-images.githubusercontent.com/50697488/112461558-f199ed00-8d57-11eb-8886-c53f921c4a48.png)


`america_16` = america, from the population of 16

![no wall](https://user-images.githubusercontent.com/50697488/112461556-f1015680-8d57-11eb-9346-c522b597bd15.png)

`america_8` = america, from the population of 8

![8](https://user-images.githubusercontent.com/50697488/112461713-2148f500-8d58-11eb-8585-e9da261cf3f7.png)
