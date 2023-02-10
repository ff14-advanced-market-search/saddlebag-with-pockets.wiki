# [WoW Discord Undercut Alerts](https://www.curseforge.com/wow/addons/saddlebag-exchange)

## Description:

To use our undercut alerts you either need to ask us for access in [our discord](https://discord.gg/836C8wDVNq) or become a patreon.

Our WoW Addon will generate json data for undercut alerts! You will then go to [our discord](https://discord.gg/836C8wDVNq) and run `/wow undercut-register` to give this to our discord bot.  Then when our bot detects the prices have gone lower than the price of your auctions we will send you an alert:

![image](https://user-images.githubusercontent.com/17516896/218138395-8a577074-6da9-440d-bf74-2363fa93ce72.png)


Our alerts track the price levels of your auctions vs the blizzard auction api data and alerts you via discord when we find that you have been undercut.  We only do this for items that are not commodities (only sell in stacks of 1) as commodities are almost always undercut within an hour.

The great thing about our tool is that it can alert you when you are away from the auction house or even when you're offline as it relies on web api data instead of in game data.  This is very useful on items like Recipes that are high value and slow moving allowing you the chance to be alerted via discord before a potential buyer arrives.

# How to Setup Undercut alerts?

1. Download the Saddlebag Exchange addon from curseforge: https://www.curseforge.com/wow/addons/saddlebag-exchange
 
2. When you open the auction house window and go to your auctions and click the `Saddlebag Exchange` button, our addon will then generate json data containing.  Copy this to your clipboard with `control` + `c` and you will then give it to our discord bot:

* Your realm name
* Your region
* A list of auction data containing the item id and price (in copper) for each of your active auctions (excluding commodities).

Addon Undercuts Json Example:

```
{
    "homeRealmName": "Thrall",
    "region": "US",
    "user_auctions": [
        {"itemID": 200911,"price": 380000000},
        {"itemID": 198715,"price": 4445000},
        {"itemID": 198715,"price": 9995000},
        {"itemID": 200472,"price": 440100},
        {"itemID": 200472,"price": 1110100}
    ]
}
```

![image](https://user-images.githubusercontent.com/17516896/218139327-d5d98cb7-4264-48fe-8e89-ee21490cf8cb.png)

3. In our discord run `/wow undercut-register`

<img width="846" alt="image" src="https://user-images.githubusercontent.com/17516896/218140207-15352ddb-33da-4694-a117-6f7d14c08149.png">

4. A window will pop up and you put your json data in there: 

<img width="451" alt="image" src="https://user-images.githubusercontent.com/17516896/218140545-25d25216-9c87-459a-9019-d256f8fa720d.png">

5. When we get new data from the api once per hour you will get an alert if we find the price of your item is undercut or it is no longer there meaning your item and all at the same price probably sold!

