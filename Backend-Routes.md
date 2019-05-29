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

### `photos`
+ `GET /api/photos` - returns relevant photos (filtered by `data`/`params`)
+ `GET /api/photos/:id` - returns photo
+ `POST /api/photos` - creates a photo
+ `PATCH /api/photos/:id` - edit a photo
+ `DELETE /api/photos/:id` - remove a photo

### `likes`
+ `POST /api/likes` - like a photo or a comment
+ `DELETE /api/likes` - unlike a photo or a comment

### `comments`
+ `POST /api/photos/:photo_id/comments` - comment on a photo
+ `UPDATE /api/photos/:photo_id/comments/:id` - edit a commented photo
TBD^^^
+ `DELETE /api/photos/:photo_id/comments` - delete a comment on a photo

/*-----BONUS-------*/

### `stories`
+ `GET /api/stories` - returns relevant stories (filtered by `data`/`params`)
+ `GET /api/stories/:id` - returns story
+ `POST /api/stories` - creates a story
+ `DELETE /api/stories/:id` - remove a story

Note: Just like in actual Instagram, you cannot edit(PATCH) a story once it is posted