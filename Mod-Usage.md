Thermoo can be installed on servers without also requiring players to also install Thermoo, however its temperature and wetness datap will still (attempt) to synchronize with clients in case you want to, for example, display these on the HUD in your mod. 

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

Replace 'VERSION' with the version you want to use. See the available versions on [Jitpack](https://jitpack.io/#TheDeathlyCow/thermoo)


