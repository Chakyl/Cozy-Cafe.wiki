**The Modifier system is WIP and not published yet and is currently restricted to 1.21.1**

Cafe Modifiers are properties that can influence how your cafe behaves. They can be found from your [theme](https://github.com/Chakyl/Cozy-Cafe/wiki/Themes), or on certain decor items you can place in your cafe.




## Custom modifiers

If you are a modpack developer, you can register custom modifiers for cafe players!

```json
{
  "modifier_name": {
    "translate": "theme.cozycafe.modifer_name"
  },
  "flavors_impacted": ["seafood", "hot"],
  "themes_impacted": ["fancy"],
  "tip": {
    "value": 0.25,
    "action": "multiply"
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
```
- `modifier_name` - Name of the modifier for organization
- `flavors_impacted` - What flavors the modifier will affect. If not included, it will affect all flavors
- `themes_impacted` - What [themes](https://github.com/Chakyl/Cozy-Cafe/wiki/Themes) the modifier will affect. If not included, it will affect all flavors
- `mult_attribute` - Multiplier for price via player attributes. Cozy Cafe does not register any player attributes, so you'll need to handle that yourself.
- `price` - How much the dish sells for. Tips are based off this value. If this is not passed, prices will be automatically defined based on nutrition and saturation values if they exist.
- `bowl_food` - Determines if the main is a bowl food. Normally automatically set based on if its a `BowlFoodItem` or its remaining crafting item. Can be manually set if that doesn't work/is not wanted
- `bottle_drink` - Determines if the drink drops a bottle on consumption. Not automatically set!
- `themes` - Array of themes the menu item has. Can use any single word description, all lowercase. Currently unimplemented.
- `flavors` - Array of flavors the menu item has. Can use any single word description, all lowercase. Currently unimplemented.