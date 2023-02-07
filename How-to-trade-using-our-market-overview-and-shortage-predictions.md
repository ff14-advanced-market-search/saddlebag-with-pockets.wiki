# How to trade using our market overview and shortage predictions

Saddlebag Exchange provide unique features found only on our website for a [WoW Market Overview](https://saddlebagexchange.com/wow/marketshare) and [WoW Commodity Shortage Predictions](https://saddlebagexchange.com/wow/shortage-predictor).

<img width="1232" alt="image" src="https://user-images.githubusercontent.com/17516896/217342343-8e4fe736-fb38-4ebb-9847-8abb2773901f.png">

## How to use the "Dragonflight Auction House Marketshare Overview"

Our market overview heat map and table gives you a full overview of the market to see what is most valuable. 

You begin by selecting what items you want to view.  The default options will find what are generally the biggest and most valuable dragonflight markets.  

* You can change the average sale rate to a higher value to find faster selling items
* You can change the average sale price to get items that sell for higher values
* The category and subcategories to narrow down only the items you want to see (an enchanter/tailor may want to view the item enhancements most of all, alchemists or cooks may prefer the consumables, miners/skinners/herbalists may prefer the trade goods section)
* Turning off `Commodity items` will show you details on items that are not sold on the region wide auction house like: recipies, BOAs, armor, weapons, mounts, toys, etc.  These all have slower sale rates but far less competition.

<img width="666" alt="image" src="https://user-images.githubusercontent.com/17516896/217342269-83c8d326-579e-4eaf-a2ab-566c61283f69.png">

The results page displays a table with information on the top 200 items by marketshare

<img width="1155" alt="image" src="https://user-images.githubusercontent.com/17516896/217345801-81cb847f-9f80-4879-9fee-040fa4743c4f.png">

* **Current Market Value:** We calculate current marketshare by the TSM sales per day value multiplied by the current minimum price of each item
* **Historic Market Value:** We calculate historic marketshare by the TSM sales per day value multiplied by the TSM average price value

These values are then used to create the boxes within our heatmap

<img width="1232" alt="image" src="https://user-images.githubusercontent.com/17516896/217342343-8e4fe736-fb38-4ebb-9847-8abb2773901f.png">

Other item stats provided include:

* **Percent Changed:** The current price divided by the TSM average
* **Market State:** Depending on *Percent Changed* this will change the color of each box.  `Spiking` is over 60% change, `Increasing` is 15% to -15% change, `decreasing` is -15% to -60% and `crashing` is under -60% change.
* **Sales Per Day:** The soldPerDay value from the TSM api
* **Minimum Price:** The current minimum price at the last blizzard auction house api update
* **Historic Price:** The averagePrice value from the TSM api
* **Average Quantity:** Average quantity for an item (only available to commodities)
* **Current Quantity:** Current quantity for an item (only available to commodities)
* **Quantity Percent Remaining:** Current quantity divided by average quantity (only available to commodities)
* **Oribos Link:** A link to oribos exchange with their web view of the auction house and quanity vs price graphs

# How to make gold with this tool


