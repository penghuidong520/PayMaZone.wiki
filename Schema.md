# Database Schema
## `users`

| column name       | data type | details                   |
| :---------------- | :-------: | :------------------------ |
| `id`              |  integer  | not null, primary key     |
| `username`        |  string   | not null, indexed, unique |
| `email`           |  string   | not null, indexed, unique |
| `password_digest` |  string   | not null                  |
| `session_token`   |  string   | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`
- `has_many comments`
- `has_many reviews`

## `item`
| column name       | data type | details                   |
| :---------------- | :-------: | :------------------------ |
| `id`              |  integer  | not null, primary key     |
| `name`            |  string   | not null                  |
| `price`           |  integer  | not null                  |
| `description`     |  string   | not null                  |
| `cart_id`         |  string   | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- index on `name, unique: true`
- `cart_id` references `cart`
- `belongs_to cart`

## `comment`
| column name       | data type | details                   |
| :---------------- | :-------: | :------------------------ |
| `id`              |  integer  | not null, primary key     |
| `commenter_id`    |  integer  | not null                  |
| `item_id`         |  integer  | not null                  |
| `description`     |  string   | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- `commenter_id` references `users`
- `item_id` references `items`

## `cart`

| column name       | data type | details                   |
| :---------------- | :-------: | :------------------------ |
| `id`              |  integer  | not null, primary key     |
| `user_id`         |  integer  | not null, unique          |
| `item_id`         |  integer  | not null, unique          |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- `user_id` references `users`
- `item_id` references `item`
- `has_many items`

## `review`

| column name       | data type | details                   |
| :---------------- | :-------: | :------------------------ |
| `id`              |  integer  | not null, primary key     |
| `user_id`         |  integer  | not null, unique          |
| `item_id`         |  integer  | not null, unique          |
| `comment_id`        |  string   |                           |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- `user_id` references `users`
- `item_id` references `items`
- `comment_id` references `comments`