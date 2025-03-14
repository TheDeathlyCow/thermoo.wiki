> [!WARNING]
> This page has been moved to https://thermoo.thedeathlycow.com/datapacks/tags

# Entity type tags 

Thermoo comes with a number of important entity type tags that control which entities can be affected by temperature. Thermoo will only define the names of the tags and how they are used - it will not populate them with any entity types. You will have to decide which entity types these tags are applicable to yourself. The tags are as follows:

* `#thermoo:cold_immune`: Entities belonging to this tag cannot be frozen
* `#thermoo:heat_immune`: Entities belonging to this tag cannot be heated
* `#thermoo:benefits_from_cold`: Entities belonging to this tag benefit from the effects of freezing. If the type is also included in `#thermoo:cold_immune`, this tag will override their cold immunity and ensure that they are actually capable of freezing. 
* `#thermoo:benefits_from_heat`: Entities belonging to this tag benefit from the effects of heating. If the type is also included in `#thermoo:heat_immune`, this tag will override their cold immunity and ensure that they are actually capable of heating. 

# Conventional consumable item tags 

These are custom conventional tags in Thermoo. They provide no functionality in Thermoo as-is, they are just meant to provide a standardized way of handling consumable item tags.

* `#thermoo:consumable/cooling`: foods that are cold 
* `#thermoo:consumable/warming`: foods that are warm

➡️ **Next:** [Custom Loot Conditions](https://github.com/TheDeathlyCow/thermoo/wiki/Custom-Loot-Conditions)