**Create User**
----
* **URL**

    /users/

* **Method**

    `POST`

* **Data Params**

    `first_name` - The first name of the new user

    `last_name` - The last name of the new user

    `email` - The email of the new user    

    `username` - The username of the new user

    `password` - The password of the new user

* **Success Response**

    * **Content:** `{error: Null}`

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
       last_name: Doe,
       username: johndoe123,
       reputation: 123}`

* **Error Response:**

    * **Content:** `{error: "USER_NOT_FOUND"}`

**Delete User**
----
* **URL**

    /users/:id

* **Method**

    `DELETE`

* **Success Response**

    * **Content:** 
       `{error: NONE}`

* **Error Response:**

    * **Content:** 
      `{error: "USER_NOT_FOUND"}`
    
    * **Content:**
      `{error: "NOT_AUTHORIZED"}`