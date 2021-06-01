## `/`
This page will display the landing page 
* `GET /`

##  `/:id`

This page will display all of the users feeds, bookmarks, and boards.
* `GET /#`

## `/#/feed/:id`
This will display all of the articles in a source with a feed the user is following.
* `GET /feed/:id`

## `/#/boards/:id`
This will display all of the articles within a board that the user has chosen.

## `/#/sources/:id`
This will display all of the articles within a source while the user is looking through them.
* `GET /#/sources/:id`

## `/#/category/:id`
This will display all of the relevant articles within a certain category.
* `GET /#/category/:id`