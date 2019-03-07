**Query Tags**
----
* **URL**

    /tags/

* **Method**

    `GET`

* **URL Params**

  `query`(optional)- Get tags matching a search term

* **Success Response**

    * **Content:** 
     `{tags: [[Tag Object], [Tag Object], [Tag Object]]}`

* **Error Response:**

    * **Content:** 
      `{error: "NOT_AUTHORIZED"}`

**Create Tag**
----
* **URL**

    /tags/

* **Method**

    `POST`

* **Data Params**

  `tag_name`- The name of the tag

  `tag_color` - The color of the tag

* **Success Response**

    * **Content:** 
     `{error: Null}`

* **Error Response:**

    * **Content:** 
      `{error: "NOT_AUTHORIZED"}`

**Delete Tag**
----
* **URL**

    /tags/:id/

* **Method**

    `DELETE`

* **Success Response**

    * **Content:** 
     `{error: Null}`

* **Error Response:**

    * **Content:** 
      `{error: "NOT_AUTHORIZED"}`