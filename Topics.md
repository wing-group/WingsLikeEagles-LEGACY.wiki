**Query Topics**
----
* **URL**

    /topics/

* **Method**

    `GET`

* **URL Params**

  `query`(optional)- Get topics matching a search term

* **Success Response**

    * **Content:** 
     `{topics: [[Topic Object], [Topic Object], [Topic Object]]}`

* **Error Response:**

    * **Content:** 
      `{error: "NOT_AUTHORIZED"}`

**Create Topic**
----
* **URL**

    /topics/

* **Method**

    `POST`

* **Data Params**

  `topic_name`- The name of the topic

  `topic_description` - An _optional_, short description

  `topic_color` - The color of the topic

* **Success Response**

    * **Content:** 
     `{error: Null}`

* **Error Response:**

    * **Content:** 
      `{error: "NOT_AUTHORIZED"}`

**Delete Topic**
----
* **URL**

    /topics/:id/

* **Method**

    `DELETE`

* **Success Response**

    * **Content:** 
     `{error: Null}`

* **Error Response:**

    * **Content:** 
      `{error: "NOT_AUTHORIZED"}`