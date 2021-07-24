## Schema

### Users
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
| cart id         | string    | not null, foreign key     |
| address         | string    | not null                  |


### Products
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null, indexed     |
| description | string    | not null              |
| stock       | integer   | not null              |
| measurement | string    | not null              |
| color       | string    | not null, indexed     |
| price       | float     | not null              |
| supplier id | integer   | not null, indexed     |


### Supplier

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| name          | string    | not null, indexed     |
| address       | string    | not null              |
| product ids      | integer   | not null              |
| phone         | integer   | not null              |
| delivery date | string    | not null, indexed     |

### Reviews
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| user id       | integer   | not null, indexed     |
| stars         | integer   | not null              |
| comment       | string    | not null              |
| helpful       | boolean   |                       |
| delivery date | string    | not null, indexed     |
| price         | float     | not null              |
| supplier id   | integer   | not null, indexed     |

### Cart
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| user id       | integer   | not null, indexed     |
| product id    | integer   | not null              |
| total price   | float     |                       |


### order
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| user id       | integer   | not null, indexed     |
| order status  | string    | not null              |