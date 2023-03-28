You may want your undercut alerts to behave differently than normal to ignore additional items, handle HQ vs NQ differently, handle big stacks differently than your small stacks, ignore certain retainers, etc. Check out the solutions here and see if they solve the problem you have:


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