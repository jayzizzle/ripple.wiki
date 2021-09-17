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

| **Column Name** | **Data Type** | **Details**               |
|-----------------|---------------|---------------------------|
| `id`            | integer       | not null, primary key     |
| `artist_name`   | string        | not null, indexed, unique |
| `bio`           | text          | not null, indexed, unique |
| `created_at`    | datetime      | not null                  |
| `updated_at`    | datetime      | not null                  |

