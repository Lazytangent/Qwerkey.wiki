<p align="center">
    <img src="./Qwerkey2.png" />
</p>

## `Users`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`username` | string | not null, unique
`email` | string | not null, unique
`hashed_password` | string | not null
`created_at` | string | not null, default = CURRENT_TIMESTAMP

* Users have a One to Many relationship with Posts
* Users have a Many to Many relationship with Posts through Comments
* Users have a One to Many relationship with Comments
* Users have a Many to Many relationship with Comments through Comment Ratings
* Users have a One to Many relationship with Comment Ratings
* Users have a Many to Many relationship with Posts through Post Ratings
* Users have a One to Many relationship with Post Ratings
* Users have a Many to Many relationship with Comments through Saved Comments
* Users have a One to Many relationship with Saved Comments
* Users have a Many to Many relationship with Posts through Saved Posts
* Users have a One to Many relationship with Saved Posts
* Users have a One to Many relationship with Retailers
* Users have a Many to Many relationship with Retailers through Retailer Ratings
* Users have a Many to Many relationship with other Users through Messages
* Users have a One to Many relationship with Messages
* Users have a One to Many relationship with Meetups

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

* Column `user_id` references Users table
* Column `community_id` references Communities table
* Posts have a Many to One relationship with Users
* Posts have a Many to Many relationship with Users through Comments
* Posts have a One to Many relationship with Comments
* Posts have a Many to Many relationship with Users through Post Ratings
* Posts have a One to Many relationship with Post Ratings
* Posts have a Many to Many relationship with Users through Saved Posts
* Posts have a One to Many relationship with Saved Posts
* Posts have a One to Many relationship with Posts Images
* Posts have a Many to One relationship with Communities
* Posts have a Many to Many relationship with Tags through Post Tags
* Posts have a One to Many relationship with Post Tags
* Posts have a One to Many relationship with Threads

## `Posts_Images`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`post_id` | integer | not null, foreign key
`image_url` | string | not null
`created_at` | timestamp | not null, default = CURRENT_TIMESTAMP
`updated_at` | timestamp | not null, default = CURRENT_TIMESTAMP

* Column `post_id` references Posts table
* Posts Images have a Many to One relationship with Posts

## `Post_Ratings`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`user_id` | integer | not null, foreign key
`post_id` | integer | not null, foreign key
`rating` | integer | not null
`created_at` | timestamp | not null, default = CURRENT_TIMESTAMP
`updated_at` | timestamp | not null, default = CURRENT_TIMESTAMP

* Column `user_id` references Users table
* Column `post_id` references Posts table
* Post Ratings have a Many to One relationship with Users
* Post Ratings have a Many to One relationship with Posts

## `Post_Tags`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`post_id` | integer | not null, foreign key
`tag_id` | integer | not null, foreign key
`created_at` | timestamp | not null, default = CURRENT_TIMESTAMP
`updated_at` | timestamp | not null, default = CURRENT_TIMESTAMP

* Column `post_id` references Posts table
* Column `tag_id` references Tags table
* Post Tags have a Many to One relationship with Posts
* Post Tags have a Many to One relationship with Tags

## `Tags`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`name` | string | not null, unique
`description` | string | not null
`created_at` | timestamp | not null, default = CURRENT_TIMESTAMP
`updated_at` | timestamp | not null, default = CURRENT_TIMESTAMP

* Tags have a Many to Many relationship with Posts

## `Communities`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`name` | string | not null, unique
`description` | text | not null
`created_at` | timestamp | not null, default = CURRENT_TIMESTAMP
`updated_at` | timestamp | not null, default = CURRENT_TIMESTAMP

* Communities have a Many to Many relationship with Posts

## `Saved_Posts`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`user_id` | integer | not null, foreign key
`post_id` | integer | not null, foreign key

* Column `user_id` references Users table
* Column `post_id` references Posts table
* Saved Posts have a Many to One relationship with Users
* Saved Posts have a Many to One relationship with Posts

