Undercut alerts and the Universalis data source is crowd sourced not a perfect system.  If you are frustrated that undercut alerts are giving false positives either alerting you on items already sold or alerts are not showing all items you are undercut on, then see if the following is true:

1. [Compare Saddlebag data to Universalis](https://github.com/ff14-advanced-market-search/saddlebag-with-pockets/wiki/What-to-do-if-your-FFXIV-Undercut-Alerts-are-incorrect%3F#compare-saddlebag-data-to-universalis)
2. [Check the last updated time on Universalis](https://github.com/ff14-advanced-market-search/saddlebag-with-pockets/wiki/What-to-do-if-your-FFXIV-Undercut-Alerts-are-incorrect%3F#check-the-last-updated-time-on-universalis)
3. [Install Dalamud Plugins manually search for items to update Universalis](https://github.com/ff14-advanced-market-search/saddlebag-with-pockets/wiki/What-to-do-if-your-FFXIV-Undercut-Alerts-are-incorrect%3F#look-up-an-item-ingame-with-dalamud-plugins-to-update-universalis-and-saddlebag)
4. [Have UC alerts ignore data thats too old](https://github.com/ff14-advanced-market-search/saddlebag-with-pockets/wiki/What-to-do-if-your-FFXIV-Undercut-Alerts-are-incorrect%3F#ignore-data-thats-too-old)
5. [Have UC alerts ignore specific items](https://github.com/ff14-advanced-market-search/saddlebag-with-pockets/wiki/What-to-do-if-your-FFXIV-Undercut-Alerts-are-incorrect%3F#ignore-specific-items-with-old-data)


## Compare Saddlebag data to Universalis

1. If you are not undercut on these items click the universalis link and verify their data is correct. If Universalis is correct and Saddlebag is incorrect please mention this in the #bug-reporting channel.

## Check the last updated time on Universalis

2. We get our data from universalis, saddlebag is a search function that only searches the data on Universalis. It is common for Universalis to be out of date, as Universalis is crowdsourced and they only update their market data when players with [Dalamud Plugins](https://goatcorp.github.io/DalamudPlugins/plugins.html) manually search for individual items on the FFXIV Marketboard. If no one with plugins has searched the Marketboard recently then this will be shown on the universalis page to tell how out of date their data is:

<img width="628" alt="image" src="https://user-images.githubusercontent.com/17516896/221422709-4589e965-cd9b-4bb4-bc3e-ddb7fad5adc4.png">

## Look up an item ingame with Dalamud Plugins to update universalis and saddlebag

3. You can help universalis update and saddlebag update to improve your undercut alerts if you install [Dalamud Plugins](https://goatcorp.github.io/DalamudPlugins/plugins.html) manually search for individual items on the FFXIV Marketboard to update Universalis yourself!

## Ignore data thats too old

4. If you want to just ignore any data that is too old you can add `ignore_data_after_hours` into your json data.  Just add a value for how old you want the data to be at a maximum.  The example below ignores all data when the last update was over 24 hours ago.

<img width="322" alt="image" src="https://user-images.githubusercontent.com/17516896/222303467-fc7809ff-e797-40b6-9dbc-c947d9e1a217.png">

## Ignore specific items with old data

5. If you cannot or do not want to update the data in your game manually you can ignore the false positive items with the "Filter out these items" button on the alert generator:

<img width="1028" alt="image" src="https://user-images.githubusercontent.com/17516896/221423050-ece8fcbf-40b1-4ca7-9212-d538dd9f23d2.png">

<img width="432" alt="image" src="https://user-images.githubusercontent.com/17516896/221423125-507391d7-4a07-4fe8-8275-d4171335f122.png">

This will add the ids into the `ignore_ids` list.  You can also do this manually by finding the item ids of items you wish to ignore and plugging them into the list yourself:

![image](https://user-images.githubusercontent.com/17516896/221423217-d1aa8f5c-c167-4e1b-83b2-46cbf394ad8f.png)

