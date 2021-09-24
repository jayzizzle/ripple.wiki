## `Users`

| **`Column Name`**   | **`Data Type`** | **`Details`**               |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `username`        | string        | not null, indexed, unique |
| `email`           | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `Artists`

| **`Column Name`** | **`Data Type`** | **`Details`**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `artist_name`   | string        | not null, indexed     |
| `bio`           | text          | not null              |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |

* index on `artist_name`

## `Albums`

| **`Column Name`** | **`Data Type`** | **`Details`**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `title`         | string        | not null                       |
| `artist_id`     | integer       | not null, indexed, foreign key |
| `year_released` | integer       | not null                       |
| `explicit`      | boolean       | not null, default false        |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* `artist_id` references artists

## `Tracks`

| **`Column Name`** | **`Data Type`** | **`Details`**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `title`         | string        | not null                       |
| `artist_id`     | integer       | not null, indexed, foreign key |
| `album_id`      | integer       | not null, indexed, foreign key |
| `track_num`     | integer       | not null                       |
| `duration_secs` | integer       | not null                       |
| `explicit`      | boolean       | not null, default false        |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* `artist_id` references artists
* `album_id` references albums

## `Playlists`

| **`Column Name`** | **`Data Type`** | **`Details`**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `title`         | string        | not null                       |
| `user_id`       | integer       | not null, indexed, foreign key |

`user_id` references users

## `Playlist Tracks`

| **`Column Name`** | **`Data Type`** | **`Details`**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `playlist_id`   | integer       | not null, indexed, foreign key |
| `track_id`      | integer       | not null, indexed, foreign key |

* `playlist_id` references playlists
* `track_id` references tracks
* index on `[:playlist_id, :track_id], unique: true`

## `Genres`

| **`Column Name`** | **`Data Type`** | **`Details`**               |
|-----------------|---------------|---------------------------|
| `id`            | integer       | not null, primary key     |
| `title`         | string        | not null, indexed, unique |

* index on `title, unique: true`

## `Genre Tracks`

| **`Column Name`** | **`Data Type`** | **`Details`**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `genre_id`      | integer       | not null, indexed, foreign key |
| `track_id`      | integer       | not null, indexed, foreign key |

* `genre_id` references genres
* `track_id` references tracks

## `Follows`

| **`Column Name`** | **`Data Type`** | **`Details`**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `artist_id`     | integer       | not null, indexed, foreign key |
| `user_id`       | integer       | not null, indexed, foreign key |

* `artist_id` references artists
* `user_id` references users
* index on `[:artist_id, :user_id], unique: true`

## `Album Likes`

| **`Column Name`** | **`Data Type`** | **`Details`**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `album_id`      | integer       | not null, indexed, foreign key |
| `user_id`       | integer       | not null, indexed, foreign key |

* `album_id` references albums
* `user_id` references users
* index on `[:album_id, :user_id], unique: true`

## `Track Likes`

| **`Column Name`** | **`Data Type`** | **`Details`**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `track_id`      | integer       | not null, indexed, foreign key |
| `user_id`       | integer       | not null, indexed, foreign key |

* `track_id` references tracks
* `user_id` references users
* index on `[:track_id, :user_id], unique: true`