# Get Verses

Retrieves the specified verse(s) from the server

* **URL**

    /verses/:id?until=verseID&version=ABBR

Example: `/verses/2cori.4.16?until=2cori.4.18&version=KJV`

* **Method**

    `GET`

### URL Params
**required** or _optional_

**:id** - Verse id indicating desired verse.

_until_ - Verse id that, when present, tells the server to produce all verses between `id` and `until` (inclusive), instead of defaulting to just `id`. The passage of scripture will not wrap from one chapter to another. For instance, the call `/verses/2timo.2.15?until=2timo.3.17` is effectively the same as `/verses/2timo.2.15?until=2timo.2.26` in that it will return 2 Timothy 2:15-26 instead of starting into 2 Timothy 3. Consequently, you cannot get passages of scripture that cross from one book into another.

_version_ - Bible version abbreviation that determines the translation verses will be pulled from. If not specified, defaults to the version the user specified as their favorite. If the user specific favorite is not specified, it defaults to ESV.

### Potential Responses

`verses/job.1.21`

Response:

    `{count: 1,
      verses: [
          {version: "ESV",
           book: "Job",
           chapter: 1,
           verse: 21, 
           text: "And said, Naked came I out of my mother's womb, and naked shall I return thither: the Lord gave, and the Lord hath taken away; blessed be the name of the Lord.",
           tags: [
               {Tag Object},
               {Tag Object}, 
               {Tag Object}
           ]}
      ]}`

`verses/isaia.53.4?until=isaia.53.6`

Response:

    `{count: 3,
      verses: [
          {version: "ESV",
           book: "Isaiah",
           chapter: 53,
           verse: 4, 
           text: "Surely our griefs He Himself bore, And our sorrows He carried; Yet we ourselves esteemed Him stricken, Smitten of God, and afflicted.",
           tags: [
               {Tag Object},
               {Tag Object}, 
               {Tag Object}
           ]},
          {version: "ESV",
           book: "Isaiah",
           chapter: 53,
           verse: 5, 
           text: "But He was pierced through for our transgressions, He was crushed for our iniquities; The chastening for our well-being fell upon Him, And by His scourging we are healed.",
           tags: [
               {Tag Object},
               {Tag Object}, 
               {Tag Object}
           ]},
          {version: "ESV",
           book: "Isaiah",
           chapter: 53,
           verse: 6, 
           text: "All of us like sheep have gone astray, Each of us has turned to his own way; But the Lord has caused the iniquity of us all To fall on Him.",
           tags: [
               {Tag Object},
               {Tag Object}, 
               {Tag Object}
           ]}
      ]}`

`verses/songo.8.4?version=NASB`

Response:

    `{count: 1,
      verses: [
          {version: "NASB"
           book: "Song of Solomon",
           chapter: 8,
           verse: 4, 
           text: "I want you to swear, O daughters of Jerusalem, Do not arouse or awaken my love Until she pleases.",
           tags: [
               {Tag Object},
               {Tag Object}, 
               {Tag Object}
           ]}
      ]}`

`verses/revel.3.19?until=revel.4.8&version=KJV`

Response:

    `{count: 4,
      verses: [
          {version: "KJV",
           book: "Revelation",
           chapter: 3,
           verse: 19, 
           text: "Behold, I stand at the door, and knock: if any man hear my voice, and open the door, I will come in to him, and will sup with him, and he with me.",
           tags: [
               {Tag Object},
               {Tag Object}, 
               {Tag Object}
           ]},
          {version: "KJV",
           book: "Revelation",
           chapter: 3,
           verse: 20, 
           text: "Behold, I stand at the door, and knock: if any man hear my voice, and open the door, I will come in to him, and will sup with him, and he with me.",
           tags: [
               {Tag Object},
               {Tag Object}, 
               {Tag Object}
           ]},
          {version: "KJV",
           book: "Revelation",
           chapter: 3,
           verse: 21, 
           text: "To him that overcometh will I grant to sit with me in my throne, even as I also overcame, and am set down with my Father in his throne.",
           tags: [
               {Tag Object},
               {Tag Object}, 
               {Tag Object}
           ]},
          {version: "KJV",
           book: "Revelation",
           chapter: 3,
           verse: 22, 
           text: "He that hath an ear, let him hear what the Spirit saith unto the churches.",
           tags: [
               {Tag Object},
               {Tag Object}, 
               {Tag Object}
           ]}
        ]}`

**Toggle Verse Topic**
----
* **URL**

    /verses/:id

* **Method**

    `POST`

* **Data Params**

`:id`- Verse id indicating which verse to tag (or untag)

`topic` - Topic id indicating the topic for which to toggle the tag.

* **Success Response**

    * **Content:** 
     `{error: Null}`

* **Error Response:**

    * **Content:** 
      `{error: "NOT_AUTHORIZED"}`