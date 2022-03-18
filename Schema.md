# Database Schema

## users
| column name       | data type | details               |
|-------------------|-----------|-----------------------|
| `id`              | integer   | not null, primary key |
| `email `          | string    | not null, unique      |
| `name`            | string    | not null              |
| `password_digest` | string    | not null              |
| `session_token`   | string    | not null, unique      |
| `created_at`      | datetime  | not null              |
| `updated_at`      | datetime  | not null              |

* index on `email, unique: true`
* index on `session_token, unique: true`


## products
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| `id`           | integer   | not null, primary key |
| `name`         | string    | not null, unique      |
| `style`        | string    | not null, unique      |
| `color`        | string    | not null              |
| `price`        | float     | not null              |
| `brand`        | string    | not null              |
| `description`  | string    |                       |
| `release_date` | date      | not null              |
| `seller_id`    | integer   | not null              |
| `category_id`  | integer   | not null              |
| `created_at`   | datetime  | not null              |
| `updated_at`   | datetime  | not null              |


## category
| column Name  | data type   | details               |
|--------------|-------------|-----------------------|
| `id`         | integer     | not null, primary key |
| `name`       | integer     | not null, foreign key |
| `description`| string      | not null              |
| `created_at` | datetime    | not null              |
| `updated_at` | datetime    | not null              |


## cart
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `status`      | string    | not null              |
| `amount`      | float     | not null              |
| `user_id`     | integer   | not null, foreign key |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |


## cart_items
| column name   | data type | details                   |
|---------------|-----------|---------------------------|
| `id`          | integer   | not null, primary key     |
| `product_id`  | integer   | not null, foreign key     |
| `quantity`    | integer   | not null.                 |
| `total`       | float     | not null.                 |
| `cart_id`     | integer   | not null, foreign key     |
| `created_at`  | datetime  | not null                  |
| `updated_at`  | datetime  | not null                  |
