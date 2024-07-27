# Introducing Undercut Alerts and Discord Bot

A discord bot that will revolutionize FFXIV markets! The bot reads through [Universalis crowd-sourced data](https://universalis.app/docs/index.html) and will message you whenever universalis says that you are undercut.

These alerts require a free trial or the `Patreon Supporter` rank.  Either join our [patreon](https://www.patreon.com/indopan) or just join the discord and run the `/free-trial` command to get a one-month free trial of our advanced Patreon features.

`We are only using publicly available data. We are **NOT** relying on any in-game data services and these alerts are **TOS compliant**.`

The best way to currently make undercut json is with the [allagan-tools](https://saddlebagexchange.com/allagan-data) page as this will find all your retainer names. See this note on why we [no longer use the `seller_id` values](https://github.com/ff14-advanced-market-search/saddlebag-with-pockets/wiki/Changes-to-%60seller_id%60-impacting-sale-and-undercut-alerts).

You can also use [this page](https://saddlebagexchange.com/undercut) to construct your undercut data from scratch adding in all your retainer names.
 

<img width="590" alt="image" src="https://user-images.githubusercontent.com/17516896/225727554-226108e7-b7f2-443d-8118-a143c3b15b51.png">

# Bot Commands

<img width="865" alt="image" src="https://github.com/ff14-advanced-market-search/saddlebag-with-pockets/assets/17516896/ffae6d74-3745-40fb-b86e-bc90b4a37a7a">

## To Start Alerts
Type `/ff undercut` in any discord channel which to add yourself to undercut alerts

## To Stop Alerts
Type `/ff undercut-unregister` to stop alerts and remove you from future alerts.

## Quick Notes:

- UC alerts will only automatically find items based on your retainer_names if you are within the lowest 30 listings.
- UC alerts rely on Universalis. Universalis only updates when an item a PC Player with [Dalamud Plugins](https://github.com/goatcorp/Dalamud) looks up an item on the market board. 
- The bot may spam you when you are not undercut anymore because universalis has not updated. (This is why you we have `ignore_ids`)
- You will need to allow messages from server members to receive direct message alerts from the bot. 

<img width="656" alt="image" src="https://github.com/ff14-advanced-market-search/saddlebag-with-pockets/assets/17516896/63af2b36-9b11-4934-99e5-30fb342308da">


``UC alerts are still early right now we may have some downtime while we work out the bugs``

# Setup

1. *To setup undercut alerts first become a [Patreon Subscriber](https://www.patreon.com/indopan/membership) or ask to join our Dev/QA team as the feature is in early access and is not yet publicly available:*

You can either sub to our Patreon or ask `indopan#7191` in discord to give you a 1-month free trial.  After 1 month you can either become a Patreon, join the Dev team to QA test new features, or become a full Dev and help us build the website.  We encourage you to become a Patreon so we can help pay our server bills.

* `Members` or `Free-Trials` can register 1 character
* `Fancy Members` can register 3 characters
* `Elite Members` can register 20 characters

Once you have the `Patreon Supporter` or `Team` rank in discord you are ready to enable undercut alerts. 

2. *Generate your Undercut Json Data:* Go to our [undercut alert info generator](https://saddlebagexchange.com/undercut) and generate your undercut json data.

Go to the json data generator:

<img width="800" alt="image" src="https://user-images.githubusercontent.com/17516896/205529339-b6112ef7-6fa1-4ec2-888b-8153f0dd0f81.png">

Input the name of your retainer and the item they are selling: 

![image](https://github.com/ff14-advanced-market-search/saddlebag-with-pockets/assets/17516896/504a4f61-acd6-4d2b-815a-e3a67c2f51fa)

![image](https://github.com/ff14-advanced-market-search/saddlebag-with-pockets/assets/17516896/64f1d013-09ce-4997-ba70-ab4e4cbd2217)

Then the form will make your undercut data, be sure to add your other retainers in as well with the `Add all Retainers` button:

<img width="912" alt="image" src="https://github.com/user-attachments/assets/11c68f94-13cf-439e-9cf1-eb651587a755">

Below that you can also grab data for the **Sale Alerts** that tell you when items sell.  Add this with the bot command `/ff sale-register`.

<img width="645" alt="image" src="https://github.com/user-attachments/assets/8011f148-f7a3-4948-9bb8-10f87812fdde">


3. *Create the data for `/ff undercut`:*

If you just have one character then you can use the json as is for `/ff undercut`

```
{
    "retainer_names": ["my retainer","my other retainer","my other other retainer"],
    "server": "Lich",
    "add_ids": [],
    "ignore_ids": [],
    "hq_only": false,
    "ignore_data_after_hours": 720,
    "ignore_undercuts_with_quantity_over": 9999
}
```

If you want to run undercut checks for more than one character on any server, data center or region use the [undercut alert info generator](https://saddlebagexchange.com/undercut) for each server you sell on. After just add all of your json blobs into the list. Note that you will have one `seller_id` for all retainers across all characters in that entire server:

```
[
    {
        "retainer_names": ["my retainer","my other retainer","my other other retainer"],
        "server": "Famfrit",
        "add_ids": [],
        "ignore_ids": [],
        "hq_only": false,
        "ignore_data_after_hours": 720
    },
    {
        "retainer_names": ["my 2retainer","my other 2retainer","my other other 2retainer"],
        "server": "Moogle",
        "add_ids": [],
        "ignore_ids": [],
        "hq_only": false,
        "ignore_data_after_hours": 720
    }
]
```

4. *Giving data to the discord bot:*

Go to any channel in our discord and type `/ff undercut` and select the `/ff undercut` option (note in the older version this was `/ff undercut-register`)

<img width="239" alt="image" src="https://github.com/ff14-advanced-market-search/saddlebag-with-pockets/assets/17516896/434ce4d1-1c32-4126-8f17-bb234edf7d2c">

<img width="298" alt="image" src="https://user-images.githubusercontent.com/17516896/214951854-c80005b3-3495-4d77-8f9e-217a1584fd06.png">

A message will pop up, select the `JSON` option.


<img width="633" alt="image" src="https://github.com/ff14-advanced-market-search/saddlebag-with-pockets/assets/17516896/cac763a1-6b46-4ca7-aab4-06679a6d2b9c">

Last a text box will pop up, paste in the data we created in ****step 3**** and hit `Submit`. 

<img width="453" alt="image" src="https://user-images.githubusercontent.com/17516896/202043112-f56df509-7f92-4f23-a913-7b8ce67db5c5.png">

5. You will now be registered for undercuts and receive a message whenever you are undercut. The data is checked every 5 minutes to see if you are being undercut.

# For more options see our advanced undercuts guide

https://github.com/ff14-advanced-market-search/saddlebag-with-pockets/wiki/FFXIV-Advanced-Undercut-Alert-Options

# You only want to be alerted on HQ undercuts for some items

See the guide on how to do this in the advanced section:

https://github.com/ff14-advanced-market-search/saddlebag-with-pockets/wiki/FFXIV-Advanced-Undercut-Alert-Options#you-only-want-to-be-alerted-on-hq-undercuts-for-some-items

# Alternative seller id finder:

https://github.com/ff14-advanced-market-search/saddlebag-with-pockets/wiki/FFXIV-Alternative-Seller-Id-Lookup

# Additional Data

There are 6 fields in the data you send to the bot:

* `"seller_id"`: This will automatically find items you are selling on any retainer for your character if the listings are in the lowest 30 listings. This is based off of the data that is in universalis. If you are not being updated then its possible universalis does not have the latest data. 
* `"server"`: This is the server you are selling on.
* `"add_ids"`: If for some reason the alerts are not finding an item based on your `seller_id` then find the items specific `item_id` and add this to the `add_ids` section of your data. For example `"add_ids": [4745, 33275],` this will add [Orange Juice](https://universalis.app/market/4745) and [Icebox](https://universalis.app/market/33275) to make sure it looks for your retainers in that auction. This item_id will be at the end of the universalis URL. For example "Orange Juice" is 4745:
<img width="439" alt="image" src="https://user-images.githubusercontent.com/17516896/202045382-148adec9-7655-421f-9493-151c33328620.png">

* `"ignore_ids"`: If you don't want to be alerted on an item, then add it in a comma-separated list to `ignore_ids` similar to `add_ids`.  This can be useful if you are selling an HQ item and are undercut by NQ items and don't want to be alerted by those.
* `"ignore_data_after_hours"`: Ignores data that is too old.  The default value is 720 hours (i.e 30 days) where all items will be ignored when the data was last updated on universalis over 30 days ago. The minimum value is 1 and will only alert on the absolute latest data.
* `"hq_only"`: If you want to ignore all NQ items then change this from `false` to `true`. This is only recommended if you sell nothing but HQ items. 

# Updating data and getting results in real-time

To update the data in real-time follow these steps: 
1. Install [Dalamud Plugins](https://github.com/goatcorp/Dalamud)
2. Look up the item on the market board in-game to update universis data. I recommend creating a favorites list of all items you are selling so you can spam-click them.
3. Once you see the listings on the market board then universalis will update.
4. Check that universalis has your retainer and listing visible on the bottom 30 auctions by the lowest price.
5. Our data will update shortly after that and you will get an alert if undercut.


# Common questions

* **Q: I did undercuts for one retainer do i need to do it for everyone?** 
* **A:** No you only ever have to do this once per server, that will find your `seller_id` this is the same for all retainers on all characters on your server and used to make the undercuts work.

* **Q: Why are some of my items are undercut, but not showing up in alerts?** 
* **A:** Undercut alerts and all saddlebag data comes from Universalis.  Universalis is crowdsourced and updates when "someone" who has DalamudPlugins installed, looks at an item on the marketboard in game. Look for the last updated time on universalis if is very old then go look up the item yourself to update the data.

<img width="249" alt="image" src="https://github.com/ff14-advanced-market-search/saddlebag-with-pockets/assets/17516896/d2e4347d-b9d8-493a-a76b-65159a3febb7">

* **Q: I changed items in my retainers and the undercuts are wrong.** 
* **A:** Universalis does not update when you change your retainers.  Universalis is crowdsourced and updates when "someone" who has DalamudPlugins installed, looks at an item on the marketboard in game. 

* **Q: Do I need to update Universalis by looking up items on the marketboard every time I add an item?** 
* **A:** That does help, but it is not necessary. If you want it updated immediately then yes look it up.  Otherwise someone will eventually update it. Thats how crowdsourced works.

* **Q: I dont see my retainer and get an error?** 

<img width="752" alt="image" src="https://github.com/ff14-advanced-market-search/saddlebag-with-pockets/assets/17516896/0e06dc70-8240-44b9-a4b5-48ae82b178aa">

<img width="233" alt="image" src="https://github.com/ff14-advanced-market-search/saddlebag-with-pockets/assets/17516896/bd6a5ed6-464b-431c-9210-62d0d9d76a25">

* **A:** go to universalis and see if you retainer is there, if not then universalis may be out of date, make sure you have Dalamund Plugins installed and then go to the marketboard in game and look up the item, that will update universalis

<img width="837" alt="image" src="https://github.com/ff14-advanced-market-search/saddlebag-with-pockets/assets/17516896/2b27360d-12ab-452d-b824-b0ef969c990a">