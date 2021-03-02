<p align="center">
    <img src="./Qwerkey.png" />
</p>

## `Users`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`username` | string | not null, unique
`email` | string | not null, unique
`hashed_password` | string | not null
`created_at` | string | not null, default = CURRENT_TIMESTAMP

## `Posts`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`user_id` | integer | not null, foreign key
`community_id` | integer | not null, foreign key
`title` | string | not null
`body` | text | nullable
`created_at` | timestamp | not null, default = CURRENT_TIMESTAMP
`updated_at` | timestamp | not null, default = CURRENT_TIMESTAMP

## `Post_Images`

Column Name | Data Type | Details
----------- | --------- | -------
`id`
`post_id`
`image_url`
`created_at`
`updated_at`

## `Post_Ratings`

Column Name | Data Type | Details
----------- | --------- | -------
`id`
`user_id`
`post_id`
`rating`
`created_at`
`updated_at`

## `Post_Tags`

Column Name | Data Type | Details
----------- | --------- | -------
`id`
`post_id`
`tag_id`
`created_at`
`updated_at`

## `Tags`

Column Name | Data Type | Details
----------- | --------- | -------
`id`
`name`
`description`
`created_at`
`updated_at`

## `Communities`

Column Name | Data Type | Details
----------- | --------- | -------
`id`
`name`
`description`
`created_at`
`updated_at`

## `Comments`

Column Name | Data Type | Details
----------- | --------- | -------
`id`
`user_id`
`parent_id`
`parent_type_id`
`body`
`created_at`
`updated_at`

## `Comment_Ratings`

Column Name | Data Type | Details
----------- | --------- | -------
`id`
`user_id`
`comment_id`
`rating`
`created_at`
`updated_at`

## `Parent_Types`

Column Name | Data Type | Details
----------- | --------- | -------
`id`
`name`

## `Retailers`

Column Name | Data Type | Details
----------- | --------- | -------
`id`
`name`
`description`
`image_url`
`city`
`state`
`created_at`
`updated_at`

## `Retailer_Images`

Column Name | Data Type | Details
----------- | --------- | -------
`id`
`retailer_id`
`image_url`
`created_at`
`updated_at`

## `Retailer_Ratings`

Column Name | Data Type | Details
----------- | --------- | -------
`id`
`user_id`
`retailer_id`
`rating`
`created_at`
`updated_at`

## `Meetups`

Column Name | Data Type | Details
----------- | --------- | -------
`id`
`user_id`
`name`
`description`
`city`
`state`
`date`
`created_at`
`updated_at`

## `Messages`

Column Name | Data Type | Details
----------- | --------- | -------
`id`
`sender_id`
`recipient_id`
`body`
`created_at`
`updated_at`
