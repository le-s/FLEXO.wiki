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

- index on `email, unique: true`
- index on `session_token, unique: true`

## `cars`


|column name    |  data type | details |
|---------------|------------|---------|
| `id`          | integer    |   |
| `year`        | integer    |   |
| `make`        | string     |   |
| `model`       | string     |   |
| `owner_id`    | integer    |   |
| `description` | string     |   |
| `mpg`         | integer    |   |
| `fuel_type`   | string     |   |
| `#_of_doors`  | integer    |   |
| `#_of_seats`  | integer    |   |
| `mods`        | string     |   |
| `created_at`  | datetime   | not null  |
| `updated_at`  | datetime   | not null  |

- `owner_id` refers to `users`
- index on `owner_id`

## `rentals`


|column name     |  data type | details |
|----------------|------------|---|
| `id`           | integer    |   |
| `car_id`       | integer    |   |
| `renter_id`    | integer    |   |
| `reserve_date` | date       |   |
| `return_date`  | date       |   |
| `created_at`   | datetime   | not null  |
| `updated_at`   | datetime   | not null  |

- `car_id` refers to `cars`
- `renter_id` refers to `users`
- index on `car_id`
- index on `renter_id`

## `reviews`


|column name       |  data type | details |
|------------------|------------|---|
| `id`             | integer    |   |
| `author_id`      | integer    |   |
| `rental_id`      | integer    |   |
| `body`           | text       |   |
| `rating`         | integer    |   |
| `created_at`     | datetime   | not null  |
| `updated_at`     | datetime   | not null  |

- `author_id` refers to `users`
- `rental_id` refers to `rentals`
- index of `author_id`
- index of `rental_id`