# Introduction & Prerequisites 
Decor blocks use datamaps to specify  This is best used for Modpack developers who want to add lots of different decor items for their packs.

Before you ready the rest of this tutorial, you should have a basic understand of these things:
- Data packs and how to load them: https://minecraft.wiki/w/Data_pack
  - Guided tutorial: https://minecraft.wiki/w/Tutorial:Creating_a_data_pack
- Resource packs and how to load them: https://minecraft.wiki/w/Resource_pack
  - Guided tutorial: https://minecraft.wiki/w/Tutorial:Creating_a_resource_pack
- If you're making a ton of custom modifiers, a datagen system will make writing the json less tedious.

Cozy Cafe comes with some decor blocks by default, which can be found here: https://github.com/Chakyl/Cozy-Cafe/tree/main/src/main/resources/data/cozycafe/data_maps/block/cafe_decor.json. 
## Defining a menu item
Decor blocks are defined in the data map block file `cozy_cafe\data_maps\block\cafe_decor.json`. To add decor, you can add either the block or the tag to the list:

```json
{
  "values": {
    "minecraft:cake": {
      "decor_themes": ["bakery", "diner"],
      "modifiers": ["sweet_tooth"]
    },
    "#minecraft:candles": {
      "max_usages": 5,
      "decor_name": {
        "translate": "candles.cozycafe.candles"
      },
      "decor_themes": ["fancy", "bar"],
      "modifiers": ["romantic"],
      "dynamic_modifiers": [
        {
          "modifier_id": "candlelit"
          "modifier_name": {
            "translate": "theme.cozycafe.candlelit"
          },
          "tip": {
            "value": 20,
            "action": "add"
          }
        }
      ]
    }
  }
}
```
- `max_usages` - How many times this decor item will appears before it stops working. Defaults to 3. Keep this low to prevent decor spam!
- `decor_themes` - What theme this counts towards, if any.
- `modifiers` - Array of registered modifiers
- `decor_name` - Optional. This is mainly for tags, where you tell the player that all of "x item (in this case candles)" will count towards the max.
- `dynamic_modifiers` array of inline modifiers, in case you want a specific decor item to have modifiers no other block has.
