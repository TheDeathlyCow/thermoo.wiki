> [!WARNING]
> This page has been moved to https://thermoo.thedeathlycow.com/setup/

Thermoo can be installed on servers without also requiring clients to install Thermoo, however the temperature and wetness data pieces will still (attempt) to synchronize with clients in case you want to, for example, display these on the HUD in your mod. 

# Setup

[![](https://jitpack.io/v/TheDeathlyCow/thermoo.svg)](https://jitpack.io/#TheDeathlyCow/thermoo)

Add the repository to your `build.gradle`
```gradle
repositories {
    maven { url "https://jitpack.io/" }
    // Needed as Thermoo uses Cardinal Components 
    maven {
	name = "Ladysnake Mods"
	url = 'https://maven.ladysnake.org/releases'
    }
}
```

Add the dependency to your `build.gradle`
```gradle
dependencies {
    modImplementation "com.github.thedeathlycow:thermoo:VERSION"
}
```

Replace 'VERSION' with the version you want to use. For example, `v1.4`. See the available versions on [Jitpack](https://jitpack.io/#TheDeathlyCow/thermoo)

# Usage 

The following guides provide explanations and examples for using temperature in your own mod:

1. [Temperature Basics](https://github.com/TheDeathlyCow/thermoo/wiki/Temperature-Basics-(Mods))
2. [Temperature Attributes](https://github.com/TheDeathlyCow/thermoo/wiki/Temperature-Attributes-(Mods))
3. [Temperature Changes](https://github.com/TheDeathlyCow/thermoo/wiki/Temperature-Changes-(Mods))
4. [Soaking](https://github.com/TheDeathlyCow/thermoo/wiki/Soaking-(Mods))
5. [Environment Controller and Events](https://github.com/TheDeathlyCow/thermoo/wiki/Environment-Controller-and-Events-(Mods))
6. [Temperature Effects](https://github.com/TheDeathlyCow/thermoo/wiki/Temperature-Effects-(Mods-and-Datapacks))

## Extra APIs 

These are extra APIs, primarily meant to promote integration with other mods:

* [Temperature Unit API](./Temperature-Unit-API)
* [Seasons Integration API](./Seasons-Integration-API)
* [Status Bar Overlay API](./Status-Bar-Overlay-API)
* [Armor Materials API (Deprecated, 1.21.1 only)](./Armor-Materials-API)

# FAQ

## How does Powder Snow freezing work with Thermoo?

It doesn't. How to reconcile the (rather limited) vanilla temperature system added through Powder Snow is left to you to figure out for your own mod's needs. 

One solution is to simply disable Powder Snow freezing and convert all temperature changes to a Thermoo temperature change. Frostiful provides example code mixins for how to do this: https://github.com/TheDeathlyCow/frostiful/tree/0.5.3/src/main/java/com/github/thedeathlycow/frostiful/mixins/powder_snow_effects

