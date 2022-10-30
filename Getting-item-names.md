All item names are found here: https://raw.githubusercontent.com/ffxiv-teamcraft/ffxiv-teamcraft/master/apps/client/src/assets/data/items.json

All marketable items are found here: https://universalis.app/api/marketable

Our local version of that is here: https://github.com/ff14-advanced-market-search/Aetheryte/blob/dev/api/data/id_to_item.json

To get replace the ids_to_item file with new ones do:

```
#!/usr/bin/python3
import requests, json

raw_items_names = requests.get("https://raw.githubusercontent.com/ffxiv-teamcraft/ffxiv-teamcraft/master/apps/client/src/assets/data/items.json").json()
item_ids = requests.get('https://universalis.app/api/marketable').json()

marketable_names = {}

for id in item_ids:
  marketable_names[str(id)] = raw_items_names[str(id)]["en"]


with open('id_to_item.json','w') as writeData:    
  json.dump(marketable_names, writeData, indent=2)
```