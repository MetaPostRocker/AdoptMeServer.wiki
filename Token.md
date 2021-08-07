API uses [JWT](https://jwt.io/introduction) tokens for authentication. When you register a user you receive two tokens: access token and refresh token (basically two Strings).

**Access token**
----
Whenever the user wants to access a protected route or resource, the user agent should send the JWT, typically in the Authorization header using the Bearer schema. The content of the header should look like the following:

`Authorization: Bearer <token>`

The access token is valid for 10 minutes after creation.

***Error Response:***

  * _Code: 401 Unauthorized_ <br />
    _msg: "Token isn't provided"_

  * _Code: 403 Forbidden_ <br />
    _msg: "Invalid token"_

**Refresh token**
----
In order to create a new valid access token you can `POST /refreshToken` and pass `token : <your refresh token>` as an attribute.

***Success Response:***

  * _Code: 200_ <br />
    _Content:_ `{ accessToken : "Your new access token" }`
 
***Error Response:***

  * _Code: 401 Unauthorized_ <br />
    Refresh token isn't provided or isn't registered

  * _Code: 403 Forbidden_ <br />
    Refresh token is invalid

