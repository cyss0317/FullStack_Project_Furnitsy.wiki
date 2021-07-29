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
| `cart_id`         | string    | not null, foreign key     |
| `address`         | string    | not null                  |

* index on email, unique: true
* index on cart_id, unique: true
* index on session_token, unique: true

### products
| column name   | data type | details                   |
|---------------|-----------|---------------------------|
| `id`          | integer   | not null, primary key     |
| `name`        | string    | not null, indexed         |
| `description` | string    | not null                  |
| `stock`       | integer   | not null                  |
| `measurement` | string    | not null                  |
| `color`       | string    | not null, indexed         |
| `price`       | float     | not null                  |
| `supplier_id` | integer   | not null, foreign key     |

* supplier_id reference to supplier, foreign key
* index on supplier_id
* index on name, color, price, stock

### supplier

| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| `id`            | integer   | not null, primary key |
| `name`          | string    | not null, indexed     |
| `address`       | string    | not null              |
| `phone`         | integer   | not null              |
| `delivery_date` | string    | not null, indexed     |
* index on name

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


### cart
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`            | integer   | not null, primary key     |
| `user_id`       | integer   | not null, foreign key     |
| `product_id`    | integer   | not null                  |
| `total_price`   | float     |                           |
* user_id reference to users, foreign key
* product_id reference to product, foreign key
* index on user_id

### order
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`            | integer   | not null, primary key     |
| `user_id`       | integer   | not null, foreign key     |
| `order_status`  | string    | not null                  |
* user_id reference to users, foreign key
* index on user_id
* index on order status