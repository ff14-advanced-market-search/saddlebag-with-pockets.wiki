# Description

Our sale alerts monitor universalis for the items you are selling and will send an alert when an item has sold!

<img width="540" alt="image" src="https://user-images.githubusercontent.com/17516896/233164800-96bc86fa-fe26-4d72-aacf-442d1332506b.png">

# Setup

There are 2 ways to get sale alert data:

1. You can get this data using [Dalamund Plugins and the plugin Allagan Tools.](https://github.com/ff14-advanced-market-search/saddlebag-with-pockets/wiki/Allagan-Tools-Inventory-Analysis#sale-and-undercut-alert-json-data) 
2. [The undercuts alert page also generates sale alerts](https://github.com/ff14-advanced-market-search/saddlebag-with-pockets/wiki/Undercut-Alerts---Alpha-version#setup)

When using either search we will generate the sale alert data similar to the following:

```
{
  "item_ids":[21826,20744,35562,2731,7148,3023,35984,29682,7986,39378,2642,6460,4311,35573,6459,2236,30813,39391],
  "seller_id":"aadsadadsadfasdff9f07997a44d358411d504793e915d9",
  "server":"Famfrit"
}

```

This data includes:
- The item ids of all items you are selling
- Your home server
- Your seller id

We will search universalis in the listings of these items every 5 min and when we no longer find your seller id in the listing data we will send an alert! This alert will contain the item name, universalis link and minimum price.

Note that there may be false positives when universalis is out of date and no longer finds your listings, this can happen whenever you pull your retainer off the marketboard to update prices.  So remember to always search the listings in game after updating item prices to insure universalis has the most up to date data.