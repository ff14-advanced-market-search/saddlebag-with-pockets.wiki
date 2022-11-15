# Undercut Alerts

We are proud to introduce an absolutely game changing feature that will revolutionize FFXIV markets. 

*Introducing undercut alerts!* A discord bot for Patrons that will message you whenever you are undercut.

https://cdn.discordapp.com/attachments/1042207782360854558/1042208516758315030/image.png

# Setup

1. *To setup undercut alerts first become a [Patreon Subscriber](https://www.patreon.com/indopan/membership):*

* Members can register 1 character
* Fancy Members can register 3 characters
* Elite Members can register 20 characters

Once you have the `Patreon Supporter` rank in discord you are ready to enable undercut alerts. 

2. *Find your seller_id:*

The easiest way to find your seller_id is to use our legacy search: https://saddlebag.exchange/sellerid

The result will look like this: 

<img width="661" alt="image" src="https://user-images.githubusercontent.com/17516896/202042644-80887864-778e-4043-9ccf-107b6f01c2b8.png">

`c3775471238205356a7b3213fe022137d2ed346a2a56ba909b7e7cdd186b35a4` is the value we want.

3. *Create the data for `/uc-register`:*

Add this seller_id to the following data along with your server name:

```
{
    "seller_id": "c3775471238205356a7b3213fe022137d2ed346a2a56ba909b7e7cdd186b35a4",
    "server": "Famfrit",
    "add_ids": [],
    "ignore_ids": [],
    "hq_only": false
}
```

4. *Give the data to the discord bot:*

Go to any channel in our discord and type `/uc-register`

<img width="352" alt="image" src="https://user-images.githubusercontent.com/17516896/202043223-4e6d8e41-ecf2-435c-96fd-59df4d8dedea.png">

A text box will pop up, paste in the data we created in step 3 and hit save. 

<img width="453" alt="image" src="https://user-images.githubusercontent.com/17516896/202043112-f56df509-7f92-4f23-a913-7b8ce67db5c5.png">



if for some reason its not finding it you can find the item id and then put it in the `add_ids` section: for example `"add_ids": [4745, 33275],` this will add orange juice and icebox to make sure it looks for those