# How to trade use "Commodity Shortage Futures" as a crafter

As a crafter you may want to earn more gold from your crafts then the amount you would earn selling at the current lowest price of an auction.  However posting at a higher price may force your auctions to expire before they sell if there is too much competition in a market keeping prices low. 

Our "Commodity Shortage Futures" exists to help you learn what will go up in price so you can reliably post at higher prices to earn the most from your crafts!

## Filtering to find items you can craft

You should begin by filtering the item category to items you can craft and editing the default average price and sales per day to match items you want to sell. For example if you are an enchanter who is specced into blue enchants you may want to view `Item Enhancements` with a low price and high sales:

<img width="678" alt="image" src="https://user-images.githubusercontent.com/17516896/218552507-bc1e3b3e-68a6-42b8-8026-06a5919891ca.png">

Alternatively if you specced to epic weapon enchants you may want to change to lower sales and higher prices:

<img width="669" alt="image" src="https://user-images.githubusercontent.com/17516896/218553536-03bb8af3-cc55-4797-9268-8f57a34bdb7b.png">

The search is highly customizable so I recommend trying different values and finding what works best for you!

## Choosing a good market

This is the most difficult part of the tool as it relies mostly on game knowledge.  You need to know your markets, know what people actually want to buy and know what sells reliably.  The `TSM Sales Per Hour` value can assist with that and I recommend also searching on wowhead.com to gain further insight into what an item is used for if you are unfamiliar with it.

## Using Oribos Exchange

The best tool for all of this is [Oribos Exchange](https://oribos.exchange/) and this is why we include a link to each item in our search results.  Their visualization of prices and quantity over time looking at past shortages will tell you everything you need to know about the real possibility of a shortage and price increase based on past performance.

It can show you how high prices can go, what quantity levels caused price increases in the past, how prone an item is to manipulation by posible player oligopolists and much more! Both Saddlebag Exchange and Oribos Exchange collect and use data the same way by recording the minimum prices and quantities each hour from the blizzard api.  They present the data in a visually pleasing way and we use it to search for interesting opportunities.

## Example of a good and bad shortage based on game knowledge

For two examples let's look at `Enchant Weapon - Frozen Devotion` and `Enchant Boots - Rider's Reassurance`

(Note that `Frozen Devotion` requires skill point investment, while `Rider's Reassurance` requires reputation)

Lets first compare both oribos exchange charts:

<img width="946" alt="image" src="https://user-images.githubusercontent.com/17516896/218556018-60bbd25c-6c18-478c-be7a-86b9b756f1b0.png">
<img width="945" alt="image" src="https://user-images.githubusercontent.com/17516896/218556162-47f178d3-b478-45fd-a251-176757a6dc24.png">

You can see both are very low in quantity compared to the average quantity over time and are at quantity levels that had caused price increased in the past two weeks of data displayed. It is likely both would increase in price, but which item should you choose to craft if you have the ability to craft both? 

Well any experienced enchanter will tell you that people pay for combat stats.  Full stat enchants are often required for raiding.  A raider on a budget will often choose to forgo the extra out of combat stats if it saves them some gold.  Especially when the quality 2 version exists at a much lower price with close to the same amount out of combat stats:

<img width="657" alt="image" src="https://user-images.githubusercontent.com/17516896/218559516-5622ab9b-564a-47ba-997f-1d43aaf354a9.png">

By comparison `Enchant Weapon - Frozen Devotion` is the top selling epic enchant and for many classes/specs is BIS and required for raiding.

# "Quantity Decline Rate" vs "TSM Sales Per Hour"

We can also see a reflection of this information in the Saddlebag Exchange. The `TSM Sales Per Hour` for `Rider's Reassurance` is 0 meaning on average there is less than 1 sale per hour vs the more respectable 9 sales per hour on `Frozen Devotion`.

<img width="1236" alt="image" src="https://user-images.githubusercontent.com/17516896/218558076-e855ffd3-3c68-4286-8a69-cbb64ca196c8.png">
<img width="1231" alt="image" src="https://user-images.githubusercontent.com/17516896/218558330-636fa9f5-c708-4df2-b722-eed17163c7d3.png">

* **TSM Sales Per Hour**: This comes from the TSM regional sales api data and measures the average sales per hour based on data from TSM users. This is the best sale rate available, but it does often have flaws. It relies on TSM users over the past 2 weeks. If very few sellers in a small market are actively using TSM the sale rate may be far lower than reality.  Take it with a grain of salt and use it more of a guideline than a rule.

* **Quantity Decline Rate**: Alternatively we create this value by measuring the changes in quantity over the past 6 hours. While this is accurate, it is the result of many factors: 
- The number of items selling
- The number of new items being crafted/gathered and posted
- The number of items expiring
- The time of day and day of the week

So the `TSM Sale Rate` is often a bit inaccurate, but the `Quantity Decline Rate` might just be auctions expiring instead of auctions selling. A good measure of this is to see how wide the difference is. 



## How to pick prices


For crafters the idea is that you need a light touch. Let's say the "Enchant Bracer - Devotion of Speed" is about to sell out, don't make 1000 of them, but I would maybe make 50 and put little stacks of 5 or 10 at random prices up to the largest block at a really high price.

For example if there's 500 sitting at 800g that probably won't sell (unless it's a tuesday) but if you put up your stacks between 200g to 799g then those will likely sell.

But that's a post and forget strategy. If you use this tool actively and go check out items ingame after they are found by the search then you might find that they have already been flipped before the API scan caught it!

In those short windows you can make millions of gold in less than an hour. This past week it caught several blue enchants that went to over 1000g as the servers were coming online after the reset. The tool works exceedingly well after a maintenance windows / resets in times when there is a lot of purchasing, lots of items expiring and very few people crafting.