**Get available pet types**
----
  Returns json data about all created pet types.

***URL***

  `/getAvailablePetTypes`

***Method***

  `GET`

***Success Response***

  * _Code: 200_ <br />
    _Content:_ `[{"_id":"stringId1337", "name":"cat", "imgURL":"cats.com/mika", "__v":0}, ...]`


**Create pet type**
----
  Creates new pet type from name and img URL.

***URL***

  `/createPetType`

***Method***

  `POST`

***Data Params***

| Attribute | Type   | Required | Description            |
|-----------|--------|----------|------------------------|
| name      | String | YES      | Name of a new pet type |
| imgURL    | String | YES      | Link to an animal pic  |

***Success Response***

  * _Code: 200_ <br />
    _Content:_ `{"_id":"stringId1337", "name":"cat", "imgURL":"cats.com/mika", "__v":0}`


