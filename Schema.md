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
| `server_id`       | integer   | not null, indexed, foreign key |
| `private`         | boolean   | not null, default:false        |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `server_id` references `servers`
+ index on [:server_id, :name], unique: true

// Private channels will be used for hiding channels within servers until a user has been added (userChannel link created)

## `userServers`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `server_id`       | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`
+ `server_id` references `servers`

## `userChannels`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `channel_id`      | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`
+ `channel_id` references `channels`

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
+ pinned is a [bonus feature](https://github.com/bamorgan13/cha-aux/wiki/MVP-List) for posts

## `reaction`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `post_id`         | integer   | not null, indexed, foreign key |
| `user_id`         | integer   | not null, indexed, foreign key |
| `emoji`           | string    | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ reaction is a [bonus feature](https://github.com/bamorgan13/cha-aux/wiki/MVP-List) for posts
+ `post_id` references `posts`
+ index on `[:post_id, :user_id, :emoji], unique: true`
+ `user_id` references `users`
+ index on `user_id`