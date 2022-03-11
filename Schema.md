# Database Schema

## users
| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| `id`             | int       | not null, primary key |
| `email `         | str       | not null, unique      |
| `username`        | str       | not null, unique      |
| `password_digest` | str       | not null              |
| `session_token`   | str       | not null, unique      |
| `created_at`   | datetime       | not null     |
| `updated_at`   | datetime       | not null     |

* index on `email, unique: true`
* index on `session_token, unique: true`

## products
| column name  | data type | details          |
|--------------|-----------|------------------|
| `id`           | int       | not null, primary key |
| `name`         | str       | not null, unique |
| `ticker`       | str       | not null, unique |
| `style`        | str       | not null, unique |
| `color`        | str       | not null         |
| `retail_price` | int       | not null         |
| `release_date` | date      | not null         |
| `brand`        | str       | not null         |
| `user_id`      | int       | not null         |
| `description`  | str       |                  |
| `created_at`   | datetime  | not null     |
| `updated_at`   | datetime  | not null     |

* index on `ticker, unique: true`

## product_listing
| column Name | data type | details          |
|-------------|-----------|------------------|
| `id`         | int       | not null, primary key |
| `product_id`  | int       | not null, foreign key |
| `price`       | int       | not null         |
| `created_at`   | datetime       | not null     |
| `updated_at`   | datetime       | not null     |


## cart
| column name | data type | details                       |
|-------------|-----------|-------------------------------|
| `id`          | int       | not null, primary key |
| `status`  | string        | not null              |
| `user_id`     | int       | not null, foreign key         |
| `created_at`   | datetime       | not null     |
| `updated_at`   | datetime       | not null     |

