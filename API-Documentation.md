# Users
`GET api/users/:id`
`POST api/users`

# Feeds 
`GET /api/profile/feeds`
  * Gets all of the sources that a user has followed.

`POST /api/profile/feeds`
* Allows the user to create new Feeds

`PUT /api/profile/feeds`
* Allows users to edit the name of feed

`DELETE /api/profile/feeds/:id`
* Allows users to delete a feed, or unfollow a source in a feed.

# Boards
`GET /api/profile/board/:id`
* Allows a user to look at all of the articles associated with that 

`POST /api/profile/board/:id`
* Allows the user to add articles to a specific board

`DELETE /api/profile/board/:id`
* Allows the user to remove an article from a specific board. 

# Sources
`GET /api/profile/sources/:id`
* Allows the user to see all of the articles from a certain source.
