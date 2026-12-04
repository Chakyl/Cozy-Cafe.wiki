# Introduction & Prerequisites 
Cozy Cafe is data-driven, and each menu item can be customized with Json files! This is best used for Modpack developers who want to add lots of different menu items for their packs.

Before you ready the rest of this tutorial, you should have a basic understand of these things:
- Data packs and how to load them: https://minecraft.wiki/w/Data_pack
  - Guided tutorial: https://minecraft.wiki/w/Tutorial:Creating_a_data_pack
- Resource packs and how to load them: https://minecraft.wiki/w/Resource_pack
  - Guided tutorial: https://minecraft.wiki/w/Tutorial:Creating_a_resource_pack
- If you're making a ton of custom menu items, a datagen system will make writing the json less tedious.

Cozy Cafe comes with some mod support by default, which can be found here: https://github.com/Chakyl/Cozy-Cafe/tree/main/src/main/resources/data/cozycafe/menu. This is also a good place to find examples!
## Defining a menu item
Before anything else, you must define the menu item in the directory `cozycafe\menu`. 

Inside of `yourfooditem.json`, add the following:
```json
{
  "item": "yourmod:yourfooditem",
  "item_render": "yourmod:otheritem",
  "block_render": "yourmod:otherblock",
  "category": "main",
  "mult_attribute": "shippingbin:crop_sell_multiplier",
  "price": 1,
  "bowl_food": false,
  "bottle_drink": false,
  "bowl": "yourmod:yourfooditem",
  "bottle": "yourmod:yourfooditem",
  "flavors": ["vegan", "hot", "light"],
  "themes": ["casual"]
}
```
- `item` - Id of the menu item
- `item_render` - Id of the item that's rendered on the plate. Overrides default render.
- `block_render` - Id of the block that's rendered on the plate. Overrides default render.
- `category`("`drink`",`"main"`, `"dessert"`) - What category the menu item is
- `mult_attribute` - Multiplier for price via player attributes. Cozy Cafe does not register any player attributes, so you'll need to handle that yourself.
- `price` - How much the dish sells for. Tips are based off this value. If this is not passed, prices will be automatically defined based on nutrition and saturation values if they exist.
- `bowl_food` - Determines if the main is a bowl food. Normally automatically set based on if its a `BowlFoodItem` or its remaining crafting item. Can be manually set if that doesn't work/is not wanted
- `bottle_drink` - Determines if the drink drops a bottle on consumption. Not automatically set!
- `bowl` - What bowl item is used (Defaults to vanilla bowl)
- `bottle` - What bottleitem is used (Defaults to vanilla bottle)
- `themes` - Array of [themes](https://github.com/Chakyl/Cozy-Cafe/wiki/Themes) the menu item has. Can use any single word description, all lowercase. 
- `flavors` - Array of [flavors](https://github.com/Chakyl/Cozy-Cafe/wiki/Flavors) the menu item has. Can use any single word description, all lowercase.