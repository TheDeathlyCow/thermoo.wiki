Thermoo provides four attributes related to temperature, two for each 'form' of temperature (heating/cooling). They are Minimum Temperature (`thermoo:generic.min_temperature`), Maximum Temperature (`thermoo:generic.max_temperature`), Frost Resistance (`thermoo:generic.frost_resistance`), and Heat Resistance (`thermoo:generic.heat_resistance`). 

## Minimum and Maximum

The minimum and maximum temperature attributes set the temperature bounds for a `TemperatureAware` entity, and control the result of `LivingEntity#thermoo$getMinTemperature` and `Living#thermoo$getMaxTemperature` respectively. More specifically, the value of the bound is 140 times the sum total value of the attribute (base + all modifiers). The reason why 140 was chosen specifically, was because 140 is the vanilla maximum value of the `TicksFrozen` data piece that is associated with powder snow, so you can think of these bounds as being some multiple of the maximum freezing of powder snow.

The base value for both of these attributes is `40.0`. However, you may wish to override these values for specific entities. This, unfortunately, has to be done with a mixin for the specific entity class you wish to override for.

## Resistances

The attributes of Frost- and Heat Resistance both control how temperature changes (applied with `TemperatureAware#thermoo$addTemperature`) are, as the name implies, resisted. Frost Resistance deals with *negative* changes in temperature, while Heat Resistance deals with *positive* changes in temperature. Frost and Heat Resistance control the return value of `TemperautreAware#thermoo$getColdResistance` and `TemperatureAware#thermoo$getHeatResistance`, respectively. Each point of these resistances corresponds, most of the time, to a 10% decrease in the change being applied. More about how resistance works can be found in the next section. 

## Examples

### Example: Overriding the Minimum Temperature of Players

```java
@Mixin(PlayerEntity.class)
public abstract class PlayerEntityMixin {

    @Inject(
            method = "createPlayerAttributes",
            at = @At("TAIL")
    )
    private static void overrideDefaultMinimumTemperatureValue(CallbackInfoReturnable<DefaultAttributeContainer.Builder> cir) {
        DefaultAttributeContainer.Builder attributeBuilder = cir.getReturnValue(); // get attribute builder
        attributeBuilder.add(ThermooAttributes.MIN_TEMPERATURE, 45.0d); // override the default value
    }
    
}
```

### Example: Get the Resistances of an Entity

```java
LivingEntity entity;

double coldResistance = entity.thermoo$getColdResistance(); // get cold (or frost) resistance
double heatResistance = entity.thermoo$getHeatResistance(); // get heat resistance
```

**Next:** [Temperature Changes](https://github.com/TheDeathlyCow/thermoo/wiki/Temperature-Changes-%28Mods%29)