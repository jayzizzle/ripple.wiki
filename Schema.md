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

* index on `username`
* index on `email`
* index on `session_token`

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

* foreign key: `artist_id` references `artists`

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

* foreign key: `artist_id` references `artists`
* foreign key: `album_id` references `albums`

## `Playlists`

| **`Column Name`** | **`Data Type`** | **`Details`**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `title`         | string        | not null                       |
| `user_id`       | integer       | not null, indexed, foreign key |

* foreign key: `user_id` references `users

## `Playlist Tracks`

| **`Column Name`** | **`Data Type`** | **`Details`**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `playlist_id`   | integer       | not null, indexed, foreign key |
| `track_id`      | integer       | not null, indexed, foreign key |

* foreign key: `playlist_id` references `playlists`
* foreign key: `track_id` references `tracks`
* index on `[:playlist_id, :track_id]`

## `Genres`

| **`Column Name`** | **`Data Type`** | **`Details`**               |
|-----------------|---------------|---------------------------|
| `id`            | integer       | not null, primary key     |
| `title`         | string        | not null, indexed, unique |

* index on `title`

## `Genre Tracks`

| **`Column Name`** | **`Data Type`** | **`Details`**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `genre_id`      | integer       | not null, indexed, foreign key |
| `track_id`      | integer       | not null, indexed, foreign key |

* foreign key: `genre_id` references `genres`
* foreign key: `track_id` references `tracks`

## `Follows`

| **`Column Name`** | **`Data Type`** | **`Details`**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `artist_id`     | integer       | not null, indexed, foreign key |
| `user_id`       | integer       | not null, indexed, foreign key |

* foreign key: `artist_id` references `artists`
* foreign key: `user_id` references `users`
* index on `[:artist_id, :user_id]`

## `Album Likes`

| **`Column Name`** | **`Data Type`** | **`Details`**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `album_id`      | integer       | not null, indexed, foreign key |
| `user_id`       | integer       | not null, indexed, foreign key |

* foreign key: `album_id` references `albums`
* foreign key: `user_id` references `users`
* index on `[:album_id, :user_id]`

## `Track Likes`

| **`Column Name`** | **`Data Type`** | **`Details`**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `track_id`      | integer       | not null, indexed, foreign key |
| `user_id`       | integer       | not null, indexed, foreign key |

* foreign key: `track_id` references `tracks`
* foreign key: `user_id` references `users`
* index on `[:track_id, :user_id]`