# How temperature works

Thermoo uses interface injection to allow all entities that extend `LivingEntity` to be "Temperature Aware". Things that are Temperature Aware will track a piece of (synced) data called `temperature` on each entity individually. Through the `TemperatureAware` interface, you can control the value of this data piece. Temperature is a bounded variable, it has both a minimum and maximum value that it may take. Temperature can never be set to a value outside of these bounds. 

# Displaying temperature

Thermoo provides no way of actually displaying temperature to the player, that is up to you and your design needs. If you want a starting point, however, [Frostiful](https://github.com/TheDeathlyCow/frostiful) provides a very good example.

## Examples

### Example: Setting the temperature of an entity

To set the temperature of a Living Entity, you simply must call `thermoo$setTemperature` on that entity. Note that you do not need to cast the entity to `TemperatureAware` first! 

```java
LivingEntity entity; // source this from somewhere

entity.thermoo$setTemperature(1000); // works without needing to cast to TemperatureAware
```

### Example: Getting the temperature of an entity

```java
LivingEntity entity; // source this from somewhere

int currentTemperature = entity.thermoo$getTemperature();
```

### Example: Getting the temperature bounds of an entity

```java
LivingEntity entity; // source this from somewhere

int minTemperature = entity.thermoo$getMinTemperature(); // Gets the minimum temperature - this value will be either zero or negative
int maxTemperature = entity.thermoo$getMaxTemperature(); // Gets the maximum temperature - this value will be either zero or positive
```

<br>
<br>

**Next:** [Temperature Attributes](https://github.com/TheDeathlyCow/thermoo/wiki/Temperature-Attributes-(Mods))