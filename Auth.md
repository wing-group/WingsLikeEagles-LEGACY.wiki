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
    * **Code:**
      **400**
    * **Content:** 
      `{error: Null}`

* **Error Response:**
    * **Code:**
      **401**
    * **Content:** 
      `Invalid Password`

    OR 
    * **Code:**
      **401**
    * **Content:**
      `{error: "EMAIL_NOT_FOUND"}`