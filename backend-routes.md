### `user`
* `GET api/users` - returns friends list (`users` index filtered by `data`/`params`)
* `POST api/users` - sign up
* `GET api/users/:user_id` - returns user show page
* how do implement/draw routes for a `search feature` ?

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `posts`
* `GET /api/posts` - returns feed (`posts index` filtered by `data`/`params`)
* `GET /api/users/:user_id/posts` - returns all posts for a particular `user`
* `POST /api/posts` - create a `post`
* `PATCH /api/posts` - edit a `post`
* `DELETE /api/posts` - delete a `post`

### `comments`
* `GET /api/posts/:post_id/comments` - returns all `comment`s for a particular `post`
* `GET /api/posts/:post_id/comments` - returns all `comment`s for a particular `comment`
* `POST /api/posts/:post_id/comments` - creates a `comment` on a `post`
* `POST /api/posts/:post_id/comments/:comment_id` - creates a `comment` on a `comment`
* `DELETE /api/posts/:post_id/comments` - deletes a `comment`

### `likes`
* `POST /api/posts/:post_id/comments/:comment_id/likes` - like a `comment`
* `DELETE /api/posts/:post_id/comments/:comment_id/likes` - unlike a `comment`
* `DELETE /api/posts/:post_id/likes` - unlike a `post`
* `POST /api/posts/:post_id/likes` - like a `post`
