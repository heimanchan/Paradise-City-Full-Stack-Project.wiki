This is the database schema of the AirDnD Full-Stack-Project wiki! 

# `users`
| column          | data type | details                      |
|-----------------|-----------|------------------------------|
| `id`              | integer   | not null, primary key        |
| `name`            | string    | not null                     |
| `username`        | string    | not null, indexed            |
| `password_digest` | string    | not null                     |
| `session_token`   | string    | not null, indexed, unique    |
| `profile_picture` | string    |                              |
| `created_at`      | datetime  | not null                     |
| `updated_at`      | datetime  |                              |
* index on `username`, unique: true
* index on `session_token`, unique: true
* `spot_id` references `spots`

# spots

| column      | data type| details                 |
|-------------|----------|-------------------------|
| id          | integer  | not null, primary key   |
| title       | string   | not null                |
| price       | integer  | not null                |
| max_guests  | integer  | Not null                |
| beds        | integer  |                         |
| bedrooms    | integer  |                         |
| amenities   | array    | In a range of amenities |
| description | text     | Not null                |
| address     | string   | Not null                |
| booked_date | date     |                         |
| owner_id    | integer  | Not null, foreign key   |
| city_id     | integer  | Not null, foreign key   |
| created_at  | datetime | not null                |
| updated_at  | datetime | not null                |
* owner_id references users
* index on owner_id
* price is in per night
* city_id references city
* index on city_id

# cities
| column     | data type| details                        |
|------------|----------|--------------------------------|
| id         | integer  | not null, primary key          |
| created_at | datetime | not null                       |
| updated_at | datetime | not null                       |

# bookings
| column          | data type | details                        |
|-----------------|-----------|--------------------------------|
| id              | integer   | not null, primary key          |
| date range      | datetime  | not null                       |
| spot_id         | integer   | not null, indexed, foreign key |
| owner_id        | integer   | not null, indexed, foreign key |
| guest_id        | integer   | not null, indexed, foreign key |
| created_at      | datetime  | not null                       |
| updated_at      | datetime  | not null                       |

# reviews
| column          | data type | details                  |
|------------|----------|--------------------------------|
| id         | integer  | not null, primary key          |
| author_id  | integer  | not null, indexed, foreign key |
| spot_id    | integer  | not null, indexed, foreign key |
| rating     | float    | Not null                       |
| body       | text     | Not null                       |
| created_at | datetime | not null                       |
| updated_at | datetime | not null                       |
user_id references users
spot_id references spots
index on :spot_id, :user_id, unique: true