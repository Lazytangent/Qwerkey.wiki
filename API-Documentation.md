# API Documentation

Qwerkey's API is organized around ReST. Our API has predictable resource oriented URLs, accepts JSON-encoded request bodies, return JSON-encoded responses, and uses standard HTTP response codes and verbs.

API routes are not user-facing and should only be used by developers.

## Session Routes

#### `GET /api/auth`

Returns the user object if the user ID stored in the session is valid. Otherwise, it returns a 401 with a message of "Unauthorized."

#### `POST /api/auth/login`

Returns the user object if the user provided credentials that match a user in the database.

#### `GET /api/auth/logout`

Returns a message of `"User logged out"` on successful logout.

#### `POST /api/auth/signup`

Returns the new user object if the user provided all the required information to create a new user account.

## Posts Routes

#### `GET /api/posts`

Returns either the first 20 posts or the 20 posts on the page specified in the query string.

Possible query parameters are:

* `page`
* `community_name`

#### `POST /api/posts`

Returns the newly created post object if the form was successfully validated.

#### `GET /api/posts/<int:post_id>`

Returns the single post.

#### `PUT /api/posts/<int:post_id>`

Returns the updated post if the form was successfully validated.

#### `DELETE /api/posts/<int:post_id>`

Returns the first 20 posts if the specified post was successfully deleted.

#### `DELETE /api/post_images/<int:post_images_id>`

Returns the updated post if the image was successfully removed from the database.

## Comments Routes

#### `POST /api/posts/<int:post_id>/comments`

Returns the updated post object that contains the new comment if the comment passed validation.

#### `PUT /api/comments/<int:comment_id>`

Returns the updated post object that contains the updated comment if the comment passed validation.

#### `DELETE /api/comments/<int:comment_id>`

Returns the updated post object that contained the old comment if the comment was successfully deleted.

## Retailer Reviews Routes

#### `POST /api/retailers/<int:retailer_id>/ratings`

Returns the updated retailer object that the rating was created on if the rating passed validation successfully.

#### `PUT /api/retailers/<int:retailer_id>/ratings/<int:rating_id>`

Returns the updated retailer object that the rating was on if the rating passed validation successfully.

#### `DELETE /api/retailers/<int:retailer_id>/ratings/<int:rating_id>`

Returns the updated retailer object that the rating was originally on if the rating was successfully deleted.

## Search Routes

#### `GET /api/search`

Returns the first 5 posts, comments, and retailers that match the search query in the query string.

Possible query parameters are:

* `query`
* `type`
* `field`
* `city`
* `state`

---

# Bonus Routes

## Communities Routes

#### `GET /api/communities`
#### `GET /api/communities/popular`
#### `GET /api/communities/<int:community_id>`

## Tags Routes

## Post Ratings Routes

## Comment Ratings Routes

## Meetups Routes

## Messages Routes

## Retailers Routes

#### `GET /api/retailers`
#### `GET /api/retailers/<int:retailer_id>`
