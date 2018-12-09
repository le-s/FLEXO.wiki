# Database Schema

## `users`

|    column name     |  data type |           details          |
|--------------------|------------|----------------------------|
| `id`               | integer    | not null, primary key      |
| `username`         | string     | not null, indexed, unique  |
| `email`            | string     | not null, indexed, unique  |
| `password_digest`  | string     | not null                   |
| `session_token`    | string     | not null, indexed, unique  |
| `created_at`       | datetime   | not null                   |
| `updated_at`       | datetime   | not null                   |


## `cars`


|column name    |  data type | details |
|---------------|------------|---------|
| `id`          | integer    |   |
| `year`        | integer    |   |
| `make`        | string     |   |
| `model`       | string     |   |
| `host_id`     | integer    |   |
| `description` | string     |   |
| `mpg`         | integer    |   |
| `fuel_type`   | string     |   |
| `#_of_doors`  | integer    |   |
| `#_of_seats`  | integer    |   |
| `mods`        | string     |   |
| `created_at`  | datetime   | not null  |
| `updated_at`  | datetime   | not null  |


## `reservations`


|column name     |  data type | details |
|----------------|------------|---|
| `id`           | integer    |   |
| `car_id`       | integer    |   |
| `guest_id`     | integer    |   |
| `reserve_date` | date       |   |
| `return_date`  | date       |   |
| `created_at`   | datetime   | not null  |
| `updated_at`   | datetime   | not null  |


## `reviews`


|column name       |  data type | details |
|------------------|------------|---|
| `id`             | integer    |   |
| `author_id`      | integer    |   |
| `reservation_id` | integer    |   |
| `body`           | text       |   |
| `rating`         | integer    |   |
| `created_at`     | datetime   | not null  |
| `updated_at`     | datetime   | not null  |
