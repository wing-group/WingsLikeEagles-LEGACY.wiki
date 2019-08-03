**Get a Verse**
----
Retrieves the specified verse from the server
* **URL**

    /verses/:id

* **Method**

    `GET`

* **URL Params**

  `id:`- Verse id indicating desired verse

* **Success Response**

    * **Content:** 
     `{book: REV,
       chapter: 3,
       verse: 20, 
       content: "See! I stand at the door and knock. If anyone hears my voice and opens the door, I will come in to him and eat with him, and he with me.",
       tags: [
          [Tag Object],
          [Tag Object], 
          [Tag Object]
       ]}`

**Get Section of Verses**
----
Retrieves a passage of scripture starting and ending with the specified verses

(Section will not exceed chapter 
* **URL**

    /verses/:id&:until

* **Method**

    `GET`

* **URL Params**

  `id:`- Verse id indicating first verse in range

  `until:` - Verse id indicating last verse in range

* **Success Response**

    * **Content:** 
     `[{book: REV,
       chapter: 3,
       verse: 20, 
       content: "See! I stand at the door and knock. If anyone hears my voice and opens the door, I will come in to him and eat with him, and he with me.",
       tags: [[Tag Object], [Tag Object], [Tag Object]]},
       {book: REV,
       chapter: 3,
       verse: 21, 
       content: "Whatever this verse is.",
       tags: [[Tag Object], [Tag Object], [Tag Object]]}]
`

* **Error Response:**

    * **Content:** 
      `{error: "NOT_AUTHORIZED"}`

**Get Verses by Topic id**
----
* **URL**

    /verses/topic/:id

* **Method**

    `GET`

* **URL Params**

  `id:`- Topic id associated with desired verses

* **Success Response**

    * **Content:** 
     `{verses: [[Verse Object], [Verse Object], [Verse Object]]}`

* **Error Response:**

    * **Content:** 
      `{error: "NOT_AUTHORIZED"}`

**Toggle Verse Topic**
----
* **URL**

    /verses/topic/:id

* **Method**

    `POST`

* **Data Params**
  
  `id:`- The topic to toggle on the verse

* **Success Response**

    * **Content:** 
     `{error: Null}`

* **Error Response:**

    * **Content:** 
      `{error: "NOT_AUTHORIZED"}`