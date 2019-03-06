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