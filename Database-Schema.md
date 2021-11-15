# users

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`             | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |


* index on `username`, unique: true

* index on `email`, unique: true

* index on `session_token`, unique: true


# restaurants

| Column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`            | integer   | not null, primary key          |
| `name`          | string    | not null, indexed, unique      |
| `description`   | string    | not null                       |
| `price`         | string    | not null                       |
| `neighborhood`  | string    | not null                       |
| `owner_id`      | string    | not null, indexed, foreign key |
| `primary_tag`   | string    | not null, indexed              |
| `secondary_tag` | string    | indexed                        |
| `tertiary_tag`  | string    | indexed                        |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |


* index on `name`, unique: true

* index on `owner_id`

* index on `primary_tag`

* index on `secondary_tag`

* index on `tertiary_tag`

NOTE: primary, secondary, and tertiary tags are keywords to search for cuisine.


# reservations


| Column name   | data type | details                            |
|---------------|-----------|------------------------------------|
| `id`            | integer   | not null, primary key              |
| `time`          | datetime  | not null                           |
| `party_size`    | integer   | not null                           |
| `restaurant_id` | integer   | not null, indexed, foreign key     |
| `user_id`       | string    | not null, indexed, foreign key     |
| `created_at`    | datetime  | not null                           |
| `updated_at`    | datetime  | not null                           |

* index on `restaurant_id`

* index on `user_id`

# reviews


| Column name   | data type | details                            |
|---------------|-----------|------------------------------------|
| `id`            | integer   | not null, primary key              |
| `title`         | string    | not null                           |
| `body`          | text      | not null                           |
| `price`         | integer   | not null                           |
| `restaurant_id` | string    | not null, indexed, foreign key     |
| `author_id`     | string    | not null, indexed, foreign key     |
| `created_at`    | datetime  | not null                           |
| `updated_at`    | datetime  | not null                           |

* index on `restaurant_id`

* index on `author_id`
