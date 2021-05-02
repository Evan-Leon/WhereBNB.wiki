# Postgres Database Schema
## `users`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `email`           | string    | not null, indexed, unique      |
| `name`            | string    | not null, indexed              |
| `password_digest` | string    | not null                       |
| `session_token`   | string    | not null, indexed, unique      |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ index on `email, unique: true`
+ index on `name`
+ index on `session_token, unique: true`

## `listings`
| column name       | data type | details                           |
|:------------------|:---------:|:----------------------------------|
| `id`              | integer   | not null, primary key             |
| `title`           | text      | not null, limit: 280              |
| `description`     | text      | not null                          |
| `location`        | string    | not null, indexed                 |
| `host_id`         | integer   | not null, indexed, foreign key    |
| `created_at`      | datetime  | not null                          |
| `updated_at`      | datetime  | not null                          |

+ index on `host_id`
+ `host_id` references `users`
+ index on `location`

## `bookings`
| column name       | data type | details                           |
|:------------------|:---------:|:----------------------------------|
| `id`              | integer   | not null, primary key             |
| `dates`           | date      | not null, indexed                 |
| `guest_id`        | integer   | not null, indexed, foreign key    |
| `listing_id`      | integer   | not null, indexed, foreign key    |
| `created_at`      | datetime  | not null                          |
| `updated_at`      | datetime  | not null                          |

+ index on `guest_id`
+ index on `listing_id`
+ index on `dates`
+ `guest_id` references `users`
+ `listing_id` references `listings`

## `reviews` 
| column name       | data type | details                           |
|:------------------|:---------:|:----------------------------------|
| `id`              | integer   | not null, primary key             |
| `body`            | text      | not null, limit: 280              |
| `rating`          | integer   | not null, limit: 5                |
| `guest_id`        | integer   | not null, indexed, foreign key    |
| `listing_id`      | integer   | not null, indexed, foreign key    |
| `booking_id`      | integer   | not null, indexed, foreign key    |
| `created_at`      | datetime  | not null                          |
| `updated_at`      | datetime  | not null                          |

+ index on `guest_id`
+ index on `listing_id`
+ index on `booking_id`
+ `guest_id` references `users`
+ `listing_id` references `listings`
+ `booking_id` references `bookings`

# Bonuses
## `saved_lists`
| column name       | data type | details                           |
|:------------------|:---------:|:----------------------------------|
| `id`              | integer   | not null, primary key             |
| `list_title`      | text      | not null, limit: 280              |
| `listing_id`      | integer   | not null, indexed, foreign key    |
| `created_at`      | datetime  | not null                          |
| `updated_at`      | datetime  | not null                          |

+ index on `listing_id`
+ `listing_id` references `listings`





