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
- `has_many reviews`

## `products`
| column name       | data type | details                   |
| :---------------- | :-------: | :------------------------ |
| `id`              |  integer  | not null, primary key     |
| `name`            |  string   | not null                  |
| `price`           |  float    | not null                  |
| `detail`          |   text    | not null                  |
| `description`     |   text    | not null                  |
| `review_id`       |  integer  |                           |
| `category`        |  string   | not null, unique true     |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- index on `name, unique: true`
- index on `category, unique: true, array: true`
- `has_many reviews`

## `categories`
| column name       | data type | details                   |
| :---------------- | :-------: | :------------------------ |
| `id`              |  integer  | not null, primary key     |
| `name`            |  string   | not null                  |
| `product_id`      |  integer  | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- index on `name, unique: scope { :product_id }
- references on `product_id to_table products`
- `has_many productTypes`
- `has_many products`

## `productTypes`
| column name       | data type | details                   |
| :---------------- | :-------: | :------------------------ |
| `id`              |  integer  | not null, primary key     |
| `product_id`      |  integer   | not null                 |
| `category_id`     |  integer  | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- `product_id` references `products`
- `category_id` references `categories`


## `cart`

| column name       | data type | details                   |
| :---------------- | :-------: | :------------------------ |
| `id`              |  integer  | not null, primary key     |
| `user_id`         |  integer  | not null, unique          |
| `product_id`      |  integer  | not null, unique          |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- `user_id` references `users`
- `product_id` references `product`
- `has_many products`

## `review`

| column name       | data type | details                   |
| :---------------- | :-------: | :------------------------ |
| `id`              |  integer  | not null, primary key     |
| `user_id`         |  integer  | not null, unique          |
| `product_id`      |  integer  | not null, unique          |
| `rating`          |  string   | not null                  |
| `description`     |   text    | not null                  |   
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- `user_id` references `users`
- `product_id` references `products`
