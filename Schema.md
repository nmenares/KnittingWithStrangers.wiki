# Database Schema

## Users 

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary_key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, unique          |
| phone           | string    |                           |
| img_url         | string    |                           |
| password_digest | string    | not null                  |
| session_token   | string    | not null, unique          |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

## Knitting Times

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary_key |
| date        | datetime  | not null              |
| hour        | string    | not null              |
| address     | string    | not null              |
| city        | string    | not null              |
| host_id     | integer   | not null, indexed     |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |



## Knitting Time Enrollments

| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary_key |
| user_id         | integer   | not null, indexed     |
| knittingtime_id | integer   | not null, indexed     |
