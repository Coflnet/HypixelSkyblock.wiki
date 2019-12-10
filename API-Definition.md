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
    "data":"kla"
}
```
Response:
```
{
    "type":"searchResponse",
    "data":"[
        {\"title\":\"klassic\",\"icon\":\"b11b37fd-67f4-487f-ab78-2964cef801fa\",\"type\":\"player\"},
        {\"title\":\"klas\",\"icon\":\"b191cb21-6add-42bf-be71-d0f383ba2f94\",\"type\":\"player\"},
        {\"title\":\"klam\",\"icon\":\"5f1c4b27-5ffd-45f3-8f69-27b3f8692f50\",\"type\":\"player\"},
        {\"title\":\"klauer\",\"icon\":\"c2e675a0-1477-4842-a169-335019da9f40\",\"type\":\"player\"},
        {\"title\":\"klaeffer\",\"icon\":\"142ed367-daf1-464c-9b3c-98fac888f6c0\",\"type\":\"player\"}]"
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
