# Requests
### General
All commands are based on the format `type` `data` as `JSON` or `MessagePack`. The content of `data` depends on the `type` and usually is another escaped `json` object.
Example:
```
{
    "type":"write",
    "data":"Hello World"
}
```

## Search
```
{
    "type":"search",
    "data":"there"
}
```
Response:
```
{
    "type":"searchResponse",
    "data":"[
        [\"therealsosanto\",\"8487757f206843668a4c39859c7fbc89\",0], 
        [\"therealbrad69\",\"8d1c61f0704c4d9ab5f8dfa735247e34\",0], 
        [\"therealenderboss\",\"2194c8c742b0452d9a3ecd3bd1835013\",0]
    ]",
    "mId":0
}
```
## PlayerDetails
```
{
    "type":"playerDetails",
    "data":"c2e675a0-1477-4842-a169-335019da9f40"
}
```
Response
```
{
    "type":"playerResponse",
    "data":"{
        "bids":[{"highestOwn":500,"highestBid":20000,"itemName":"Young Dragon Fragment","auctionId":"6f6c86ec4ef444b79c7d0c4d93ce3e6c","end":"2019-11-25T20:04:39.9410000Z"}],
        "auctions":[{"auctionId":"966b091c3f9842c5b736d7c1be1649e0","highestBid":402500,"itemName":"Super Compactor 3000","end":"2019-12-17T20:21:38.5920000Z"}]
}
```

## ItemDetails
```
{
    "type":"itemDetails",
    "data":"{"name":"Aspect of the End",reforge:18,enchantments:[[37,6]], IconUrl: "https://skyblock-backend.coflnet.com/static/276-0.png"}"
}
```
See [Enchantments](https://github.com/Ekwav/HypixelSkyblock/blob/72690669f317b85329aa7d468d21dbb2f04b2fcc/Data/Enchantments.cs)
for the enum values. The first Element in the index is the type, and the second is its level.

Response
```
"type":"itemResponse",
"data":[{"end":"12:00:00 26.11.2019","price":129000}]

```
Item Prices are returned as `average per hour` or `average per 3 hours` (when more than a week is requested).

## AuctionDetails
```
"type":"auctionDetails",
"data":"2194c8c742b0452d9a3ecd3bd1835013"
```

Respnse
```
"type":"auctionDetailsResponse",
"data":{
    "Uuid":"2194c8c742b0452d9a3ecd3bd1835013",
    "Claimed":false,
    "Count":64,
    "StartingBid":10,
    "Tier":"common",
    "Category":"blocks",
    "ItemName":"Cobblestone",
    "Start":"12:13:00 26.11.2019",
    "End":"13:00:00 26.11.2019",
    "Auctioneer":"8d1c61f0704c4d9ab5f8dfa735247e34",
    "ProfileId":"8d1c61f0704c4d9ab5f8dfa735247e34",
    "Coop":["2194c8c742b0452d9a3ecd3bd1835013","8d1c61f0704c4d9ab5f8dfa735247e34"],
    "Bids":[],
    "AnvilUses":0,
    "Enchantments":[]
}
```

# ItemDetails
Finds item Details and returns them
```
"type":"itemDetails",
"data":"Cobblestone"
```
Response (unfinished)
```
{"type":"itemDetailsReponse",
"data":"{\"Name\":\"Cobblestone\",
    \"AltNames\":null,
    \"Description\":\"§f§lCOMMON\",
    \"IconUrl\":\"https://skyblock-backend.coflnet.com/static/4-0.png\",
    \"Category\":\"blocks\",
    \"Extra\":\"Cobblestone Cobblestone\",
    \"Tier\":\"COMMON\",
    \"MinecraftType\":\"Cobblestone\",
    \"color\":null}","mId":0}
}

```


## Paginated Player auctions
```
{
    "type":"playerAuctions",
    "data":"{uuid:"c2e675a014774842a169335019da9f40",amount:1,offset:2}"
}
```
Response
```
"type":"playerAuctionsResponse",
"data":[{"uuid":"f177ad57aba64d51aa7bffbed5d5abd7","highestBid":383333,"itemName":"Super Compactor 3000","end":"2019-12-18T00:21:23.3130000Z"}]

```

## Paginated Player Bids
```
{
    "type":"playerBids",
    "data":"{uuid:"c2e675a014774842a169335019da9f40",amount:2,offset:2}"
}
```
Response
```
"type":"playerBidsResponse",
"data":"[{"highestOwn":10,"highestBid":10,"itemName":"◆ White Spiral Rune I","uuid":"72cf3a968a404c0a8d3090bb65a551ca","end":"2019-12-26T00:25:29.8750000Z"},{"highestOwn":661,"highestBid":23131,"itemName":"Tarantula Web","uuid":"050c3a119cdf4c5387c077482d58510c","end":"2019-12-26T00:22:35.2780000Z"}]"

```