Our [Crafting Profit Simulator](https://temp.saddlebagexchange.com/ffxivcraftsim) (based on the wow addon craftsim profit search) will search for the most profitable items you can craft!

<img width="654" alt="image" src="https://github.com/ff14-advanced-market-search/saddlebag-with-pockets/assets/17516896/9a33c23c-f77d-45c1-b843-8c1c43c3df7b">

We have this available in our temporary alpha frontend and will soon add it to our main website.  If you are a React JS dev and want to help us do this [please reach out to us on discord!](https://discord.gg/Pbp5xhmBJ7)

# Search Menu Options

This search is based on the inputs you choose from our search menu. 

The main search options include:

- `Home Server`: where you set what server you intend to sell on
- `Item Category`: if you want to search for a specific category (multi category select is available in the API but not in the temporary frontend)
- `DoH`: where you pick which job you want to search recipes on or select `Omnicrafter` to search all crafting recipies (multi category select is available in the API but not in the temporary frontend)
- `sales_per_week`: to filter items by a minimum amount of regional sales per week (increase this for faster selling items)
- `median_sale_price `: to filter items by a minimum median regional sale price per unit (increase this for more valuable items)
- `max_material_cost`: to filter out items with too high of a crafting cost (lower this value if you are poor)

The most important search options are the `Cost` and `Revenue` options. These allow you to select which metrics you wish to use for profit calculations:

<img width="445" alt="image" src="https://github.com/ff14-advanced-market-search/saddlebag-with-pockets/assets/17516896/c9f55281-c004-46f2-bee6-6d69f20b2a71">
<img width="438" alt="image" src="https://github.com/ff14-advanced-market-search/saddlebag-with-pockets/assets/17516896/ac8005b4-1f08-427e-b229-cd74f1d14c24">

For costs the tldr; is that the **Median Cost** option is most realistic. If the **Minimum Listing Price** option is way lower than the median and you might find some good deals on a few materials, but you will not realistically find all the materials you need at that cost. The true cost of a craft is likely somewhere in between the **Median Cost** and **Minimum Listing Price** options if you shop around or use our [crafter shopping list tool](https://github.com/ff14-advanced-market-search/saddlebag-with-pockets/wiki/Temp-%E2%80%90-How-to-use-FFXIV-Shopping-List)


- `Costs: based on materials regional median sale price` Will estimate crafting ingredient costs based on the regional median sale price of each ingredient needed. This is typically the most common price found and the realistic metric to use if you are shopping on multiple servers for the best price in your region.
- `Costs: based on materials regional average price` Will estimate crafting ingredient costs based on the regional average sale price of each ingredient needed. This is a more pessimistic and higher cost as it takes into account "lazy" sales for higher price that happen when people buy materials for higher price on their local marketboard.
- `Costs: based on materials current regional minimum listing price` Will estimate crafting ingredient costs based on the current regional minimim listing price each ingredient needed. This is often lower then what you may find as a single listing posted at a very low price can throw off the calculation.  This may be a very large and expensive bulk stack at a low price per unit with far more materials than you need or it may be a single small stack that will be far less materials than you need.

