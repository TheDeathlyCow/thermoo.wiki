Thermoo can be installed on servers without also requiring clients to install Thermoo, however the temperature and wetness data pieces will still (attempt) to synchronize with clients in case you want to, for example, display these on the HUD in your mod. 

# Setup

[![](https://jitpack.io/v/TheDeathlyCow/thermoo.svg)](https://jitpack.io/#TheDeathlyCow/thermoo)

Add the repository to your `build.gradle`
```gradle
repositories {
    maven { url "https://jitpack.io/" }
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


