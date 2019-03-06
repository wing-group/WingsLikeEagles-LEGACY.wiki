**Get Access Token**
----
* **URL**

    /users/autheticate

* **Method**

    `POST`
* **Data Params**

  `email: ` - The user's email

  `password: ` - The user's password 

* **Success Response**

    * **Content:** 
      `{error: "NONE", access_token: "8fja02O3kdkamG0qw9r9q"}`

* **Error Response:**

    * **Content:** 
      `{error: "INVALID_PASSWORD"}`