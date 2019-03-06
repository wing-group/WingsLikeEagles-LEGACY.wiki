**Query Verses**
----
* **URL**

    /verses/

* **Method**

    `GET`

* **URL Params**

  `tag:`- Get verses tagged with the specified tag

* **Success Response**

    * **Content:** 
     `{verses: [[Verse Object], [Verse Object], [Verse Object]]}`

* **Error Response:**

    * **Content:** 
      `{error: "NOT_AUTHORIZED"}`

**Get A Verse**
----
* **URL**

    /verses/:id

* **Method**

    `GET`

* **Success Response**

    * **Content:** 
     `{book: REV,
       chapter: 3,
       verse: 20, 
       content: "See! I stand at the door and knock. If anyone hears my voice and opens the door, I will come in to him and eat with him, and he with me.",
       tags: [[Tag Object], [Tag Object], [Tag Object]]}`

* **Error Response:**

    * **Content:** 
      `{error: "NOT_AUTHORIZED"}`