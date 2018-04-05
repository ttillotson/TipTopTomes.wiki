## Database Schema
## `user`
  | Column Name        | Data Type   | Details                   |
  | ------------------:|:-----------:| -------------------------:|
  | `id`               | integer     | not null, primary key     |
  | `username`         | string      | not null, indexed, unique |
  | `email`            | string      | not null, indexed, unique |
  | `password_digest`  | string      | not null                  |
  | `session_token`    | string      | not null, indexed, unique |
  | `created_at`       | datetime    | not null                  |
  | `updated_at`       | datetime    | not null                  |


## `book`
  | Column Name        | Data Type   | Details                   |
  | ------------------:|:-----------:| -------------------------:|
  | `id`               | integer     | not null, primary key     |
  | `title`            | string      | not null, indexed, unique |
  | `author`           | string      | not null, indexed         |
  | `description`      | text        | not null                  |
  | `ISBN`             | string      | not null, indexed, unique |
  | `img_url`          | string      | not null                  |
  | `published`        | datetime    | not null                  |
  | `created_at`       | datetime    | not null                  |
  | `updated_at`       | datetime    | not null                  |
  + unique index of [`author`, `title`]

## `bookshelf` 
  | Column Name        | Data Type   | Details                   |
  | ------------------:|:-----------:| -------------------------:|
  | `id`               | integer     | not null, primary key     |
  | `user_id`          | integer     | not null, indexed, unique |
  | `name`             | integer     | not null, indexed         |
  | `created_at`       | datetime    | not null                  |
  | `updated_at`       | datetime    | not null                  |
  + `user_id` references `user`

## `shelf_membership`
  | Column Name        | Data Type   | Details                   |
  | ------------------:|:-----------:| -------------------------:|
  | `id`               | integer     | not null, primary key     |
  | `shelf_id`         | integer     | not null, indexed         |
  | `book_id`          | integer     | not null, indexed         |
  | `created_at`       | datetime    | not null                  |
  | `updated_at`       | datetime    | not null                  |
  + `shelf_id` references `bookshelf`
  + `book_id` references `book`
  + unique index of [`shelf_id`, `book_id`]

## `Review`
  | Column Name        | Data Type   | Details                   |
  | ------------------:|:-----------:| -------------------------:|
  | `id`               | integer     | not null, primary key     |
  | `body`             | text        | not null                  |
  | `rating`           | integer     |                           |
  | `author_id`        | integer     | not null, indexed         |
  | `book_id`          | integer     | not null, indexed         |
  | `created_at`       | datetime    | not null                  |
  | `updated_at`       | datetime    | not null                  |
  + `author_id` references `user`
  + `book_id` references `book`
  + unique index of [`book_id`, `author_id`]