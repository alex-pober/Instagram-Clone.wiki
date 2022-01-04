# **Database Schema**

## `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| name            | integer   | not null, primary key     |
| username        | string    | not null,                 |
| email           | string    | not null, indexed, unique |
| hashed-password | string    | not null, indexed, unique |
| bio             | string    | not null,                 |
| created_at      | datetime  | not null                  |
| updated-at      | datetime  | not null                  |

## `fauxposts`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| imgURL      | string    | not null              |
| caption     | string    |                       |
| created_at  | datetime  | not null              |
| updated-at  | datetime  | not null              |

* `user_id` references `users` table

## `fauxfollows`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| follow_id   | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated-at  | datetime  | not null              |

* `userId` references `users` table
* `fauxfollow_id` references `fauxfollows` table

## `fauxlikes`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| fauxpost_id   | integer   | indexed, foreign key           |
| user_id       | integer   | not null, indexed, foreign key |
| fauxCommentId | integer   | indexed, foreign key           |

* `user_id` references `users` table
* `fauxPost_id` references `fauxposts` table
* `fauxComment_id` references `fauxcomments` table

## `fauxcomments`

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