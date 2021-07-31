## Schema

### users
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on email, unique: true
* index on session_token, unique: true

### products
| column name   | data type | details                   |
|---------------|-----------|---------------------------|
| `id`          | integer   | not null, primary key     |
| `name`        | string    | not null, indexed         |
| `description` | string    | not null                  |
| `measurement` | string    | not null                  |
| `color`       | string    | not null, indexed         |
| `price`       | float     | not null                  |


* supplier_id reference to supplier, foreign key
* index on supplier_id
* index on name, color, price, stock


### reviews
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id             | integer   | not null, primary key     |
| `user_id`       | integer   | not null, foreign key     |
| `stars`         | integer   | not null                  |
| `comment`       | string    | not null                  |
| `helpful`       | integer   |                           |
* user_id reference to users, foreign key
* index on user_id


### cart items
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`            | integer   | not null, primary key     |
| `user_id`       | integer   | not null, foreign key     |
| `product_id`    | integer   | not null                  |
* user_id reference to users, foreign key
* product_id reference to product, foreign key
* index on user_id

