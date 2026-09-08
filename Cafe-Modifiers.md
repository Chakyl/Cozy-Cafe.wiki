**The Modifier system is WIP and not published yet and is currently restricted to 1.21.1**

Cafe Modifiers are properties that can influence how your cafe behaves. They can be found from your [theme](https://github.com/Chakyl/Cozy-Cafe/wiki/Themes), or on certain decor items you can place in your cafe.




## Custom modifiers

If you are a modpack developer, you can register custom modifiers for cafe players!

```json
    {
     "modifier": {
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