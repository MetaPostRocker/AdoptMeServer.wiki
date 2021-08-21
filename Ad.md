**Get all ads**
----
  Returns json data about all existing ads.

***URL***

  `/getAllAds`

***Method***

  `GET`

***Success Response***

  * _Code: 200_ <br />
    _Content:_ 
   ```
      [{
          "is_fav":false, 
          "_id":"adStringId", 
          "name":"petName", 
          "type": Pet Type, 
          "sex":true, 
          "age":12, 
          "weight":12, 
          "info":"PetInfo", 
          "location":Location Type
       },...]
   ```

**Get user ads**
----
  Returns json data about user ads if authenticated. You have to pass access token. See [Token](https://github.com/MetaPostRocker/AdoptMeServer/wiki/Token).

***URL***

  `/getUserAds`

***Method***

  `GET`

***Success Response***

  * _Code: 200_ <br />
    _Content:_ 
   ```
      [{
          "is_fav":false, 
          "_id":"adStringId", 
          "name":"petName", 
          "type": Pet Type, 
          "sex":true, 
          "age":12, 
          "weight":12, 
          "info":"PetInfo", 
          "location":Location Type
       },...]
   ```

***Error Response:***

  * _Code: 401 Unauthorized_ <br />
    _Content:_ `"Token isn't provided"`

  * _Code: 403 Forbidden_ <br />
    _Content:_ `"Invalid token"`


**Create ad**
----
  Creates new ad of authorized user. You have to pass access token. See [Token](https://github.com/MetaPostRocker/AdoptMeServer/wiki/Token).

***URL***

  `/createAd`

***Method***

  `POST`

***Data Params***

| Attribute | Type          | Required | Description                                                                   |
|-----------|---------------|----------|-------------------------------------------------------------------------------|
| name      | String        | YES      | Pet name                                                                      |
| type      | Pet Type      | YES      | See [Pet Type](https://github.com/MetaPostRocker/AdoptMeServer/wiki/Pet-Type) |
| sex       | Boolean       | YES      | true if male                                                                  |
| age       | Number        | YES      | Age of your pet                                                               |
| weight    | Number        | YES      | Weight of your pet                                                            |
| info      | String        | YES      | Basic info provided about pet                                                 |
| location  | Location Type | YES      | See [Location](https://github.com/MetaPostRocker/AdoptMeServer/wiki/Location) |

***Success Response***

  * _Code: 201 Created_ <br />

***Error Response:***

  * _Code: 401 Unauthorized_ <br />
    _Content:_ `"Token isn't provided"`

  * _Code: 403 Forbidden_ <br />
    _Content:_ `"Invalid token"`


