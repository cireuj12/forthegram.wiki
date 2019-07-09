Need to add associations and polymorphic assocations
## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `fullname`        | string    | optional                  |
| `email`           | string    | not null, indexed, does **not** need to be unique |   
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
  
## `posts`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `caption`            | text      | can be null
| `author_id`          | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

renamed from photos
+ `author_id` references `users`
+ index on `author_id`
+ `post` belongs to an author
  
## `comments`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `body   `         | text      | not null|
| `user_id`         | integer   | not null, indexed, foreign key |
| `post_id`         | integer   | not null, indexed, foreign key |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `photo_id` references `photo`
+ index on `[:user_id]
+ index on `[:photo_id]
+ `comment` belongs to a `user`
+ `comment` belongs to a `post`
+ `comment has many likes`

## `likes`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `likeable_type`   | text      | not null
| `likeable_id`     | integer   | not null, indexed, foreign key |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `photo_id` references `photo`
+ index on [:user_id, :likeable_type, :likeable_id]// should this be unique true?

## `follows`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `follower_id`     | integer   | not null, indexed, foreign key |
| `following_id`    | integer   | not null, indexed, foreign key |     
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+`follower_id` references `users` - the user that will follow
+`following_id` references `users` - the user that is getting followed
+ index on [:follower_id, :following_id], unique: true

// We don't need a separate index for `photo_id` or `user_id` because the first index adds it for us. <br>
// Why? <br>
// Instagram allows for likes on comments <br>
// Instagram also allows for replies to comments that look nested, **but** are actually not <br>


*****BONUS*****
## `stories`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `story_url`          | string    | not null, unique                       |
| `author_id`          | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `author_id` references `users`
+ index on `author_id`