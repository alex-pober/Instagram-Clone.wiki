# Frontend Routes

## `/login`

### Log in page

This page displays a log in form

* `GET /login`
* `POST /login`

## `/signup`

This page displays a signup form.

### Sign up page

* `GET /signup`
* `POST /signup`

## `/`

This page displays the logged in users feed, which consists of posts from the people they follow. Which would be sorted from most recent to oldest. User would be able to like and unlike straight from the feed.

* `GET /`
* `POST /posts/:id/like`
* `DELETE /posts/:id/like`

## `/posts/:id`

This page would open the image in a pop-up which would display all comments and give option to leave a comment and like/unlike post. Logged in users have option to delete/edit post bio.

* `GET /posts/:id`
* `PUT /posts/:id/`
* `DELETE /posts/:id/`

* `POST /posts/:id/likes`
* `DELETE /posts/:id/likes`

* `PUT /posts/:id/comments`
* `POST /posts/:id/comments`
* `DELETE /posts/:id/comments`

## `/posts/create`

This page would let logged in user create a new post.

* `POST /posts/create`

## `/users/:id`

This page would display all posts made by the specific user. Logged in user would have the option to follow, unfollow and logout.

* `GET /users/:id/posts`
* `POST /users/:id/follow`
* `DELETE /users/:id/follow`
