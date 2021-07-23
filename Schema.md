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
id
name
description
stock
weight
measurement
category
color
price
on sale
supplier id


### Supplier
id
name
address
product id
phone
delivery date
timestamp

### Reviews
review id
user id
stars
comment
date
helpful ?

### Cart
cart id
user id
product id
total price


### order
order id
order status
customer id