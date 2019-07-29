### `user`
* `GET api/users` - returns friends list (`users` index filtered by `data`/`params`)
* `POST api/users` - sign up
* `GET api/users/:user_id` - returns `user show page`
* `DELETE api/users/:user_id` - deletes a `user` from the database
* `PATCH api/users/:user_id` - updates a `user`'s attributes

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `posts`
* `GET /api/posts` - returns feed (`posts index` filtered by `data`/`params`) - sends associated `comments`
* `GET /api/users/:user_id/posts` - returns all posts for a particular `user` - sends associated `comments`
* `POST /api/posts` - create a `post`
* `PATCH /api/posts/:post_id` - edit a `post`
* `DELETE /api/posts/:post_id` - delete a `post`

### `comments`
* `POST /api/posts/:post_id/comments` - creates a `comment` (optionally nested under `parent comment`)
* `DELETE /api/comments/:comment_id` - deletes a `comment`
* `PATCH /api/comments/:comment_id` - updates a `comment`

### `likes`
* `POST /api/comments/:comment_id/likes` - like a `comment`
* `DELETE /api/comments/:comment_id/likes` - unlike a `comment`
* `DELETE /api/posts/:post_id/likes` - unlike a `post`
* `POST /api/posts/:post_id/likes` - like a `post`

### `friend requests`
* `GET /api/requests` - index of friend requesters (`users` index filtered by `friendships` associations)
* `POST /api/requests` - creates a friend request 
* `PATCH /api/requests/:request_id` - updates a friend request status