## `Comments`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`user_id` | integer | not null, foreign key
`post_id` | integer | not null, foreign key
`comment_id` | integer | not null, foreign key
`thread_id` | integer | not null, foreign key
`path` | ltree | not null
`level` | integer | not null
`body` | text | not null
`created_at` | timestamp | not null, default = CURRENT_TIMESTAMP
`updated_at` | timestamp | not null, default = CURRENT_TIMESTAMP

* Column `user_id` references Users table
* Column `post_id` references Posts table
* Column `comment_id` references Comments table
* Column `thread_id` references Threads table
* Comments have a Many to One relationship with Users
* Comments have a Many to One relationship with Posts
* Comments have a Many to One relationship with Threads
* Comments have a Many to Many relationship with Users through Comment Ratings
* Comments have a One to Many relationship with Comment Ratings
* Comments have a Many to Many relationship with Users through Saved Comments
* Comments have a One to Many relationship with Saved Comments
* Comments have a Many to One relationship with Parent Types

## `Comment_Ratings`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`user_id` | integer | not null, foreign key
`comment_id` | integer | not null, foreign key
`rating` | integer | not null
`created_at` | timestamp | not null, default = CURRENT_TIMESTAMP
`updated_at` | timestamp | not null, default = CURRENT_TIMESTAMP

* Column `user_id` references Users table
* Column `comment_id` references Comments table
* Comment Ratings have a Many to One relationship with Users
* Comment Ratings have a Many to One relationship with Comments

## `Threads`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`post_id` | integer | not null, foreign key

* Column `post_id` references Posts table
* Threads have a Many to One relationship with Posts
* Threads have a One to Many relationship with Comments

## `Saved_Comments`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`user_id` | integer | not null, foreign key
`comment_id` | integer | not null, foreign key

* Column `user_id` references Users table
* Column `comment_id` references Comments table
* Saved Comments have a Many to One relationship with Users
* Saved Comments have a Many to One relationship with Comments

## `Retailers`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`user_id` | integer | not null, foreign key
`name` | string | not null
`description` | text | not null
`city` | string | not null
`state` | string | not null
`created_at` | timestamp | not null, default = CURRENT_TIMESTAMP
`updated_at` | timestamp | not null, default = CURRENT_TIMESTAMP

* Column `user_id` references Users table
* Retailers have a Many to One relationship with Users
* Retailers have a Many to Many relationship with Users through Retailer Ratings
* Retailers have a One to Many relationship with Retailer Images

## `Retailer_Images`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`retailer_id` | integer | not null, foreign key
`image_url` | string | not null
`created_at` | timestamp | not null, default = CURRENT_TIMESTAMP
`updated_at` | timestamp | not null, default = CURRENT_TIMESTAMP

* Column `retailer_id` references Retailers table
* Retailer Images have a Many to One relationship with Retailers

## `Retailer_Ratings`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`user_id` | integer | not null, foreign key
`retailer_id` | integer | not null, foreign key
`rating` | integer | not null
`created_at` | timestamp | not null, default = CURRENT_TIMESTAMP
`updated_at` | timestamp | not null, default = CURRENT_TIMESTAMP

* Column `user_id` references Users table
* Column `retailer_id` references Retailers table
* Retailer Ratings have a Many to One relationship with Users
* Retailer Ratings have a Many to One relationship with Retailers

## `Meetups`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`user_id` | integer | not null, foreign key
`name` | string | not null
`description` | text | not null
`city` | string | not null
`state` | string | not null
`date` | datetime | not null
`created_at` | timestamp | not null, default = CURRENT_TIMESTAMP
`updated_at` | timestamp | not null, default = CURRENT_TIMESTAMP

* Column `user_id` references Users table
* Meetups have a Many to One relationship with Users

## `Messages`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`sender_id` | integer | not null, foreign key
`recipient_id` | integer | not null, foreign key
`body` | string | not null
`created_at` | timestamp | not null, default = CURRENT_TIMESTAMP
`updated_at` | timestamp | not null, default = CURRENT_TIMESTAMP

* Column `sender_id` references Users table
* Column `recipient_id` references Users table
* Messages have a Many to One relationship with Users
