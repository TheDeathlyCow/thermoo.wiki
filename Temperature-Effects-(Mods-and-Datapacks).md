Temperature effects are data-driven ways of adding effects to temperature under certain conditions. Some examples include damage, status effects, and attribute modifiers. They are used by both mods and datapacks. For mods, you should place your files in `src/main/resources/data/[modid]/thermoo/temperature_effects` and for datapacks, they should instead be placed in `[world]/datapacks/your_datapack/data/[namespace]/thermoo/temperature_effects`.

# JSON format

Temperature effects come in the following JSON format:

* `type`: Resource location/Identifier of the type (see below). By default, Thermoo allows for `thermoo:empty`, `thermoo:status_effect`, `thermoo:scaling_attribute_modifier`, and `thermoo:freeze_damage_legacy`
* `entity`: A [datapack predicate](https://minecraft.fandom.com/wiki/Predicate). OPTIONAL: If not specified, treated as always evaluating to `true`. 
* `entity_type`: Resource location/Identifier of an entity type, for example `minecraft:player` or `frostiful:frostologer`. Only ticks the effect for that entity type. Is generally more efficient than using a predicate, as the effect won't be ticked at all for other types. OPTIONAL: Defaults to `null`, which ticks the effect for all entity types.
* `temperature_scale_range`: An int provider that specifies at what temperature *scales* the effect should apply on. Note that the scale is a percentage from 0-1, not their actual temperature value. OPTIONAL: will accept any temperature scale if not specified
* `config`: A JSON compound. Its form is dependent on the value of `type`

# Temperature Effect Types

## Empty

The empty temperature effect, as the name implies, does nothing. It is primarily useful for overriding/deleting temperature effects from higher-priority mods or datapacks.

### Config JSON format

If the `type` is `thermoo:empty`, the `config` can be left as an empty object. Note that it must still be specified!

## Status Effect

The status effect temperature effect applies the specified status effect(s) (aka potion effects) to the affected entity when they match the predicate

### Config JSON format
If the type is `thermoo:status_effect`, the `config` has the following format:

* `effects`: A list of effects, which have the following format:
    - `type`: A resource location/identifier of the status effect type. For example, `minecraft:speed` 
    - `duration`: The time (in ticks) the status effect will be applied for. OPTIONAL: defaults to 20 if not specified
    - `amplifier`: The amplifier of the status effect

## Scaling Attribute Modifier

The scaling attribute modifier applies an attribute modifier that scales with the entity's temperature

### Config JSON format

If the type is `thermoo:scaling_attribute_modifier`, the `config` has the following format:

* `scale`: Float, the multiplier of the strength of the modifier against the temperature scale of the entity. OPTIONAL: defaults to 1 if not specified
* `attribute_type`: Resource Location/Identifier of the attribute type to apply the modifier to
* `modifier_uuid`: The string UUID of the modifier
* `name`: The name of the modifier. OPTIONAL: defaults to the empty string if not specified
* `operation`: Enum. How to apply the modifier. Must be one of `ADDITION`, `MULTIPLY_BASE`, or `MULTIPLY_TOTAL`. 

## Damage

Applies damage to the entity in regular intervals, or "pulses". 

### Config JSON format

If the type is `thermoo:damage`, the `config` has the following format:

* `amount`: Integer, the amount of damage to apply on each pulse
* `damage_interval`: Integer, the number of ticks between each damage pulse
* `damage_type`: String Resource Location/Identifier, the damage type to apply to the entity.

## Freeze Damage Legacy

The freeze damage legacy affect will apply freeze damage every few ticks to entities when they match the predicate. This is called "legacy" because in 1.19.4, the way damage is applied is changed to be data-driven. This effect hard codes freeze damage rather than allowing for arbitrary damage types. This effect is deprecated in 1.19.4+, but is kept for posterity. 

### Config JSON format

If the type is `thermoo:freeze_damage_legacy`, the `config` has the following format:

* `amount`: The amount of freeze damage to apply
* `damage_interval`: The number of ticks between pulses of damage

## Sequence 

A meta-temperature effect that can be used to apply several other child effects in sequence. The child effects will only apply if the parent effect can be applied as well. This is useful when you have many different effects that should apply under the same conditions. 

Note: For child effects, there is not much additional performance gain from the `entity_type` field - but it will still function identically. 

### Config JSON format

If the type is `thermoo:sequence`, the `config` has the following format:

* `children`: An inline list of other temperature effects. 

# Defining Custom effects (Mods only!)

You can easily define your own custom temperature effects by extending the class `TemperatureEffect` and then registering an instance into the custom registry `ThermooRegistries.TEMPERATURE_EFFECTS`. You can also reuse some temperature effects such as the `LegacyDamageTemperatureEffect` if you wish to create variants of it for other forms of damage (e.g. burn damage). Scorchful does this to create sound temperature effect, which you can see [here](https://github.com/TheDeathlyCow/scorchful/blob/main/src/main/java/com/github/thedeathlycow/scorchful/temperature/SoundTemperatureEffect.java)

# Examples

The best examples of how to use these effects can be found in [Frostiful](https://github.com/TheDeathlyCow/frostiful/tree/main/src/main/resources/data/frostiful/thermoo/temperature_effects) and [Scorchful](https://github.com/TheDeathlyCow/scorchful/tree/main/src/main/resources/data/scorchful/thermoo/temperature_effects)

➡️ **Next**: [Item Attribute Modifiers](./Item-Attribute-Modifiers)