**Create User**
----
* **URL**

    /users/create

* **Method**

    `POST`

* **Data Params**

    `first_name` - The first name of the new user

    `last_name` - The last name of the new user

    `username` - The username of the new user

    `password` - The password of the new user

* **Success Response**

    * **Content:** `{error: null}`

* **Error Response:**

    * **Content:** `{error: "USERNAME_TAKEN"}`

    OR

    * **Content:** `{error: "EMPTY_FIELD"}`

**Get User**
----
* **URL**

    /users/:id

* **Method**

    `GET`

* **Success Response**

    * **Content:** 

     `{first_name: John,
       last_name: Doe}`

* **Error Response:**

    * **Content:** `{error: "USERNAME_TAKEN"}`

    OR

    * **Content:** `{error: "EMPTY_FIELD"}`

      

