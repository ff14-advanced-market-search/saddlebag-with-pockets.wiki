# curl example with ip

```
$ curl -s -X POST \
    http://1.2.3.4/api/seller/ \
    -H 'Accept: application/json' \
    -H 'Content-Type: application/json' \
    -d '{
        "item_id": 4745,
        "home_server": "Midgardsormr",
        "retainer_name": "Kainin"
    }' | jq .

{
  "seller_id": "590362b2eb930741fc65059060033d10e6415743f6e677ec822ba6b2074bf8d4"
}
```
Using DNS record. Note `https` must be used with https://api.saddlebagexchange.com
```
$ curl -s -X POST \
    https://api.saddlebagexchange.com/api/seller/ \
    -H 'Accept: application/json' \
    -H 'Content-Type: application/json' \
    -d '{
        "item_id": 4745,
        "home_server": "Midgardsormr",
        "retainer_name": "Kainin"
    }' | jq .

{
  "seller_id": "590362b2eb930741fc65059060033d10e6415743f6e677ec822ba6b2074bf8d4"
}
```

# Postman examples

You can also run this with postman instead of curl 

<img width="619" alt="image" src="https://user-images.githubusercontent.com/17516896/190919261-cb541bdc-70e3-4773-b2d5-94275bac3da0.png">

<img width="611" alt="image" src="https://user-images.githubusercontent.com/17516896/190919290-312a9998-1951-451d-b031-f26e87fd94d1.png">


# POST Content

## FFXIV

### Scan

http://api.saddlebagexchange.com/api/scan

```json
{
    "preferred_roi": 50, 
    "min_profit_amount": 10000,
    "min_desired_avg_ppu": 10000,
    "min_stack_size": 1,
    "hours_ago": 24,
    "min_sales": 4,
    "hq": false,
    "home_server": "Famfrit",
    "filters": [0],
    "region_wide": false,
    "include_vendor": false,
    "show_out_stock": true,
    "universalis_list_uid": ""
}
```

### History
http://api.saddlebagexchange.com/api/history
```json
{
    "item_id": 36109,
    "home_server": "Midgardsormr",
    "initial_days": 7,
    "end_days": 0,
    "item_type": "all"
}
```
### Listing
http://api.saddlebagexchange.com/api/listing
```json
{
    "item_id": 36109,
    "home_server": "Midgardsormr",
    "initial_days": 30,
    "end_days": 0
}
```

### export

http://api.saddlebagexchange.com/api/export

api post body

```json
  {
    "home_server": "Famfrit", 
    "export_servers": ["Lamia","Seraph"],
    "item_ids": [33275,4745],
    "hq_only": false
  }
```
## WoW

### server to server trading

http://api.saddlebagexchange.com/api/wow/scan

```json
 {
    "homeRealmId": 2074,
    "newRealmId": 1080,
    "min_historic_price": 10000,
    "desired_roi": 1,
    "sale_per_day": 0,

    "itemQuality": -1,
    "required_level": -1,
    "item_class": 15,
    "item_subclass": 5,
    "ilvl": -1
}
```

### commodity shortage

http://api.saddlebagexchange.com/api/wow/commodity

```json
{
    "desired_avg_price": 20,
    "desired_sales_per_day": 40,
    "desired_price_increase": 50,
    "desired_sell_price": 200,
    "flip_risk_limit": 100,
    "under_market_price_percent": 0,
    "over_market_price_percent": 0,

    "itemQuality": -1,
    "item_class": -1,
    "item_subclass": -1,
    "region": "EU"
}
```

### single shortage

http://api.saddlebagexchange.com/api/wow/single

```json
{
    "homeRealmId": 3678,
    "desired_avg_price": 20,
    "desired_sales_per_day": 2,
    "desired_price_increase": 100,
    "desired_sell_price": 40,
    "flip_risk_limit": 100,
    "under_market_price_percent": 0,
    "over_market_price_percent": 50,

    "itemQuality": 1,
    "required_level": -1,
    "item_class": -1,
    "item_subclass": -1,
    "ilvl": -1
}
```

### itemnames

http://api.saddlebagexchange.com/api/wow/itemnames

```json
{}
```

### wow undercut

http://api.saddlebagexchange.com/api/wow/undercut


```json
{
    "homeRealmId": 3678,
    "region": "NA",
    "user_auctions": [
        {
            "itemID": 1,
            "price": 1
        },
        {
            "itemID": 52181,
            "price": 420
        },
        {
            "itemID": 4500, 
            "price": 97400
        },
        {
            "itemID": 173242,
            "price": 900000
        },
        {
            "itemID": 189145,
            "price": 22003000
        }
    ]
}
```

### wow deshuffle

http://api.saddlebagexchange.com/api/wow/deshuffle

takes the following options for items to shuffle:
- "Trailblazer's Scale Bracers"
- "Surveyor's Cloth Bands"
- "Explorer's Plate Bracers"
- "Draconium Sword"
- "Enchanted Writhebark Wand"

```json
{
    "de_item_name": "Trailblazer's Scale Bracers",
    "region": "NA",
    "output_quantity": 1000,
    "dust_per_craft": 1.7,
    "shard_per_craft": 0.8,
    "crystal_per_craft": 0.01
}
```

