**The Modifier system is WIP and not published yet and is currently restricted to 1.21.1**

Cafe Modifiers are properties that can influence how your cafe behaves. They can be found from your [theme](https://github.com/Chakyl/Cozy-Cafe/wiki/Themes), or on certain decor items you can place in your cafe.




## Custom modifiers

If you are a modpack developer, you can register custom modifiers for cafe players! Any number of fields can be added to a given multiplier:

```json
{
  "modifier_name": {
    "translate": "theme.cozycafe.modifer_name"
  },
  "flavors_impacted": ["seafood", "hot"],
  "themes_impacted": ["fancy"],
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
```
### Main Modifiers
- `modifier_name` - Name of the modifier for organization
- `flavors_impacted` - What [flavors ](https://github.com/Chakyl/Cozy-Cafe/wiki/Flavors) the modifier will affect. If not included, it will affect all flavors
- `themes_impacted` - What [themes](https://github.com/Chakyl/Cozy-Cafe/wiki/Themes) the modifier will affect. If not included, it will affect all themes. Does nothing if modifier is in a theme.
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