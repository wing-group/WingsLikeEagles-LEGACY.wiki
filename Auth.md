**Get Access Token**
----
* **URL**

    /auth

* **Method**

    `POST`
* **Data Params**

  `email: ` - The user's email

  `password: ` - The user's password 

* **Success Response**

    * **Content:** 
      `{error: Null}`

* **Error Response:**

    * **Content:** 
      `{error: "INVALID_PASSWORD"}`

    OR 

    * **Content:**
      `{error: "EMAIL_NOT_FOUND"}`