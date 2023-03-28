# Introducing Undercut Alerts and Discord Bot

A discord bot that will revolutionize FFXIV markets! The bot reads through [Universalis crowd sourced data](https://universalis.app/docs/index.html) and will message you whenever universalis says that you are undercut.

These alerts require a free trial or the `Patreon Supporter` rank.  Either join our [patreon](https://www.patreon.com/indopan) or just join the discord and run the `/free-trial` command to get a one month free trial of our advanced patreon features.


`We are only using publicly available data. We are **NOT** relying on any in-game data services and these alerts are **TOS compliant**.`
 

<img width="590" alt="image" src="https://user-images.githubusercontent.com/17516896/225727554-226108e7-b7f2-443d-8118-a143c3b15b51.png">


# Bot Commands

<img width="298" alt="image" src="https://user-images.githubusercontent.com/17516896/214951813-338cda2a-37d8-4fca-b9be-45830212e540.png">

## To Start Alerts
Type `/ff undercut-register` in any discord channel which to add yourself to undercut alerts

## To Stop Alerts
Type `/ff undercut-unregister` to stop alerts and remove you from future alerts.

## Quick Notes:

- UC alerts will only automatically find items based on your seller_id if you are within the lowest 30 listings.
- UC alerts rely on Universalis. Universalis only updates when an item a PC Player with [Dalamud Plugins](https://github.com/goatcorp/Dalamud) looks up an item on the market board. 
- The bot may spam you when you are not undercut anymore because universalis has not updated. (This is why you we have `ignore_ids`)

``UC alerts are still early right now we may have some downtime while we work out the bugs``

# Setup

1. *To setup undercut alerts first become a [Patreon Subscriber](https://www.patreon.com/indopan/membership) or ask to join our Dev/QA team as the feature is in early access and is not yet publicly available:*

You can either sub to our Patreon or ask `indopan#7191` in discord to give you a 1-month free trial.  After 1 month you can either become a Patreon, join the Dev team to QA test new features, or become a full Dev and help us build the website.  We encourage you to become a Patreon so we can help pay our server bills.

* `Members` can register 1 character
* `Fancy Members` can register 3 characters
* `Elite Members` can register 20 characters

Once you have the `Patreon Supporter` or `Team` rank in discord you are ready to enable undercut alerts. 

2. *Generate your Undercut Json Data:* Go to our [undercut alert info generator](https://saddlebagexchange.com/undercut) and generate your undercut json data to find your unique seller id that links all of your retainers together.

<img width="800" alt="image" src="https://user-images.githubusercontent.com/17516896/205529339-b6112ef7-6fa1-4ec2-888b-8153f0dd0f81.png">

<img width="1181" alt="image" src="https://user-images.githubusercontent.com/17516896/205529510-285afaed-03e0-44a8-9532-76f6dfd1e70c.png">

3. *Create the data for `/ff undercut-register`:*

If you just have one character then you can use the json as is for `/ff undercut-register`

```
{
    "seller_id": "a7e7f232a4d1a6dfd350a4beaf217b771f9f07997a44d358411d504793e915d9",
    "server": "Famfrit",
    "add_ids": [],
    "ignore_ids": [],
    "hq_only": false
}
```

If you want to run undercut checks for more than one character on any server, data center or region use the [undercut alert info generator](https://saddlebagexchange.com/undercut) for each server you sell on. After just add all of your json blobs into the list. Note that you will have one `seller_id` for all retainers across all characters in that entire server:

```
[
    {
        "seller_id": "myfirstid",
        "server": "Famfrit",
        "add_ids": [],
        "ignore_ids": [],
        "hq_only": false,
        "ignore_data_after_hours": 720
    },
    {
        "seller_id": "mysecondid",
        "server": "Moogle",
        "add_ids": [],
        "ignore_ids": [],
        "hq_only": false,
        "ignore_data_after_hours": 720
    }
]
```

4. *Giving data to the discord bot:*

Go to any channel in our discord and type `/ff undercut-register`

<img width="298" alt="image" src="https://user-images.githubusercontent.com/17516896/214951854-c80005b3-3495-4d77-8f9e-217a1584fd06.png">

A text box will pop up, paste in the data we created in ****step 3**** and hit `Submit`. 

<img width="453" alt="image" src="https://user-images.githubusercontent.com/17516896/202043112-f56df509-7f92-4f23-a913-7b8ce67db5c5.png">

5. You will now be registered for undercuts and receive a message whenever you are undercut. The data is checked every 5 minutes to see if you are being undercut.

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

# You only want to be alerted on HQ undercuts for some items

We know that for some items being undercut on an NQ item does not matter when you are selling an HQ item.

The workaround is to use the `Selected Sales` option and make a list of all the HQ items you care about. Also check the `HQ only` box.

<img width="600" alt="image" src="https://user-images.githubusercontent.com/17516896/227581130-f30e3d13-be91-49f8-a97c-fdadcc0ff0d6.png">

This will give you the list of item ids for those HQ only items.  Next do the following:

1. Put that list in `ignore_ids` for the undercut json that has `"hq_only": false,` 
2. And then leave them in the `add_ids` for the `"hq_only": true,` one with `"ignore_ids": [-1],`
3. Put them both in a list like this

Then it will only alert on those specific item when its an hq undercut and all the rest of your items will alert on any undercut

```
[
    {
      "seller_id": "adfamyselleridadsfa",
      "server": "Goblin",
      "add_ids": [],
      "ignore_ids": [37840,37842,37843,37844,37841,38929,38930,38261,38263,38264,38265,38266,38267,38268,37282,38270,38269],
      "hq_only": false,
      "ignore_data_after_hours": 24
    },
    {
      "seller_id": "adfamyselleridadsfa",
      "server": "Goblin",
      "add_ids": [37840,37842,37843,37844,37841,38929,38930,38261,38263,38264,38265,38266,38267,38268,37282,38270,38269],
      "ignore_ids": [-1],
      "hq_only": true,
      "ignore_data_after_hours": 24
    }
]
```


# Alternative seller id finder:

In any channel of the discord using the discord bot `/seller` command with the name of a retainer, the server they are on and the item id of one item they are selling ([for more info on how to find item ids read the wiki](https://github.com/ff14-advanced-market-search/saddlebag-with-pockets/wiki/How-to-find-the-item-id-of-any-item-in-FFXIV%3F)).  When you have your retainer name, server name and item id run `/seller`: 

<img width="271" alt="image" src="https://user-images.githubusercontent.com/17516896/203456416-4f2c4df3-a002-453e-b0e1-222ac6eeeafb.png">

<img width="437" alt="image" src="https://user-images.githubusercontent.com/17516896/203456200-e77145cc-2c09-4ffa-ba45-79bf5ba09870.png">

This will give you the exact json blob you need for that character. `a7e7f232a4d1a6dfd350a4beaf217b771f9f07997a44d358411d504793e915d9` would be the value linked to all of your retainers across all characters that entire server: 

<img width="878" alt="image" src="https://user-images.githubusercontent.com/17516896/203456370-f6f13ff6-ca24-49e7-90e4-ec695cab8a5a.png">

# Following Error Messages
## Direct Message Warning

Do not direct message the bot, only run the slash commands within any channel of the [Saddlebag Exchange](https://discord.gg/Pbp5xhmBJ7) discord server. 
****The bot needs to verify your role before running and your discord must allow messages from non-friends to continue verification.****

### To allow messages from non-friends with the following discord privacy settings:
![image](https://user-images.githubusercontent.com/17516896/204146207-014cb33a-1919-478c-a06e-89ded05f8388.png)``

## Sending Command error

If you cancel the pop-up from the discord bot slash commands you may see the following message appear infinitely. Ignore it and run the slash commands again then it will work. 

<img width="324" alt="image" src="https://user-images.githubusercontent.com/17516896/204149214-6b9a94f3-6be8-4adb-a1bc-037ed732b45d.png">