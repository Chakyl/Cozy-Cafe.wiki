# Introduction & Prerequisites 
Modpack developers can use the mod [KubeJs](https://kubejs.com/) to give the player stages. Stages can be used in CozyCafe to modify the final price of an item or tip after it's served. For example, you could have a stage that makes all drinks worth double as a reward for completing a quest in your modpack. 

Before you ready the rest of this tutorial, you should have a basic understand of these things:
- Data packs and how to load them: https://minecraft.wiki/w/Data_pack
  - Guided tutorial: https://minecraft.wiki/w/Tutorial:Creating_a_data_pack
- Resource packs and how to load them: https://minecraft.wiki/w/Resource_pack
  - Guided tutorial: https://minecraft.wiki/w/Tutorial:Creating_a_resource_pack
- If you're making a ton of custom modifiers, a datagen system will make writing the json less tedious.

## Defining a player stage
Before anything else, you must define the stage in the directory `cozycafe\cafe_stage` by creating a new file e.g `carrot_stage.json` 

```json
{
  "stage": "carrot_cultivator",
  "price_actions": {
    "tip": {
      "value": 2,
      "action": "multiply"
    },
    "price": {
      "value": 16,
      "action": "add"
    }
  },
  "items_impacted": "c:crops/carrot"
}
```
- `stage` - Name of the kubejs stage the player must have to trigger the item check and actions
- `price_actions` - Object of arithmetic modifiers that the modifier causes. It can include `tip` and/or `price` (how many customers come to the cafe in a day). See the [Arithmetic Modifiers](https://github.com/Chakyl/Cozy-Cafe/wiki/Tutorial:-Custom-Modifiers-%5B1.21.1%5D#arithmetic-modifiers) section for an explanation on value and action.
- `items_impacted` - Item tag affected by this stage.