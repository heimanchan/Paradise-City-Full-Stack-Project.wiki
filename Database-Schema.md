# `users`
| column name     | data type | details                      |
|-----------------|-----------|------------------------------|
| `id`            | integer   | not null, primary key        |
| `username`        | string    | not null, indexed            |
| `password_digest` | string    | not null                     |
| `session_token`   | string    | not null, indexed, unique    |
| `spot_id`         | integer   | foreign key, indexed, unique |
| `profile_picture` | string    |                              |
* index on `username`, unique: true
* index on `session_token`, unique: true
* index on `spot_id`, unique: true
* `spot_id` references `spots`

# `spots`

| **column**      | data type| details                 |
|-------------|----------|-------------------------|
| `id`          | integer  | not null, primary key   |
| `title`       | string   | not null                |
| `price`       | integer  | not null                |
| `max_guests`  | integer  | Not null                |
| `beds`        | integer  |                         |
| `bedrooms`    | integer  |                         |
| `amenities`   | array    | In a range of amenities |
| `description` | text     | Not null                |
| `address`     | string   | Not null                |
| `booked_date` | date     |                         |
| `owner_id`    | integer  | Not null, foreign key   |
| `city_id`     | integer  | Not null, foreign key   |
* `owner_id` references `users`
* index on `owner_id`
* `price` is in per night
* `city_id` references `cities`
* index on `city_id`


# `cities`
| column     | data type| details                        |
|------------|----------|--------------------------------|
| `id`         | integer  | not null, primary key          |


# bookings
| column            | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key          |
| `booked_daterange`| date      | not null                       |
| `spot_id`         | integer   | not null, indexed, foreign key |
| `owner_id`        | integer   | not null, indexed, foreign key |
| `guest_id`        | integer   | not null, indexed, foreign key |

* `owner_id`, `guest_id` references `users`
* `spot_id` references `spots`

# reviews
| column          | data type | details                  |
|------------|----------|--------------------------------|
| `id`         | integer  | not null, primary key          |
| `author_id`  | integer  | not null, indexed, foreign key |
| `spot_id`    | integer  | not null, indexed, foreign key |
| `rating`     | float    | Not null                       |
| `body`       | text     | Not null                       |
* `user_id` references `users`
* `spot_id` references `spots`
* index on :`spot_id`, :`user_id`, unique: true