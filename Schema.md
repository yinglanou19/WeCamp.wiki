# Database Schema

### `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| img_url         | string    | not null                  |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

### `listings`

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| title        | string    | not null                       |
| host_id      | integer   | not null, foreign key, indexed |
| description  | text      | not null                       |
| long         | float     | not null                       |
| lat          | float     | not null                       |
| address      | string    | not null                       |
| daily_price  | integer   | not null                       |
| max_capacity | integer   | not null                       |
| has_wifi     | boolean   | not null                       |
| pet_friendly | boolean   | not null                       |
| is_camping   | boolean   | not null                       |
| created_at  | datetime  | not null                        |
| updated_at  | datetime  | not null                        |

### `bookings`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| guest_id    | integer   | not null, indexed              |
| listing_id  | integer   | not null, indexed              |
| check_in    | datetime  | not null                       |
| check_out   | datetime  | not null                       |
| num_guests  | integer   | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

### `reviews`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key, indexed |
| author_id   | integer   | not null                       |
| listing_id  | integer   | not null                       |
| body        | text      | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

### `listing_images`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key, indexed |
| listing_id  | integer   | not null, indexed              |
| img_url     | string    | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |