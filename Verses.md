**Query Verses**
----
* **URL**

    /verses/

* **Method**

    `GET`

* **URL Params**

  `topic:`- Get verses tagged with the specified topic

* **Success Response**

    * **Content:** 
     `{error: verses: [[Verse Object], [Verse Object], [Verse Object]]}`

* **Error Response:**

    * **Content:** 
      `{error: "NOT_AUTHORIZED"}`

**Get Verse**
----
* **URL**

    /verses/:id

* **Method**

    `GET`

* **Success Response**

    * **Content:** 
     `{error: Null,
       book: REV,
       chapter: 3,
       verse: 20, 
       content: "See! I stand at the door and knock. If anyone hears my voice and opens the door, I will come in to him and eat with him, and he with me.",
       tags: [[Tag Object], [Tag Object], [Tag Object]]}`

* **Error Response:**

    * **Content:** 
      `{error: "NOT_AUTHORIZED"}`

**Toggle Verse Topic**
----
* **URL**

    /verses/:id/topic

* **Method**

    `POST`

* **Data Params**
  
  `topic`- The topic to toggle on the verse

* **Success Response**

    * **Content:** 
     `{error: Null}`

* **Error Response:**

    * **Content:** 
      `{error: "NOT_AUTHORIZED"}`