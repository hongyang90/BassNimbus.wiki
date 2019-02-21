# Database Schema
# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed         |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `session_token, unique: true`
  
## `comments`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `body`               | string    | not null                       |
| `author_id`          | integer   | not null, indexed, foreign key |
| `post_id`            | integer   | indexed, foreign key           |
| `track_id`           | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `author_id` references `users` unique: true
+ `post_id` references `comments` unique: true
+ `track_id` references `tracks`unique: true

## `tracks`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null                       |
| `artist_id`          | integer   | not null, indexed, foreign key |
| `playlist_id`        | integer   | indexed, foreign key           |
| `album_id`           | integer   | indexed, foreign key           |
| `genre_id`           | integer   | indexed, foreign key           |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `author_id` references `users` unique: true
+ `playlist_id` references `playlists`
+ `album_id` references `albums` unique: true
+ `genre_id` references `genres`


## `playlists`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `title`           | string    | not null                       |
| `user_id`         | integer   | not null, indexed, foreign key |
| `genre_id`        | integer   | indexed, foreign key           |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `author_id` references `users` unique: true
+ `genre_id` references `genres`

## `likes`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `track_id`        | integer   | not null, indexed, foreign key |
| `album_id`        | integer   | not null, indexed, foreign key |
| `playlist_id`     | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `author_id` references `users` unique: true
+ `track_id` references `tracks` unique: true
+ `album_id` references `albums` unique: true
+ `playlist_id` references `playlists` unique: true


## `genres`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `category`        | string    | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |


## `albums`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `title`           | string    | not null                       |
| `artist_id`       | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `artist_id` references `users` unique: true


## `followers`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `artist_id`       | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `artist_id` references `users` unique: true

## `reposts`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `track_id`        | integer   | indexed, foreign key           |
| `album_id`        | integer   | indexed, foreign key           |
| `playlist_id`     | integer   | indexed, foreign key           |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users` unique: true
+ `track_id` references `tracks` 
+ `playlist_id` references `playlists`
+ `album_id` references `albums` 
