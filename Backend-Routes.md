# Backend Routes
## Will finalize by afternoon of 5/27/2019

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users/:id` - returns the user information
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `posts`
+ `GET /api/posts` - returns relevant posts (filtered by `data`/`params`)
+ `GET /api/posts/:id` - returns posts
+ `POST /api/posts` - creates a posts
+ `PATCH /api/posts/:id` - edit a post
+ `DELETE /api/posts/:id` - remove a post

### `likes`
+ `POST /api/likes` - like a photo or a comment
+ `DELETE /api/likes` - unlike a photo or a comment

### `comments`
+ `GET /api/posts/:post_id/comments` - return all the comments on a post
+ `POST /api/posts/:post_id/comments` - comment on a post
+ `UPDATE /api/posts/:post_id/comments/:id` - edit a comment on a post
+ `DELETE /api/posts/:post_id/comments` - delete a comment on a post

/*-----BONUS-------*/

### `stories`
+ `GET /api/stories` - returns relevant stories (filtered by `data`/`params`)
+ `GET /api/stories/:id` - returns story
+ `POST /api/stories` - creates a story
+ `DELETE /api/stories/:id` - remove a story

Note: Just like in actual Instagram, you cannot edit(PATCH) a story once it is posted