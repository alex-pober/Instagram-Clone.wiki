## `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| name            | integer   | not null, primary key     |
| username        | string    | not null, unique          |
| profilURL       | string    | not null, unique          |
| email           | string    | not null, indexed, unique |
| hashed_password | string    | not null, indexed, unique |
| bio             | string    |                |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

## `posts`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| imgURL      | string    | not null              |
| caption     | string    |                       |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* `user_id` references `users` table

## `follows`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| follower_id   | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* `userId` references `users` table
* `follower_id` references `users` table

## `likes`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| post_id       | integer   | indexed, foreign key           |
| user_id       | integer   | not null, indexed, foreign key |
| comment_id    | integer   | indexed, foreign key           |

* `user_id` references `users` table
* `post_id` references `posts` table
* `comment_id` references `comments` table

## `comments`

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| user_id      | integer   | not null, foreign key |
| post_id      | integer   | not null              |
| comment_text | integer   | not null              |
| created_at   | datetime  | not null              |
| updated-at   | datetime  | not null              |

* `user_id` references `users` table
* `post_id` references `fauxposts` table