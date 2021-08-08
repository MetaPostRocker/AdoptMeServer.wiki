**Create user**
----
  Registers new user with unique username.

***URL***

  `/createUser`

***Method***

  `POST`

***Data Params***

| Attribute | Type     | Required | Description                                                                   |
|-----------|----------|----------|-------------------------------------------------------------------------------|
| firstname | String   | YES      | FN of the user                                                                |
| lastname  | String   | YES      | LN of the user                                                                |
| username  | String   | YES      | Unique username                                                               |
| password  | String   | YES      | PW of the user                                                                |
| location  | Location | YES      | See [Location](https://github.com/MetaPostRocker/AdoptMeServer/wiki/Location) |

***Success Response***

  * _Code: 201 Created_ <br />

***Error Response:***

  * _Code: 403 Forbidden_ <br />
    _Content:_ `"msg" : "User with username '<your username>' already exists"`

**Login**
----
  Authenticates user and returns two [Tokens](https://github.com/MetaPostRocker/AdoptMeServer/wiki/Token)

***URL***

  `/login`

***Method***

  `POST`

***Data Params***

| Attribute | Type   | Required |
|-----------|--------|----------|
| username  | String | YES      |
| password  | String | YES      |

***Success Response***

  * _Code: 200_ <br />
    _Content:_
    ```
    {
      "refreshToken": "yourRefreshTokenString",
      "accessToken": "yourAccessTokenString",
      "_id": "StringUserId",
      "firstname": "Jujunya",
      "lastname": "Ejik",
      "username": "rockstar"
    }
    ```

***Error Response:***

  * _Code: 403 Forbidden_ <br />
    _Content:_ `"msg" : "Incorrect password"`

  * _Code: 403 Forbidden_ <br />
    _Content:_ `"msg" : "User with username '<provided username>' doesn't exist"`


**Logout**
----
  Logout user and invalidate Refresh token.

***URL***

  `/logout`

***Method***

  `POST`

***Data Params***

| Attribute | Type   | Required | Description        |
|-----------|--------|----------|--------------------|
| token     | String | YES      | Your Refresh Token |

***Success Response***

  * _Code: 204 No Content_ <br />
