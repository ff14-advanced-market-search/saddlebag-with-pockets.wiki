# FFXIV

http://localhost:5000/api/pricecheck

```json
{
    "home_server": "Famfrit",
    "user_auctions": [
        {"itemID": 4745, "price": 100, "desired_state": "above", "hq": false},
        {"itemID": 4745, "price": 1000, "desired_state": "below", "hq": true},
        {"itemID": 4745, "price": 100, "desired_state": "above", "hq": true},

        {"itemID": 4097, "price": 100, "desired_state": "above", "hq": false},
        {"itemID": 4097, "price": 100, "desired_state": "below", "hq": false},
        {"itemID": 2, "price": 1000, "desired_state": "below", "hq": true},
        {"itemID": 2, "price": 1000, "desired_state": "below", "hq": false},
        {"itemID": 30406, "price": 1000, "desired_state": "below", "hq": false}
    ]
}
```

# WoW

http://localhost:5000/api/wow/itemstats

```json
 {
    "homeRealmId": 3678,
    "region": "NA",
    "commodity": true,

    "desired_avg_price": 100.0,
    "desired_sales_per_day": 10000,

    "itemQuality": 1,
    "required_level": -1,
    "item_class": -1,
    "item_subclass": -1,
    "ilvl": -1
}
```

http://localhost:5000/api/wow/pricecheck

```json
{
    "homeRealmName": "Thrall",
    "region": "US",
    "user_auctions": [
        {"itemID": 194683,"price": 39900,"desired_state": "below"},
        {"itemID": 194123,"price": 39900,"desired_state": "below"},
        {"itemID": 199972,"price": 250000000,"desired_state": "above"},
        {"itemID": 200014,"price": 300000000,"desired_state": "above"},
        {"itemID": 200014,"price": 197830470,"desired_state": "below"}
    ]
}
```