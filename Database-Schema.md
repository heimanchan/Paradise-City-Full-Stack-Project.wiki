## `users`
| column name     | data type | details                      |
|-----------------|-----------|------------------------------|
| `id`            | integer   | not null, primary key        |
| `username`        | string    | not null, indexed            |
| `first_name`      | string    | not null                     |
| `last_name`       | string    | not null                     |
| `password_digest` | string    | not null                     |
| `session_token`   | string    | not null, indexed, unique    |
* index on `username`, unique: true
* index on `session_token`, unique: true

## `spots`
| column      | data type| details                 |
|-------------|----------|-------------------------|
| `id`          | integer  | not null, primary key   |
| `title`       | string   | not null                |
| `price`       | integer  | not null                |
| `max_guests`  | integer  | Not null                |
| `num_beds`        | integer  |                         |
| `num_bedrooms`    | integer  |                         |
| `amenities`   | array    | In a range of amenities |
| `description` | text     | Not null                |
| `address`     | string   | Not null                |
| `ratings`     | integer  | Not null                |
| `owner_id`    | integer  | Not null, foreign key   |
| `city_id`     | integer  | Not null, foreign key   |

* `owner_id` references `users`
* index on `owner_id`
* `price` is in per night
* `city_id` references `cities`
* index on `city_id`

## `cities`
| column     | data type| details                        |
|------------|----------|--------------------------------|
| `id`         | integer  | not null, primary key          |
| `name`         | string  | not null         |

## `bookings`
| column          | data type | details                        |
|-----------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key          |
| `start_date`      | datetime  | not null                       |
| `end_date`        | datetime  | not null                       |
| `spot_id`         | integer   | not null, indexed, foreign key |
| `owner_id`        | integer   | not null, indexed, foreign key |
| `guest_id`        | integer   | not null, indexed, foreign key |
| `num_guests`      | datetime  | not null                       |

* `spot_id` references `spots`
*  `owner_id`, `guest_id` references `users`


## `reviews`
| column          | data type | details                  |
|------------|----------|--------------------------------|
| `id`         | integer  | not null, primary key          |
| `author_id`  | integer  | not null, indexed, foreign key |
| `spot_id`    | integer  | not null, indexed, foreign key |
| `ratings`     | float    | Not null                       |
| `body`       | text     | Not null                       |

* `user_id` references `users`
* `spot_id` references `spots`
* index on :`spot_id`, :`user_id`, unique: true

## `user_reviews`
| column name | data type | details              |
|-------------|-----------|----------------------|
| `author_id`   | integer   | indexed, foreign key |
| `review_id`   | integer   | indexed, foreign key |
* `author_id` references `users`
* `review_id` references `reviews`

## `spot_reviews`
| column name | data type | details              |
|-------------|-----------|----------------------|
| `spot_id`   | integer   | indexed, foreign key |
| `review_id` | integer   | indexed, foreign key |
* `spot_id` references `spots`
* `review_id` references `reviews`


## `owner_spots`
| column name | data type | details              |
|-------------|-----------|----------------------|
| `owner_id`  | integer   | indexed, foreign key |
| `spot_id`   | integer   | indexed, foreign key |
* `owner_id` references `users`
* `spot_id` references `spots`

## `city_spots`
| column name | data type | details              |
|-------------|-----------|----------------------|
| `city_id`   | integer   | indexed, foreign key |
| `spot_id`   | integer   | indexed, foreign key |
* `city_id` references `city`
* `spot_id` references `spots`

## `user_bookings`
| column name  | data type | details              |
|--------------|-----------|----------------------|
| `user_id`    | integer   | indexed, foreign key |
| `booking_id` | integer   | indexed, foreign key |
* `user_id` references `users`
* `booking_id` references `bookings`