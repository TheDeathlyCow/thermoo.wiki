Thermoo also provides the ability for mods to integrate with Seasons mods. Thermoo does not actually add any functionality around seasons - it just provides mods the ability to handle them if they want. In 1.20.1, [Fabric Seasons](https://modrinth.com/mod/fabric-seasons) is supported out of the box with just Thermoo installed. However, for newer versions, you must use [Thermoo Patches](https://github.com/TheDeathlyCow/thermoo-patches/) instead.

# Thermoo Seasons 

`ThermooSeasons` is a mod-agnostic enum provided by Thermoo to represent the four temperature seasons and the two tropical seasons. The temperate seasons are Spring, Summer, Autumn (or Fall), and Winter. The tropical seasons are wet and dry. 

# Season Events

* `GET_CURRENT_SEASON` - gets the current temperate season (autumn, spring, winter, summer) for the world, or empty if no season mod is available. Mods can use `ThermooSeasons.getCurrentSeason(World)` as a shorthand to invoke this event to query the current season.
* `GET_CURRENT_TROPICAL_SEASON` - gets the current *tropical* season (wet or dry) at the position in the world, or empty if either the queried position is not tropical, or if no tropical season mod is available. Mods can use `ThermooSeasons.getCurrentTropicalSeason(World, BlockPos)` as a shorthand to invoke this event to query the current season.