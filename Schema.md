## Users

| **Column Name**   | **Data Type** | **Details**               |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `username`        | string        | not null, indexed, unique |
| `email`           | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

## Artists

| **Column Name** | **Data Type** | **Details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `artist_name`   | string        | not null              |
| `bio`           | text          | not null              |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |

## Albums

| **Column Name** | **Data Type** | **Details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `title`         | string        | not null              |
| `artist_id`     | integer       | not null, indexed     |
| `year_released` | integer       | not null              |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |

## Tracks

| **Column Name** | **Data Type** | **Details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `title`         | string        | not null              |
| `artist_id`     | integer       | not null, indexed     |
| `album_id`      | integer       | not null, indexed     |
| `duration_secs` | integer       | not null              |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |

## Playlists

| **Column Name** | **Data Type** | **Details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `title`         | string        | not null              |
| `user_id`       | integer       | not null, indexed     |

## Playlist Tracks

| **Column Name** | **Data Type** | **Details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `playlist_id`   | integer       | not null, indexed     |
| `track_id`      | integer       | not null, indexed     |

## Genres

| **Column Name** | **Data Type** | **Details**               |
|-----------------|---------------|---------------------------|
| `id`            | integer       | not null, primary key     |
| `title`         | string        | not null, indexed, unique |

## Genre Tracks

| **Column Name** | **Data Type** | **Details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `genre_id`      | integer       | not null, indexed     |
| `track_id`      | integer       | not null, indexed     |

## Follows

| **Column Name** | **Data Type** | **Details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `artist_id`     | integer       | not null, indexed     |
| `user_id`       | integer       | not null, indexed     |

## Album Likes

| **Column Name** | **Data Type** | **Details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `album_id`      | integer       | not null, indexed     |
| `user_id`       | integer       | not null, indexed     |

## Track Likes

| **Column Name** | **Data Type** | **Details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `track_id`      | integer       | not null, indexed     |
| `user_id`       | integer       | not null, indexed     |
