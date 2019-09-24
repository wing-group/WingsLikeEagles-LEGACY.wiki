**Get Profile Information**
----
* **URL**

    /me

* **Method**

    `GET`

* **Success Response**

    * **Content:** 
     `{first_name: "John",
       last_name: "Doe",
       username: "johndoe123",
       reputation: 123}`

* **Error Response:**

    * **Content:** `{error: "NOT_AUTHORIZED"}`

**Delete Account**
----
* **URL**

    /me/delete_account

* **Method**

    `POST`

* **Success Response**

    * **Content:** 
     `{error: Null}`

* **Error Response:**

    * **Content:** 
      `{error: "NOT_AUTHORIZED"}`

**Change Password**
----
* **URL**

    /me/change_password

* **Method**

    `PATCH`

* **Data Params**

  `old_password`- User's old password

  `new_password` - The user's new password

* **Success Response**

    * **Content:** 
     `{error: Null}`

* **Error Response:**

    * **Content:** 
      `{error: "NOT_AUTHORIZED"}`