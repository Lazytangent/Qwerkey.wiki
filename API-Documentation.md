# API Documentation

Qwerkey's API is organized around ReST. Our API has predictable resource oriented URLs, accepts JSON-encoded request bodies, return JSON-encoded responses, and uses standard HTTP response codes and verbs.

API routes are not user-facing and should only be used by developers.

## Session Routes

#### `GET /api/auth`
#### `POST /api/auth/login`
#### `GET /api/auth/logout`
#### `POST /api/auth/signup`

## Posts Routes

#### `GET /api/posts`
#### `POST /api/posts`
#### `GET /api/posts/<int:post_id>`
#### `PUT /api/posts/<int:post_id>`
#### `DELETE /api/posts/<int:post_id>`
#### `DELETE /api/post_images/<int:post_images_id>`

## Comments Routes

#### `POST /api/posts/<int:post_id>/comments`
#### `PUT /api/comments/<int:comment_id>`
#### `DELETE /api/comments/<int:comment_id>`

## Retailer Reviews Routes

#### `POST /api/retailers/<int:retailer_id>/ratings`
#### `PUT /api/retailers/<int:retailer_id>/ratings/<int:rating_id>`
#### `DELETE /api/retailers/<int:retailer_id>/ratings/<int:rating_id>`

## Search Routes

#### `GET /api/search`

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
