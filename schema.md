# Postgres Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | bigint    | not null, primary key     |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `response_rate`   | float     |                           |
| `response_time`   | string    |                           |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many chirps`
+ `has_many likes`
  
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
| `lodging`     | boolean   | not null                       |
| `RV`          | boolean   | not null                       |
| `tents`       | boolean   | not null                       |
| `high_demand` | boolean   | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |


+ `owner_id` references `users`
+ `type_id` references `types`
+ index on `owner_id`
+ `belongs_to owner`
+ index on `type_id`
+ belongs_to `type`
  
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
| `recipient_id` | bigint    | not null, indexed, foreign_key |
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




## `activities`
| column_name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | bigint    | not null, primary key          |
| `name`       | string    | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

## `spot_activities`

| column_name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | bigint    | not null, primary key          |
| `activity_id` | string    | not null, indexed, foreign_key |
| `spot_id`     | bigint    | not null, indexed, foreign_key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

+ Join Table
+ `activity_id` references `activities`
+ `spot_id` references `spots`
+ index on `activity_id`
+ index on `spot_id`


## `features`
| column_name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | bigint    | not null, primary key          |
| `name`       | string    | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

## `spot_features`

| column_name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | bigint    | not null, primary key          |
| `feature_id`  | string    | not null, indexed, foreign_key |
| `spot_id`     | bigint    | not null, indexed, foreign_key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

+ Join Table
+ `feature_id` references `features`
+ `spot_id` references `spots`
+ index on `feature_id`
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


## `amenities`
| column_name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | bigint    | not null, primary key          |
| `name`       | string    | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |


## `spot_amenities`

| column_name    | data type | details                        |
|----------------|-----------|--------------------------------|
| `id`           | bigint    | not null, primary key          |
| `amenity_id`   | string    | not null, indexed, foreign_key |
| `spot_id`      | bigint    | not null, indexed, foreign_key |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |

## `terrains`
| column_name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | bigint    | not null, primary key          |
| `name`       | string    | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |


## `spot_terrains`

| column_name    | data type | details                        |
|----------------|-----------|--------------------------------|
| `id`           | bigint    | not null, primary key          |
| `terrain_id`   | string    | not null, indexed, foreign_key |
| `spot_id`      | bigint    | not null, indexed, foreign_key |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |