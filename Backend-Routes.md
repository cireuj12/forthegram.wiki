# Backend Routes
## Will finalize by afternoon of 5/27/2019

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information of displayed chirps and for the User Search feature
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
+ `POST /api/photos/:photo_id/likes` - like a photo
+ `DELETE /api/photos/:photo_id/likes` - unlike a photo

### `comments`
+ `POST /api/photos/:photo_id/comments` - comment on a photo
+ `EDIT /api/photos/:photo_id/comments` - edit a commented photo
+ `DELETE /api/photos/:photo_id/comments` - comment a photo

/*-----BONUS-------*/

### `stories`
+ `GET /api/stories` - returns relevant storyies (filtered by `data`/`params`)
+ `GET /api/stories/:id` - returns story
+ `POST /api/stories` - creates a story
+ `DELETE /api/stories/:id` - remove a story

Note: Just like in actual Instagram, you cannont edit(PATCH) a story once it is posted