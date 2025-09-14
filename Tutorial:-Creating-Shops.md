# Introduction & Prerequisites 
Society Trading is purely data-driven, and each shop is created with Json files! This is best used for Modpack developers who want to add Shops or unique traders for their packs.

Before you ready the rest of this tutorial, you should have a basic understand of these things:
- Data packs and how to load them: https://minecraft.wiki/w/Data_pack
  - Guided tutorial: https://minecraft.wiki/w/Tutorial:Creating_a_data_pack
- Resource packs and how to load them: https://minecraft.wiki/w/Resource_pack
  - Guided tutorial: https://minecraft.wiki/w/Tutorial:Creating_a_resource_pack
- If you're making a ton of custom shops, a datagen system will make writing the json less tedious.

In the following example, we will be making a "Blacksmith" shop.

# Defining the Shop
<img width="665" height="410" alt="blacksmith shop screen" src="https://github.com/user-attachments/assets/9dd13477-db8a-4137-88cd-827c9871973b" />

Before anything else, you must define the shop and its trades in the directory `society_trading\shops`. In this example we will be making a blacksmith shop, so the file should be named `blacksmith.json`.

Inside of `blacksmith.json`, add the following:

```
{
  "shop_id": "blacksmith",
  "name": "shop.society_trading.blacksmith",
  "texture": "minecraft:textures/block/smithing_table_side",
  "villager_profession": "toolsmith",
  "entity": "minecraft:cow",
  "block": "#yourtag:opens_blacksmith",
  "stage_required": "blacksmith_unlocked",
  "seasons_required": ["late_spring", "late_summer", "late_autumn", "late_winter"],
  "trades": [
    {
      "offer": {
        "item": "minecraft:coal",
        "count": 1
      },
      "request": {
        "item": "minecraft:emerald",
        "count": 1
      },
      "trade_id": "blacksmith_coal_for_emerald"
    },
    {
      "offer": {
        "item": "minecraft:copper_ingot",
        "count": 1
      },
      "request": {
        "item": "numismatics:sprocket",
        "count": 1
      },
      "numismatics_cost": 16,
      "trade_id": "blacksmith_copper_ingot_for_sprocket"
    },
    {
      "offer": {
        "item": "minecraft:iron_ingot",
        "count": 1
      },
      "request": {
        "item": "numismatics:cog",
        "count": 1
      },
      "numismatics_cost": 64,
      "trade_id": "blacksmith_iron_ingot_for_cog"
    },
    {
      "offer": {
        "item": "minecraft:gold_ingot",
        "count": 1
      },
      "request": {
        "item": "numismatics:cog",
        "count": 4
      },
      "seasons_required": ["late_winter"],
      "numismatics_cost": 256,
      "trade_id": "blacksmith_gold_ingot_for_cog"
    },
    {
      "offer": {
        "item": "minecraft:redstone",
        "count": 1
      },
      "request": {
        "item": "numismatics:sprocket",
        "count": 1
      },
      "stage_required": "blacksmith_redstone",
      "numismatics_cost": 16,
      "trade_id": "blacksmith_redstone_for_sprocket"
    },
    {
      "offer": {
        "item": "minecraft:netherite_upgrade_smithing_template",
        "count": 1
      },
      "request": {
        "item": "numismatics:sun",
        "count": 22
      },
      "second_request": {
        "item": "minecraft:diamond",
        "count": 9
      },
      "numismatics_cost": 99112,
      "trade_id": "blacksmith_netherite_upgrade_smithing_template_for_sun_diamond"
    }
  ]
}


```

- `shop_id` - ID of the shop. This should match the file name and follow the same conventions as Minecraft IDs.
- `name` - Shop name Component. It's best to use a translation key instead of just a string so others can make translations.
- `color` - Hex code for the primary Slime color. This is used in a few places such as Slime Hearts to reduce the amount of textures needed to be created.
- `texture` - The texture path that is shown on the left hand side of the shop
- `hat` - Item rendered as a "hat" aka on top of the Slime (by default) that is passed to the Largo.
- *`hat_scale` - Scale applied to the hat when it is being rendered. This and the below `hat` options allow adjusting of positioning. (Default: 1)
- *`hat_x_offset` - X offset applied to the hat. (Default: 0)
- *`hat_y_offset` - Y offset applied to the hat. (Default: -1.0)
- *`hat_z_offset` - Z offset applied to the hat. (Default: -0.05)
- `diet` - Component of the foods Slimes eat for players using JEI and Jade (See image). Be as vague or mysterious as you'd like. Like the `name` field, use a translation key!
  - ![image](https://github.com/user-attachments/assets/9b7d52d8-5a27-48f3-98dc-d04a885b8103)
- *`foods` - Array of `item` or `tag`s that set which foods the Slime will eat or target.
- *`favorite_food` - The food item that will make the Slime produce double Plorts when eaten. This food should be included in `foods`!
- *`entities` - Array of entities that Slime will target, attack, and eat.
- *`favorite_entity` - The entity that will make the Slime produce double Plorts when eaten. This entity should be included in `entities`!
- *`hostile_to_entities` - Array of entities that Slime will target, attack, **but not eat**. When a Slime is targeting one of these entities, it will store that entity's UUID in its nbt as `TargetEntity`. When not targeting, it will be set to `""`.
- *`traits` - Array of Traits in lowecase. A list of currently implemented traits can be found [here](https://github.com/Chakyl/splendid-slimes/wiki/Slime-Traits#currently-implemented).
- *`innate_effects` - Array of effects that will be infinitely given to the Slime. Does not accept a `duration`.
- *`emit_effect_particle` - Particle used when a Slime performs negative/positive effects
- *`positive_emit_effects` - Array of effects that will be emitted in a radius around the Slime when its happiness is high
- *`negative_emit_effects` - Array of effects that will be emitted in a radius around the Slime when its happiness is low
- *`positiveCommands` List of commands that will be executed as the Slime when its happiness is high
- *`negativeCommands` List of commands that will be executed as the Slime when its happiness is low
- *`attackCommands` List of commands that will be executed every 30 seconds when it is targeting a `hostile_to_entities` entity.

*This property is optional

## Lang
A resource pack with a lang file is necessary for communicating information to the player. 
If you're using a translation key for the `name` you'll need to specify those as well:
```
{
  "shop.society_trading.blacksmith": "Blacksmith"
}
```