# Introduction & Prerequisites 
Like menu items, themes are data driven and can be customized or added to! This is best used for Modpack developers who want to add lots of different themes to their pack.

Before you ready the rest of this tutorial, you should have a basic understand of these things:
- Data packs and how to load them: https://minecraft.wiki/w/Data_pack
  - Guided tutorial: https://minecraft.wiki/w/Tutorial:Creating_a_data_pack
- Resource packs and how to load them: https://minecraft.wiki/w/Resource_pack
  - Guided tutorial: https://minecraft.wiki/w/Tutorial:Creating_a_resource_pack
- If you're making a ton of themes, a datagen system will make writing the json less tedious.

Cozy Cafe comes with some themes by default, which can be found here: https://github.com/Chakyl/Cozy-Cafe/tree/main/src/main/resources/data/cozycafe/theme. This is also a good place to find examples!
## Defining a menu item
Before anything else, you must define the menu item in the directory `cozy_cafe\theme`. 

Inside of `theme_id.json`, add the following:

```json
{
  "theme_id": "bakery",
  "min_decor_items": 10,
  "theme_name": {
    "translate": "theme.cozycafe.bakery"
  },
  "flavors_impacted": [
    "bread",
    "chocolate",
    "sweet",
    "coffee"
  ],
  "modifier": {
    "modifier_id": "bakery",
    "modifier_name": {
      "translate": "theme.cozycafe.bakery"
    },
    "flavors_impacted": [
      "bread",
      "chocolate",
      "sweet",
      "coffee"
    ],
    "modifier_icon": "minecraft:bread",
    "type": "theme",
    "modifier_actions": {
      "tip": {
        "value": 1.25,
        "action": "multiply"
      },
      "patience": {
        "value": 1.2,
        "action": "multiply"
      },
      "customer_impact": {
        "value": 1.5,
        "action": "multiply"
      }
    }
  },
  "min_decor_items": 10
}
```
- `theme_id` - Unique id of the theme
- `modifier_name` - Name of the theme for the player
- `min_decor_items` - How many decor items with this theme are needed in order to be considered as a theme.
- `flavors_impacted` - What [flavors](https://github.com/Chakyl/Cozy-Cafe/wiki/Flavors) the modifier supports. Menu items that don't match the theme are worth half! If not included, it will affect all flavors
- `modifier` - The main modifier of the theme, calculated after all other modifiers. It's best if these are impactful multipliers. See the [modifier tutorial](https://github.com/Chakyl/Cozy-Cafe/wiki/Tutorial:-Custom-Modifiers) for more info.