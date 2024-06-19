# Postgres Database Schema

## `users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | bigint    | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `first_name`      | string    | not null                  |
| `last_name`       | string    | not null                  |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true
- `has_many :books`
- `has_many :reviews`
- `has_one :list`

## `books`

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | bigint    | not null, primary key |
| `title`      | string    | not null, indexed     |
| `subtitle`   | string    | not null              |
| `author`     | string    | not null              |
| `summary`    | string    | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

- index on `title`
- `belongs_to :author`
- `has_many :readers`
- `has_many :reviews`
- `has_many :raitings`

## `authors`

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | bigint    | not null, primary key |
| `first_name` | string    | not null, indexed     |
| `last_name`  | string    | not null, indexed     |
| `bio`        | text      | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

- index on `first_name`
- index on `last_name`
- `has_many :books`

## `readers_books`

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | bigint    | not null, primary key          |
| `user_id`    | bigint    | not null, indexed, foreign key |
| `book_id`    | bigint    | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

- `user_id` references `users`
- `book_id` references `books`
- index on `[:book_id, :user_id], unique: ture`
- `belongs_to :book`
- `belongs_to :reader`

## `reviews`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | bigint    | not null, primary key          |
| `user_id`     | bigint    | not null, indexed, foreign key |
| `book_id`     | bigint    | not null, indexed, foreign key |
| `rating`      | int       | not null                       |
| `description` | text      | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

- `user_id` references `users`
- `book_id` references `books`
- index on `[:book_id, :user_id], unique: true`
- `belongs_to :user`
- `belongs_to :book`

## `user_book_list`

| column name  | data type | details                                |
|--------------|-----------|----------------------------------------|
| `id`         | bigint    | not null, primary key                  |
| `user_id`    | bigint    | not null, indexed, unique, foreign key |
| `book_ids`   | array     |                                        |
| `status`     | string    | not null                               |
| `created_at` | datetime  | not null                               |
| `updated_at` | datetime  | not null                               |

- index on `user_id, unique: true`
- `belongs_to :user`


