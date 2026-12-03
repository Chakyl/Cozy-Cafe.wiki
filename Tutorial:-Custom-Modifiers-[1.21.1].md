# Introduction & Prerequisites 
Like menu items, modifiers are data driven and can be customized or added to! This is best used for Modpack developers who want to add lots of different decor items for their packs.

Before you ready the rest of this tutorial, you should have a basic understand of these things:
- Data packs and how to load them: https://minecraft.wiki/w/Data_pack
  - Guided tutorial: https://minecraft.wiki/w/Tutorial:Creating_a_data_pack
- Resource packs and how to load them: https://minecraft.wiki/w/Resource_pack
  - Guided tutorial: https://minecraft.wiki/w/Tutorial:Creating_a_resource_pack
- If you're making a ton of custom menu items, a datagen system will make writing the json less tedious.

Cozy Cafe comes with some modifiers by default, which can be found here: https://github.com/Chakyl/Cozy-Cafe/tree/main/src/main/resources/data/cozycafe/modifier. This is also a good place to find examples!
## Defining a modifier
Before anything else, you must define the menu item in the directory `cozy_cafe\modifier`. 

Inside of `modifier_id.json`, add the following:

```json
{
  "modifier_id": "modifier_id",
  "modifier_name": {
    "translate": "theme.cozycafe.modifer_name"
  },
  "flavors_impacted": ["seafood", "hot"],
  "modifier_actions": {
    "tip": {
      "value": 20,
      "action": "add"
    },
    "price": {
      "value": 2,
      "action": "multiply"
    },
    "patience": {
      "value": 0.75,
      "action": "multiply"
    },
    "customer_impact": {
      "value": 0.75,
      "action": "multiply"
    }
  }
}
```
### Main Modifiers
- `modifier_id` - Unique id of the modifier
- `modifier_name` - Name of the modifier for organization
- `flavors_impacted` - What [flavors](https://github.com/Chakyl/Cozy-Cafe/wiki/Flavors) the modifier will affect. If not included, it will affect all flavors
- `max_modifier_count` - Max instances of a given modifier on a cafe. This is mainly to prevent just spamming the same decoration item over and over to gain infinite bonuses.
- `modifier_actions` - Object of arithmetic modifiers that the modifier causes. It can include any of `tip`, `price`, `patience`, and `customer_impact` (how many customers come to the cafe in a day). See the next section for an explanation on `value` and `action`.
### Arithmetic modifiers
Arithmetic modifiers are expressed using two fields: `value` and `action`. `action` can be set to either `"add"` or `"multiply"`. 
```json
  "tip": {
    "value": 20,
    "action": "add"
  }
```
In this case, 20 value will be added to the tip. `"value"` supports negative numbers, so subtracting value can be done by combining a negative number with `"add"`.

- `tip` - Affects the tip after serving, before bonuses such as speed are applied.
- `price` - Affects the base price of the diesh, before tips or bonuses are applied.
- `patience` - Customer patience in ticks. Float values for multiply lower than `1.0` will reduce patience (make customers wait less time).
- `customer_impact` - Determines how many customers will come to the cafe a day. 