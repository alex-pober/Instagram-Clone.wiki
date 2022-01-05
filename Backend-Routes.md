# API Routes

This instagram clone uses the following API routes to update and render user-created posts for a dynamic, interactive, and seamless social experience.

## Posts
* A logged in user can create a new post, which will then appear in their followers' feeds. 
  * `POST /api/posts`

* That user can also update, delete, and view that individual post.
  * `PUT /api/posts/:id`
  * `DELETE /api/posts/:id`
  * `GET /api/posts/:id`

## Comments
* A logged in user can create a new comment on a post, and view all comments for that post.
  * `POST /api/posts/:id/comments`
  * `GET /api/posts/:id/comments`

* That user can also update and delete their comment.
  * `PUT /api/comments/:id`
  * `DELETE /api/comments/:id`

## Likes
* A logged in user can like or unlike a post or comment with visible confirmation without causing a refresh.
  * `POST /api/posts/:id/likes`
  * `POST /api/comments/:id/likes`
  * `DELETE /api/posts/:id/likes`
  * `DELETE/api/comments/:id/likes`

## Follows
* A logged in user can follow or unfollow another user.
  * `POST /api/users/:id/follows`
  * `DELETE/api/users/:id/follows/:followId`



