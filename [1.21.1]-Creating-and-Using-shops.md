# Introduction & Prerequisites 
Society Trading is purely data-driven, and each shop is created with Json files! This is best used for Modpack developers who want to add Shops or unique traders for their packs.

Before you ready the rest of this tutorial, you should have a basic understand of these things:
- Data packs and how to load them: https://minecraft.wiki/w/Data_pack
  - Guided tutorial: https://minecraft.wiki/w/Tutorial:Creating_a_data_pack
- Resource packs and how to load them: https://minecraft.wiki/w/Resource_pack
  - Guided tutorial: https://minecraft.wiki/w/Tutorial:Creating_a_resource_pack
- If you're making a ton of custom shops, a datagen system will make writing the json less tedious.

# Defining a Shop Selector
<img width="553" height="511" alt="image" src="https://github.com/user-attachments/assets/a7d246d8-b2b2-4409-bc44-2711e9a5c8fa" />

The shop selector screen is a list of all the available shops a player can trade from. Shops can be hidden from this screen or locked by a condition in the shop definitions you will learn to create below.

The blocks that can open this screen on right click are defined using the tag `#society_trading:opens_shop_selector`. If no blocks are defined in this tag, this screen will not be available to the player.

# Defining the Shop

In the following example, we will be making a "Blacksmith" shop.

<img width="665" height="410" alt="blacksmith shop screen" src="https://github.com/user-attachments/assets/9dd13477-db8a-4137-88cd-827c9871973b" />

## Shop definition

Before anything else, you must define the shop and its trades in the directory `society_trading\shops`. In this example we will be making a blacksmith shop, so the file should be named `blacksmith.json`.

Inside of `blacksmith.json`, add the following:

