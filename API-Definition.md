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

## ItemPrices
```
{
    "type":"itemPrices",
    "data":"{"name":"Aspect of the End",reforge:18,enchantments:[[37,6]]}"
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

## FullSearch
```
{
    "type":"fullSearch",
    "data":"li"
}
```
Response
```
data: "[{"name":"Lion","id":"PET_LION","type":"item","iconUrl":"URL",
{"name":"lik0","id":"35a475f5e5ee4e9eb95fba146e2d868a","type":"player","iconUrl":"URL"},
{"name":"lior","id":"12f1abcc952d46b0915fc6b0a067a73b","type":"player","iconUrl":"URL"},
{"name":"lij_","id":"1a55161fddc34b2990faacf2db198434","type":"player","iconUrl":"URL",
{"name":"Liam","id":"2c8e8bb81a5845b9b023e060a0296e15","type":"player","iconUrl":"URL"}]"
type: "searchResponse"
```

## TrackSearch
Should be called when a search suggestion (from `fullSearch` is selected).
Used to order future search response suggestions.
The values are:
 * `id` the id from `fullSearch`
 * `type` the type from `fullSarch` 
```
{
    type:"trackSearch",
    data:"{"id":"0938d042abba47cfb74db7ad8839f28d","type":"player"}"
}
```
This command doesn't generate a response

## PlayerName
Returns the Name of a player
```
{
    type:"playerName",
    data:"0938d042abba47cfb74db7ad8839f28d"
}
```
Response:
```
{
    type:"nameResponse",
    data:"mar0x"
}
```

## Subscribe
You can subscribe to auction updates. 
```
{
    type:"subscribe",
    data:"uuid"
}
```
* `uuid` is either a player or auctions uuid you want to get updates for

Response
```
{
    type:"subscribeResponse",
    data:"success"
}

{
    type:"updateAuction",
    data:"[... auctionDetails]"
}
```
## Unsubscribe
Inverse of `subscribe` should be executed when updates are no longer needed.
```
{
    type:"unsubscribe",
    data:"uuid"
}
```
Response
```
{
    type:"unsubscribeResponse",
    data:"unsubscribed"
}
```