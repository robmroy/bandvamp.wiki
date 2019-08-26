# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `band_name`       | string    | not null                  |
| `band_description`| string    |                           |
| `user_description`| string    |                           |
| `background_color`| string    |                           |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`


## `albums`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `band_id`            | integer   | not null, indexed, foreign key |
| `name`               | string    | not null, indexed              |
| `description`        | text      | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ index on `band_id`
+ index on `name`

  
## `songs`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `album_id`        | integer   | not null, indexed, foreign key |
| `name`            | string    | not null, indexed              |             
| `duration`        | datetime  |                                |
| `description`     | text      |                                |
| `track_number`    | text      |                                |
| `created at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ index on `album_id`
+ index on `name`

## `purchases`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `album_id`        | integer   | not null, indexed, foreign key |
| `user_id`         | integer   | not null, indexed, foreign key |             
| `created at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ index on `album_id`
+ index on `user_id`

## `follows`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `fan_id`          | integer   | not null, indexed, foreign key |
| `band_id`         | integer   | not null, indexed, foreign key |             
| `created at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ index on `fan_id`
+ index on `band_id`