# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`

// Profile picture stored with AWS (has_one_attached :icon_image)
  
## `servers`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `name`               | string    | not null                       |
| `owner_id`           | integer   | not null, indexed, foreign key |
| `private`            | boolean   | not null, default:false        |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `owner_id` references `users`
+ index on `owner_id`

// Private servers will be used for hiding servers from the browse and search features

// Server picture stored with AWS (has_one_attached :icon_image)
  
## `channels`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `name`            | string    | not null                       |
| `server_id`       | integer   | indexed, foreign key           |
| `private`         | boolean   | not null, default:false        |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `server_id` references `servers`
+ index on [:server_id, :name], unique: true

// Private channels will be used for hiding channels within servers until a user has been added (`membership` created)

// Channels without a server_id will be used for direct messaging between users

## `memberships`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `joinable_id`     | integer   | not null, indexed              |
| `joinable_type`   | integer   | not null                       |
| `user_id`         | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`
+ index on `[:joinable_id, :user_id, :joinable_type], unique: true`

// `memberships` is a polymorphic relationship allowing `users` to join both `servers` and `channels`

## `posts`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `body`            | string    | not null                       |
| `author_id`       | integer   | not null, indexed, foreign key |
| `channel_id`      | integer   | not null, indexed, foreign key |
| `pinned`          | boolean   | not null, default:false        |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `author_id` references `users`
+ index on `author_id`
+ `channel_id` references `channels`
+ index on `channel_id`
+ `pinned` is a [bonus feature](https://github.com/bamorgan13/cha-aux/wiki/MVP-List) for posts

## `reactions`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `name`            | string    | not null, indexed              |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `reaction` is a [bonus feature](https://github.com/bamorgan13/cha-aux/wiki/MVP-List) for posts

// Reaction images stored with AWS (has_one_attached :icon_image)

## `user_reactions`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `post_id`         | integer   | not null, indexed, foreign key |
| `user_id`         | integer   | not null, indexed, foreign key |
| `reaction_id`     | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `reaction` is a [bonus feature](https://github.com/bamorgan13/cha-aux/wiki/MVP-List) for posts
+ `post_id` references `posts`
+ index on `[:post_id, :user_id, :reaction_id], unique: true`
+ `user_id` references `users`
+ index on `user_id`
+ `reaction_id` references `reactions`
+ index on `reaction_id`

// `user_reactions` is a joins table, allowing users to react to posts with images, such as gifs or emojis

// Users may react multiple times to the same post, but each reaction must be unique