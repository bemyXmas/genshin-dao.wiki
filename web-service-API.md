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

### Genshin Impact Characters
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
      "weapon-type": "Sword",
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
      "stars": String,
      "weapon-type": String
    }
  ]
}
```

### Get Characters by name

* Request: 
GET /api/GenshinImpact/Characters/name/{name}

* Parameter: name (string): name of Character.
* Response: status code 200
* Body
```
{
  "Character": 
    {
      "id": 1,
      "name": "Albedo",
      "stars": "5-Stars",
      "weapon-type": "Sword",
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
      "stars": String,
      "weapon-type": String
    }
  ]
}
```

### Add Character
* Request: POST /api/GenshinImpact/add_character
* Parameter:
```
id (Integer): identifier id of the character.
character_name (String): identifier name of the character.
stars (String): stars of the character.
weapon-type (String): weapon-type of the character.
```
* Response: status code 201
* Body
```
{"message": "Added Character successfully!"}
```
* Example Response:
```
{"message": "String"}
```

### Update Character 
* Request: PUT /api/GenshinImpact/characters
* Parameter:
```
character_name (String): identifier name of the character.
```
* Response: status code 201
* Body
```
{"message": "Update Character name successfully!"}
```
* Example Response:
```
{"message": "String"}
```

### Delete Character 
* Request: DELETE /api/GenshinImpact/characters/id/{id}
* Parameter:
```
id (Integer): identifier id of the character.
```
* Response: status code 201
* Body
```
{"message": "Deleted Character successfully!"}
```
* Example Response:
```
{"message": "String"}
```


### Genshin Impact Characters
* Request: GET /api/GenshinImpact/Weapons
* Header: 
content-type: application/json


* Response: status code 200
* Body
```
{
  "Weapons": [
    {
      "id": 1,
      "name": "Wolf's Gravestone",
      "main-stats": 608,
      "sub-stats" ATK 49.6%,
      "stars": "5-Stars",
      "weapon-type": "Claymore",
    },
    ...
    ]
}
```

* Example Response:
```
{ 
  "Weapons": [
    {
      "id": Integer,
      "name": String,
      "main-stats": Integer,
      "sub-stats" String,
      "stars": String,
      "weapon-type": String
    }
  ]
}
```

### Get Weapons by id

* Request: 
GET /api/GenshinImpact/Weapons/id/{id}

* Parameter: id (integer): identifier number of Weapons.
* Response: status code 200
* Body
```
{
  "Weapons": 
    {
      "id": 1,
      "name": "Wolf's Gravestone",
      "main-stats": 608,
      "sub-stats" ATK 49.6%,
      "stars": "5-Stars",
      "weapon-type": "Claymore",
    }
}
```
* Example Response:
```
{ 
  "Weapons": [
    {
      "id": Integer,
      "name": String,
      "main-stats": Integer,
      "sub-stats" String,
      "stars": String,
      "weapon-type": String
    }
  ]
}
```

### Get Weapons by name

* Request: 
GET /api/GenshinImpact/Weapons/name/{name}

* Parameter: name (string): name of Weapons.
* Response: status code 200
* Body
```
{
  "Weapons": 
    {
      "id": 1,
      "name": "Wolf's Gravestone",
      "main-stats": 608,
      "sub-stats" ATK 49.6%,
      "stars": "5-Stars",
      "weapon-type": "Claymore",
    }
}
```
* Example Response:
```
{ 
  "Weapons": [
    {
      "id": Integer,
      "name": String,
      "main-stats": Integer,
      "sub-stats" String,
      "stars": String,
      "weapon-type": String
    }
  ]
}
```

### Add Weapons
* Request: POST /api/GenshinImpact/add_weapon
* Parameter:
```
id (Integer): identifier id of the weapon.
weapon_name (String): identifier name of the weapon.
stars (String): stars of the weapon.
weapon-type (String): weapon-type of the weapon.
```
* Response: status code 201
* Body
```
{"message": "Added weapon successfully!"}
```
* Example Response:
```
{"message": "String"}
```

### Update weapon
* Request: PUT /api/GenshinImpact/weapons
* Parameter:
```
weapon_name (String): identifier name of the weapon.
```
* Response: status code 201
* Body
```
{"message": "Update weapon name successfully!"}
```
* Example Response:
```
{"message": "String"}
```

### Delete weapon
* Request: DELETE /api/GenshinImpact/weapons/id/{id}
* Parameter:
```
id (Integer): identifier id of the weapon.
```
* Response: status code 201
* Body
```
{"message": "Deleted weapon successfully!"}
```
* Example Response:
```
{"message": "String"}
```