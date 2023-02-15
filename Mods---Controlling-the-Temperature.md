# Basics of Temperature

Thermoo uses interface injection to allow all entities that extend `LivingEntity` to be "Temperature Aware". Things that are Temperature Aware will track a piece of (synced) data called temperature on each entity individually. Through the `TemperatureAware` interface, you can control the value of this data piece. Temperature is a bounded variable, it has both a minimum and maximum value that it may take. Temperature can never be set to a value outside of these bounds. 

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

# Temperature Attributes

Thermoo provides four attributes related to temperature, two for each 'form' of temperature (heating/cooling). They are Minimum Temperature (`thermoo:generic.min_temperature`), Maximum Temperature (`thermoo:generic.max_temperature`), Frost Resistance (`thermoo:generic.frost_resistance`), and Heat Resistance (`thermoo:generic.heat_resistance`). 

The minimum and maximum temperature attributes set the temperature bounds for a `TemperatureAware` entity, and control the result of `LivingEntity#thermoo$getMinTemperature` and `Living#thermoo$getMaxTemperature` respectively. More specifically, the value of the bound is 140 times the sum total value of the attribute (base + all modifiers). The reason why 140 was chosen specifically, was because 140 is the vanilla maximum value of the `TicksFrozen` data piece that is associated with powder snow, so you can think of these bounds as being some multiple of the maximum freezing of powder snow.

The base value for both of these attributes is `40.0`. However, you may wish to override these values for specific entities. This, unfortunately, has to be done with a mixin for the specific entity class you wish to override for.

## Examples

### Example: Overriding the Min Temperature of Players

```java
@Mixin(PlayerEntity.class)
public abstract class PlayerEntityMixin {

    @Inject(
            method = "createPlayerAttributes",
            at = @At("TAIL")
    )
    private static void overrideDefaultMinimumTemperatureValue(CallbackInfoReturnable<DefaultAttributeContainer.Builder> cir) {
        DefaultAttributeContainer.Builder attributeBuilder = cir.getReturnValue();
        attributeBuilder.add(ThermooAttributes.MIN_TEMPERATURE, 45.0d);
    }
    
}
```