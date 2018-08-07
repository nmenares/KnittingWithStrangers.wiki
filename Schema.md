# Database Schema

## users

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary_key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, unique          |
| phone           | string    |                           |
| description     | textarea  | 
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* has_many :hosted_knitting_times,<br/>
  foreign_key: :host_id,<br/>
  class_name: :KnittingTime

* has_many :knitting_time_enrollments,<br/>
  foreign_key: :user_id,<br/>
  class_name: :KnittingTimeEnrollment

* has_many :knitting_times,<br/>
  through: :knitting_time_enrollments,<br/>
  source: :knitting_time

* has_many :guests,<br/>
  through: :hosted_knitting_times,<br/>
  source: :guests

## knitting_times

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary_key          |
| date        | date      | not null                       |
| start_time  | string    | not null                       |
| end_time    | string    | not null                       |
| address_1   | string    | not null                       |
| address_2   | string    | not null                       |
| city        | string    | not null                       |
| state       | string    | not null                       |
| zip         | integer   | not null                       |
| lat         | float     |                                |
| lng         | float     |                                |
| city_id     | string    | not null, indexed, foreign_key |
| host_id     | integer   | not null, indexed, foreign_key |      
| description | textarea  | not null                       |  
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* has_many :enrollments,<br/>
  foreign_key: :knittingtime_id,<br/>
  class_name: :KnittingTimeEnrollment

* has_many :guests,<br/>
  through: :enrollments,<br/>
  source: :user 

* belongs_to :host,<br/>
  foreign_key: :host_id,<br/>
  class_name: User 

* belongs_to :city,<br/>
  foreign_key: :city_id,<br/>
  class_name: :City   


## knitting_time_enrollments

| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| id              | integer   | not null, primary_key          |
| user_id         | integer   | not null, indexed, foreign_key |
| knittingtime_id | integer   | not null, indexed, foreign_key |

* belongs_to :user,<br/>
  foreign_key: :user_id,<br/>
  class_name: :User 

* belongs_to :knitting_time,<br/>
  foreign_key: :knittingtime_id,<br/>
  class_name: :KnittingTime

## cities

| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| id              | integer   | not null, primary_key          |
| name            | integer   | not null                       |

* has_many :knitting_times,<br/>
  foreign_key: :city_id,<br/>
  class_name: :KnittingTime