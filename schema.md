# Postgres Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | bigint    | not null, primary key     |
| `email`           | string    | not null, indexed, unique | 
| `first_name`      | string    | not null                  | 
| `last_name`       | string    | not null                  |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `response_rate`   | float     |                           |
| `response_time`   | string    |                           |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many spots`
+ `has_many bookings`
+ `has_many reviews` 
  
## `spots`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | bigint    | not null, primary key          |
| `name`        | string    | not null                       |
| `address1`    | string    | not null                       |
| `address2`    | string    | not null                       |
| `city`        | string    | not null                       |
| `state`       | string    | not null                       |
| `zipcode`     | integer   | not null                       |
| `longitude`   | float     | not null, indexed              |
| `latitude`    | float     | not null, indexed              |
| `owner_id`    | bigint    | not null, indexed, foreign key |
| `price`       | float     | not null                       |
| `acres`       | integer   | not null                       |
| `capacity`    | integer   | not null                       |
| `about`       | string    | not null                       |
| `lodgings`    | integer   | not null                       |
| `RVs`         | integer   | not null                       |
| `tents`       | integer   | not null                       |
| `high_demand` | boolean   | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |


+ `owner_id` references `users`
+ index on `owner_id`
+ `belongs_to owner`
  
## `bookings`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | bigint    | not null, primary key          |
| `customer_id` | bigint    | not null, indexed, foreign_key |
| `owner_id`    | bigint    | not null, indexed, foreign_key |
| `spot_id`     | bigint    | not null, indexed, foreign_key |
| `start_date`  | datetime  | not null                       |
| `end_date`    | datetime  | not null                       |
| `guests`      | integer   | not null                       |
| `price`       | integer   | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

+ `customer_id` references `users`  
+ `owner_id` references `users`
+ `spot_id` references `spots`
+ index on `customer_id`
+ index on `owner_id`
+ index on `spot_id`
+ `belongs_to owner`
+ `belongs_to customer`
+ `belongs_to spot`

## `reviews`
| column_name    | data type | details                        |
|----------------|-----------|--------------------------------|
| `id`           | bigint    | not null, primary key          |
| `spot_id`      | bigint    | indexed, foreign_key           |
| `author_id`    | bigint    | not null, indexed, foreign_key |
| `recommended`  | boolean   | not null                       |
| `body`         | string    | not null                       |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |

+ `spot_id` references `spots`
+ `author_id` references `users`
+ index on `author_id`
+ index on `spot_id`
+ `belongs_to author`
+ `belongs_to spot`

## `tags`
| column_name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | bigint    | not null, primary key          |
| `name`       | string    | not null                       |
| `type`       | string    | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

## `spot_tags`

| column_name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | bigint    | not null, primary key          |
| `type_id`     | string    | not null, indexed, foreign_key |
| `spot_id`     | bigint    | not null, indexed, foreign_key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |


+ Join Table
+ `tag_id` references `tags`
+ `spot_id` references `spots`
+ index on `tag_id`
+ index on `spot_id`

## Bonus

## `messages`
| column_name    | data type | details                        |
|----------------|-----------|--------------------------------|
| `id`           | bigint    | not null, primary key          |
| `author_id`    | bigint    | not null, indexed, foreign_key |
| `recipient_id` | bigint    | not null, indexed, foreign_key |
| `booking_id`   | bigint    | indexed, foreign_key           |
| `body`         | string    | not null                       |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |
