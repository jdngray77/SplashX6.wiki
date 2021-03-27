Worlds are randomly generated using commonly used techniques, following this routine:

![Capture d’écran 2021-03-27 à 1 43 26 PM](https://user-images.githubusercontent.com/50697488/112722587-7163bb00-8f02-11eb-8fda-efeb1b89a403.png)


## Base

To begin with, we generate a simple base using the first of a few perlin noise generators. The height of this noise is used with `World.CONTINENTAL_THRESHOLD` to create continents an oceans, where areas above the threshold are continents, and below is water.

For tiles that we know are on land, we now pick a base tile according to the biome it's it using a second perlin generator, and assigning different ranges to different biomes.

This concludes the base world data. There is currently no way to specify biome rules in data files, but that is planned.

## Base interpolation
We now have our basic map base, but it's quite blocky. To make it look nicer, we blend tiles together using a few rules. 

### Blending rules

1. If any given quadrant is surrounded on both opposing sides with the same tile, then that quadrant it set to the same as the surrounding tile quadrants.

Before :

![Capture d’écran 2021-03-26 à 6 03 22 PM](https://user-images.githubusercontent.com/50697488/112722503-e2ef3980-8f01-11eb-8f0e-70cd206e5a3c.png)

After :

![Capture d’écran 2021-03-26 à 6 03 18 PM](https://user-images.githubusercontent.com/50697488/112722501-e1be0c80-8f01-11eb-99a6-9dfc5091cf12.png)

# Implementing soon

## Height
Hills, mountains and volcanoes

## Misc
Wonders, forests, and any other misc world items.

## Resources

## Population
And finally we can generate barbarians, civilisations, tribes and city states.




> pro tip : You can toggle between base tiles and interpolated toggled by pressing `F6`, effectively disabling tile blending.