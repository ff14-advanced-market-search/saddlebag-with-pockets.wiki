# Alert Example:

<img width="537" alt="image" src="https://user-images.githubusercontent.com/17516896/209980120-ef220ee5-ba0b-4d7d-bab2-d9d341173b85.png">

# Setup

1. Go to our price level alert generator https://saddlebagexchange.com/price-sniper
2. Select the items you want to monitor along with:
* The price you desire for the item.
* Select `above` to be alerted when the marketboard price is above your price price on your home server.
* Or pick `below` to be alerted when the marketboard price is below your price region wide.
* If you want to only be alerted on HQ versions or all version of the item.

<img width="710" alt="image" src="https://user-images.githubusercontent.com/17516896/210079936-5a6a6472-b2d6-400a-89c4-2f87258e9a6e.png">

3. Click add to add this to your json data.

4. When you are done copy your json data to your clipboard.  It may look like the following:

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

# Discord Bot Setup

Once you have generated you alert data you can go to the discord and add this to our alert cycle with the following `/ff price` commands same as the undercut alert:
- `/ff price-register` to start alerts
- `/ff price-unregister` to stop the alerts
- `/ff price-update` to update without stopping

<img width="400" alt="image" src="https://user-images.githubusercontent.com/17516896/209980419-8a5b3f48-21a9-4ada-99b2-9ef406dc6114.png">

# Notes

This is still in the alpha phase so there will be some bugs.

It does require the patreon rank which you can obtain [through our patreon](https://www.patreon.com/indopan), by joining the dev team to help us build the site or by requesting a 1 month free trial allowing you access to all discord bot alerting features.
