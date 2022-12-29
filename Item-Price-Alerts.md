<img width="537" alt="image" src="https://user-images.githubusercontent.com/17516896/209980120-ef220ee5-ba0b-4d7d-bab2-d9d341173b85.png">

We now have price level alerting, our website helper page is wip.

You select your home server and then as many price levels as you want. 

These levels will include: 
* The item id
* The desired price
* If you want to be alerted if the price is `below` your desired price anywhere region wide or `above` that price on your home server alone.
* If you want this item to be HQ only or not.

```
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
This data is then given to the discord bot with the `/ff price` commands same as the undercut alert.

<img width="400" alt="image" src="https://user-images.githubusercontent.com/17516896/209980419-8a5b3f48-21a9-4ada-99b2-9ef406dc6114.png">
