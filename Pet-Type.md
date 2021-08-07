**Get available pet types**
----
  Returns json data about all created pet types.

* **URL**

  ```/getAvailablePetTypes```

* **Method:**

  `GET`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `[{"_id":"stringId1337", "name":"cat", "imgURL":"cats.com/mika", "__v":0}, ...]`


**Create pet type**
----
  Creates new pet type from name and img URL.

* **URL**

  `/createPetType`

* **Method:**

  `POST`

* **Data Params**

| Attribute | Type   | Required | Description            |
|-----------|--------|----------|------------------------|
| name      | String | YES      | Name of a new pet type |
| imgURL    | String | YES      | Image of type          |

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `[{"_id":"stringId1337", "name":"cat", "imgURL":"cats.com/mika", "__v":0}, ...]`