```
{
  "shop_id": "blacksmith",
  "name": "shop.society_trading.blacksmith",
  "display_type": "default",
  "texture": "minecraft:textures/block/smithing_table_side",
  "villager_profession": "toolsmith",
  "entity": "minecraft:cow",
  "entity_data": "Variant:0",
  "block_tag": "yourtag:opens_blacksmith",
  "hidden_from_selector": true,
  "selector_weight": -20,
  "stage_required": "blacksmith_unlocked",
  "seasons_required": ["late_spring", "late_summer", "late_autumn", "late_winter"],
  "trades": [],
  "random_sets ": []
}

```
- `shop_id` - ID of the shop. **This should match the file name and follow the same conventions as Minecraft IDs.**
- `name` - Shop name Component. It's best to use a translation key instead of just a string so others can make translations.
- `display_type` (`thin`, `image`, or `default`) - Display variant of shop screen. When set to `image`, the shop will support trades with an `image` set. View these [here](https://github.com/Chakyl/society-trading/wiki/Display-Types).
- `texture` - The texture path that is shown on the left hand side of the shop
- *`villager_profession` - Villager profession that opens this shop when a player interacts with it. Overrides the villager's default interaction.
- *`entity` - Entity that will open the Shop when a player right clicks it. Overrides the entities' default interaction.
- *`entity_data` - String of nbt data that must exist on the passed `entity`.
- *`block_tag` - Block tag that will open the Shop when a player right clicks a block that has it. Overrides the block's default interaction.
- *`hidden_from_selector` - Whether the shop will be hidden from the Shop Selector or not
- *`selector_weight` - The position of the shop on the Shop Selector list relative to all other weights (Lower weights have priority). Defaults to 1.
- *`stage_required` - **Requires KubeJs installed:** the stage the player must have to show the shop in the shop list (using `/kjs stages add <player> stage_name`
- *`seasons_required` - **Requires Serene Seasons installed:** the sub-seasons the shop will appear in the shop list
- *`stage_override` - **Requires KubeJs installed:** all other checks (stage, season) will be bypassed if a player has this stage.
- `trades` - Array of trades. See below section for more details
- *`random_sets` - Array of randomly rolled trade sets. See below section for more details
*This property is optional

## Trades

The trades list defines what the player can buy or trade for in the shop. Like shops in the shop list, trades can be restricted based on KubeJs stages or Serene Seasons seasons. This example has fields for [Create Numismatics](https://www.curseforge.com/minecraft/mc-mods/numismatics) currency, but those fields are not required and that mod does not need to be installed to use Society Trading.

```
{
  ...shop data from above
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
      "image": "kubejs:textures/image_shop/home", 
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
- `offer` - Item that the shop will give to the player
  - `item` - Item id
  -  `count`- Item count
  - *`nbt` - Item NBT
- `request` - Item that the player will give to the shop
  - `item` - Item id
  -  `count`- Item count
  - *`nbt` - Item NBT
- *`second_request` - Same field as above but 
- `texture` - The texture path that is shown on the left hand side of the shop
- *`villager_profession` - Villager profession that opens this shop when a player interacts with it. Overrides the villager's default interaction.
- *`entity` - Entity that will open the Shop when a player right clicks it. Overrides the entitie's default interaction.
- *`image` - Resource location of an image displayed when the `display_type` of a shop is set to image. This uses a a 14:11 aspect ratio (140x110 pixels to be exact) 
- *`numismatics_cost` - **Requires Create Numismatics/Numismatics Utils installed:** Amount that will be subtracted from a player's Create Numismatics 
balance. This trade should have a numismatic coin in its request in case the player has currency in hand.
- *`stage_required` - **Requires KubeJs installed:** the stage the player must have to show the shop in the trade list (using `/kjs stages add <player> stage_name`
- *`seasons_required` - **Requires Serene Seasons installed:** the sub-seasons the shop will appear in the trade list
- *`stage_override` - **Requires KubeJs installed:** all other checks (stage, season) will be bypassed if a player has this stage.
- `trade_id` - ID of the trade. Currently not implemented but will become relevant in future updates.

*This property is optional


<details>
  <summary>All together, the blacksmith.json should look like this (click to show)</summary>
  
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
  
</details>

## Random Sets (Optional)
Random sets are lists of trades that are rolled depending on a `random_style`. You can pass any number of them to `random_sets`. They always appear before the static `trades`.

```
{
  "shop_id": "blacksmith",
  ...
  "trades": [...],
  "random_sets": [
    {
      "random_style": "per_day",
      "rolled_count": 1,
      "trades": [
        {
          "offer": {
            "item": "minecraft:emerald",
            "count": 1
          },
          "request": {
            "item": "minecraft:cobblestone",
            "count": 1
          }
        },
        {
          "offer": {
            "item": "minecraft:emerald",
            "count": 1
          },
          "request": {
            "item": "minecraft:sand",
            "count": 1
          }
        },
        {
          "offer": {
            "item": "minecraft:emerald",
            "count": 1
          },
          "request": {
            "item": "minecraft:moss_block",
            "count": 1
          }
        }
      ]
    },
    {
      "seasons_required": ["late_spring", "late_summer", "late_autumn", "late_winter"],
      "stage_required": "yeet",
      "random_style": "per_player",
      "rolled_count": 2,
      "trades": [
        {
          "offer": {
            "item": "minecraft:emerald",
            "count": 1
          },
          "request": {
            "item": "minecraft:bread",
            "count": 1
          }
        },
        {
          "offer": {
            "item": "minecraft:emerald",
            "count": 1
          },
          "request": {
            "item": "minecraft:potato",
            "count": 1
          }
        },
        {
          "offer": {
            "item": "minecraft:emerald",
            "count": 1
          },
          "request": {
            "item": "minecraft:beetroot",
            "count": 1
          }
        }
      ]
    }
  ]
}
```
- `rolled_count` - Amount of trades that will be shown from the set. **This shouldn't exceed the amount of trades there are!**
- *`random_style`  How the randomization is seeded. Possible values:
  - `"per_day"` - Randomized every Minecraft day (starting at 6am). This means every world will have the same random rolls.
  - `"per_player"` - Randomized per player and cannot be re-rolled.
  - `"per_entity"` - Randomized based on the `entity`'s uuid that opens the shop screen (e.g, Wandering Traders)
  - `"default"` - Randomized every time the shop opens. Best used when shop access is very limited (so players can't just exit -> re-open to get what they want)
- *`stage_required` - **Requires KubeJs installed:** the stage the player must have to show the set in the trade list (using `/kjs stages add <player> stage_name`
- *`seasons_required` - **Requires Serene Seasons installed:** the sub-seasons the set will appear in the trade list
- *`stage_override` - **Requires KubeJs installed:** all other checks (stage, season) will be bypassed if a player has this stage.
- `trades` - Array of trades. See above section for more details

## Custom Selector definition

Custom Selectors can be registered like shops in the `society_trading\selectors` directory. They can be opened via the `openselector` command. In this example, this selector can be opened using `/openselector @p fun`

Inside of `fun.json`, add the following:

```
{
  "selector_id": "fun",
  "name": "Fun Selector!",
  "shop_ids": ["banker", "building_shop"]
}

```
- `selector_id` - ID of the selector. **This should match the file name and follow the same conventions as Minecraft IDs.**
- `name` - Selector name Component. It's best to use a translation key instead of just a string so others can make translations.
- `shop_ids` - array of registered `shop_ids`

## Lang
A resource pack with a lang file is necessary for communicating information to the player. 
If you're using a translation key for the `name` you'll need to specify those as well:
```
{
  "shop.society_trading.blacksmith": "Blacksmith"
}
```