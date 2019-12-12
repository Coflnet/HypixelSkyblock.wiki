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
        \"bids\":[],
        \"auctions\":[{\"uuid\":\"...\",...}]
}
```

## ItemDetails
```
{
    "type":"itemDetails",
    "data":"{\"name\":\"Aspect of the End\"}"
}
```
Response
```
{
    "type":"itemResponse",
    "data":"{
        \"prices\":[{\"timestamp\":\"12:56:13 26.11.2019\",\"price\":129000}]
}
```
