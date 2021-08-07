API uses JWT tokens for authentication. When you register a user you receive two tokens: access token and refresh token (basically two Strings).

## Access token
----
Whenever the user wants to access a protected route or resource, the user agent should send the JWT, typically in the Authorization header using the Bearer schema. The content of the header should look like the following:

`Authorization: Bearer <token>`

The access token is valid for 10 minutes after creation.

## Refresh token
----

