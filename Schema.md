# Database Schema

## users

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary_key     |
| `username`        | string    | not null, indexed         |
| `email`           | string    | not null, unique          |
| `phone`           | string    |                           |
| `description`     | textarea  | 
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `username, unique: true`
* index on `session_token, unique: true`
* `email, unique: true`

## knitting_times

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary_key          |
| `date`        | date      | not null                       |
| `start_time`  | string    | not null                       |
| `end_time`    | string    | not null                       |
| `address_1`   | string    | not null                       |
| `address_2`   | string    | not null                       |
| `city`        | string    | not null                       |
| `state`       | string    | not null                       |
| `zip`         | integer   | not null                       |
| `lat`         | float     |                                |
| `lng`         | float     |                                |
| `area_id`     | string    | not null, indexed, foreign_key |
| `host_id`     | integer   | not null, indexed, foreign_key |      
| `description` | textarea  | not null                       |  
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* `areay_id` refers to `areas`
* `host_id` refers to `users`
* index on `area_id`
* index on `host_id`

## knitting_time_enrollments

| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary_key          |
| `user_id`         | integer   | not null, indexed, foreign_key |
| `knittingtime_id` | integer   | not null, indexed, foreign_key |

* `user_id` refers to `users`
* `knittingtime_id` refers to `knitting_times`
* index on `user_id`
* index on `knittingtime_id`

## areas

| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary_key          |
| `name`            | integer   | not null                       |
