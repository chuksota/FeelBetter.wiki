![](https://github.com/chuksota/FeelBetter/blob/main/images/FeelBetter.png)
# Users
`GET api/users/:id`
`POST api/users`

# Feeds 
`GET /api/feeds`
  * Gets all of the sources that a user has followed.

`POST /api/feeds`
* Allows the user to create new Feeds

`PUT /api/feeds`
* Allows users to edit the name of feed

`DELETE /api/feeds/:id`
* Allows users to delete a feed, or unfollow a source in a feed.

# Boards
`GET /api/board/:id`
* Allows a user to look at all of the articles associated with that 

`POST /api/board/:id`
* Allows the user to add articles to a specific board

`DELETE /api/board/:id`
* Allows the user to remove an article from a specific board. 

# Sources
`GET /api/sources/:id`
* Allows the user to see all of the articles from a certain source.

# Categories
`GET /api/categories/:id`
* Allows the user to see all of the articles from a specific category