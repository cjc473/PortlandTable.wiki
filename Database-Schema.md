# users

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |


* index on username, unique: true

* index on email, unique: true

* index on session_token, unique: true


# restaurants

| Column name   | data type | details                   |
|---------------|-----------|---------------------------|
| id            | integer   | not null, primary key     |
| name          | string    | not null, indexed, unique |
| description   | string    | not null                  |
| price         | string    | not null                  |
| owner_id      | string    | not null, indexed         |
| primary_tag   | string    | not null, indexed         |
| secondary_tag | string    | indexed                   |
| tertiary_tag  | string    | indexed                   |
| created_at    | datetime  | not null                  |
| updated_at    | datetime  | not null                  |




# reservations


| Column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| time          | datetime  | not null              |
| party_size    | integer   | not null              |
| restaurant_id | integer   | not null, indexed     |
| user_id       | string    | not null, indexed     |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

# reviews


| Column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| title         | string    | not null              |
| body          | text      | not null              |
| price         | integer   | not null              |
| restaurant_id | string    | not null, indexed     |
| author_id     | string    | not null, indexed     |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

