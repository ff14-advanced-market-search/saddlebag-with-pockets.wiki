## FFXIV Shopping list

[View a youtube overview here!](https://www.youtube.com/watch?v=6wyHmxMr6Y8)

Our [shopping list search](https://ffxivmarketboard.org/ffxiv/shopping-list) can help you plan out what to buy as you hop server to server buying materials for crafting sessions.

<img width="1680" alt="image" src="https://github.com/user-attachments/assets/2b676a6b-765d-45fd-9fee-b904713c3720">

This pairs well with our [craftsim (crafting profit simulator) search!](https://ffxivmarketboard.org/ffxiv/craftsim)

When you know what you want to craft and need help finding maaterials the shopping list can help!

1. Get the names of the items you want to find and enter them into the quantity you want to craft, prefered DOH and HQ or not.

<img width="921" alt="image" src="https://github.com/user-attachments/assets/85d058ea-5bdf-447e-9ab2-05a1b4463c38">

2. Add more items you want to make (up to 10 at a time)

3. Your shopping list will appear at the bottom of the search screen.

<img width="1411" alt="image" src="https://github.com/user-attachments/assets/cc37d357-be1e-4e63-8c4c-3dd31531639b">



## Legacy version: unsupported

This older alpha version is still available, but no longer supported.

1. Go to [our item name to id lookup](https://temp.saddlebagexchange.com/ffxiv_itemnames) to find the item ids of items you want to craft.

2. For each item you want to craft, create json data like the following:

```
{"itemID": 15157, "craft_amount": 11, "hq": false, "job": 8}
```

This should include:

- `itemID` for the items id
- `craft_amount` for the amount of the item you want to craft
- `hq` set to `true` to search for hq materials when available and set this to `false` to search for nq mats only for each crafted item
- `job` for the job id matching the job that you will use to craft the item

For jobs the ids are:
- `8` for 'Carpenter'
- `9` for 'Blacksmith'
- `10` for 'Armorer'
- `11` for 'Goldsmith'
- `12` for 'Leatherworker'
- `13` for 'Weaver'
- `14` for 'Alchemist'
- `15` for 'Culinarian'

3. Now put all those together in a json list (if you are new to this [use a json parser to check your data is correct](https://jsonformatter.org/json-parser)).  You can search for up to 10 items at a time, we will increase this amount after we finish testing it.

```
[
    {"itemID": 15157, "craft_amount": 11, "hq": false, "job": 8},
    {"itemID": 30835, "craft_amount": 11, "hq": true, "job": 8},
    {"itemID": 38549, "craft_amount": 11, "hq": true, "job": 8},
    {"itemID": 33275, "craft_amount": 11, "hq": false, "job": 8},

    {"itemID": 39482, "craft_amount": 11, "hq": false, "job": 10},
    {"itemID": 39687, "craft_amount": 11, "hq": true, "job": 10},
    {"itemID": 39667, "craft_amount": 11, "hq": true, "job": 10}
]
```

4. Go to [the webpage on the temp site](https://temp.saddlebagexchange.com/ffxivshoppinglist), pick your home server and paste it into the `Shopping Data` text box, then we will search for the best prices in your region:

<img width="579" alt="image" src="https://github.com/ff14-advanced-market-search/saddlebag-with-pockets/assets/17516896/53c4492e-0adf-4eff-ab11-90a27fd4f4a7">

<img width="705" alt="image" src="https://github.com/ff14-advanced-market-search/saddlebag-with-pockets/assets/17516896/a25c8e64-7fd8-476d-a898-5b3789582a53">

