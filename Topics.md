**Get Topics**
Retrieves a Topic Object for every defined topic
----
* **URL**

    /topics/

* **Method**

    `GET`

* **Success Response**

    * **Content:** 
     `{topics: [[Topic Object], [Topic Object], [Topic Object]]}`

* **Error Response:**

    * **Content:** 
      `{error: "NOT_AUTHORIZED"}`

**Get Specific Topic**
Retrieves a specific topic by the specified topic id
----
* **URL**

    /topics/:id

* **Method**

    `GET`

* **URL Params**

  `id` - Topic id

* **Success Response**

    * **Content:** 
     `{topic: [Topic Object]}`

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