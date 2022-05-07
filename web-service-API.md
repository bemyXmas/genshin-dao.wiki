## Overview
RainbowSixSeige API is a JSON-based API that can be used to search a list of characters and weapons in Genshin Impact.



## Common Components

### Common Request Header
content-type: application/json


### Status Code
| Status Code | Meaning | Description  |
|---|---|---|
| 200 | OK | Request Successfully granted. |
| 201 | Created | Request successfully granted, and a new characters/weapons were created |
| 400 | Bad Request | Your Request contains an error. |
| 404 | Not Found | The data could not be obtained. |
| 500 | Internal Server Error | Your request could not be processed due to an internal server problem. |


## Genshin Impact API

* Request: GET /api/GenshinImpact/Characters
* Header: 
content-type: application/json


* Response: status code 200
* Body
```
{
  "Characters": [
    {
      "id": 1,
      "name": "Albedo",
      "stars": "5-Stars",
      "weapon-type": "	Sword",
    },
    ...
    ]
}
```

* Example Response:
```
{ 
  "Characters": [
    {
      "id": Integer,
      "name": String,
      "stars": String,
      "weapon-type": String
    }
  ]
}
```

### Get Characters by id

* Request: 
GET /api/GenshinImpact/Characters/id/{id}

* Parameter: id (integer): identifier number of Character.
* Response: status code 200
* Body
```
{
  "Character": 
    {
      "id": 1,
      "name": "Albedo",
      "stars": "5-Stars",
      "weapon-type": "	Sword",
    }
}
```
* Example Response:
```
{ 
  "Character": [
    {
      "id": Integer,
      "name": String,
      "side": String,
      "talent": String
    }
  ]
}
```