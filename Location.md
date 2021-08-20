**Get available locations**
----
  Returns json data about all created locations.

***URL***

  `/getAvailableLocations`

***Method***

  `GET`

***Success Response***

  * _Code: 200_ <br />
    _Content:_ `[{"_id":"locationStringId", "name":"Tashkent"}, ...]`


**Create location**
----
  Creates new location from name and coordinates.

***URL***

  `/createLocation`

***Method***

  `POST`

***Data Params***

| Attribute | Type   | Required | Description           |
|-----------|--------|----------|-----------------------|
| name      | String | YES      | Location name         |
| longitude | Number | NO       | Floating point number |
| latitude  | Number | NO       | Floating point number |

***Success Response***

  * _Code: 200_ <br />
    _Content:_ `{"_id":"locationStringId", "name":"Tashkent", "longitude":69.240562, "latitude":41.311081}`


