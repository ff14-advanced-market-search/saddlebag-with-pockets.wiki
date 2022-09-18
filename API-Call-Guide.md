# curl example with ip

```
$ curl -s -X POST \
    http://1.2.3.4/api/seller/ \
    -H 'Accept: application/json' \
    -H 'Content-Type: application/json' \
    -d '{
        "item_id": 4745,
        "home_server": "Midgardsormr",
        "retainer_name": "Kainin"
    }' | jq .

{
  "seller_id": "590362b2eb930741fc65059060033d10e6415743f6e677ec822ba6b2074bf8d4"
}
```
Using DNS record.
```
$ curl -s -X POST \
    http://api.saddlebagexchange.com/api/seller/ \
    -H 'Accept: application/json' \
    -H 'Content-Type: application/json' \
    -d '{
        "item_id": 4745,
        "home_server": "Midgardsormr",
        "retainer_name": "Kainin"
    }' | jq .

{
  "seller_id": "590362b2eb930741fc65059060033d10e6415743f6e677ec822ba6b2074bf8d4"
}
```

# Postman examples

You can also run this with postman instead of curl 

<img width="678" alt="image" src="https://user-images.githubusercontent.com/17516896/183379484-37ca942a-98c1-4827-9bf8-2be571685fc1.png">
<img width="621" alt="image" src="https://user-images.githubusercontent.com/17516896/184557827-df7b1d50-0c35-4511-91da-c958557ca48c.png">
<img width="609" alt="image" src="https://user-images.githubusercontent.com/17516896/184557846-ec4f4190-f573-43ff-bf00-3ad9e825fe74.png">

# POST Content

/api/scan

### Scan
```json
{
    "preferred_roi": 50, 
    "min_profit_amount": 10000,
    "min_desired_avg_ppu": 10000,
    "min_stack_size": 1,
    "hours_ago": 24,
    "min_sales": 5,
    "hq": false,
    "home_server": "Famfrit",
    "filters": 0,
    "region_wide": false,
    "include_vendor": false,
    "show_out_stock": true
}
```
### Seller Id
/api/seller
```json
{
    "item_id": 4745,
    "home_server": "Midgardsormr",
    "retainer_name": "Kainin"
}
```
### Undercut
/api/undercut
```json
{
    "seller_id": "a7e7f232a4d1a6dfd350a4beaf217b771f9f07997a44d358411d504793e915d9",
    "server": "Famfrit"
}
```
### History
/api/history
```json
{
    "item_id": 36109,
    "home_server": "Midgardsormr",
    "initial_days": 7,
    "end_days": 0,
    "item_type": "all"
}
```
### Listing
/api/listing
```json
{
    "item_id": 36109,
    "home_server": "Midgardsormr",
    "days_range": [7,0]
}
```
