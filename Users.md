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
    
  `null`

* **API Errors**
    
  `3: ERROR_CREATING_USER`

**Get User**
----
* **URL**

    /users/:id

* **Method**

    `GET`

* **Success Response**

   `{first_name: John,
   last_name: Doe,
   username: johndoe123,
   reputation: 123}`

* **API Errors**
    
  `0: USER_NOT_FOUND`

  `1: ERROR_GETTING_USER`

**Delete User**
----
* **URL**

    /users/:id

* **Method**

    `DELETE`

* **Success Response**
    
  `null`

* **API Errors**
    
  `0: USER_NOT_FOUND`

  `4: ERROR_DELETING_USER`
  