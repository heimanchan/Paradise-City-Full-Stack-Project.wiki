Welcome to the AirDnD Full-Stack-Project wiki! 

# users
| column          | data type | details                      |
|-----------------|-----------|------------------------------|
| id              | integer   | not null, primary key        |
| name            | string    | not null                     |
| username        | string    | not null, indexed            |
| password_digest | string    | not null                     |
| session_token   | string    | not null, indexed, unique    |
| profile_picture | string    |                              |
| created_at      | datetime  | not null                     |
| updated_at      | datetime  |                              |
* index on username, unique: true
* index on session_token, unique: true
* index on spot_id, unique: true
* spot_id references spots

# spots
| id          | integer  | not null, primary key   |
|-------------|----------|-------------------------|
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

# cities
| column     | data type| details                        |
|------------|----------|--------------------------------|
| id         | integer  | not null, primary key          |
| spot_id    | integer  | not null, indexed, foreign key |
| created_at | datetime | not null                       |
| updated_at | datetime | not null                       |

# bookings
| column          | data type | details                        |
|-----------------|-----------|--------------------------------|
| id              | integer   | not null, primary key          |
| date            | datetime  | not null                       |
| owner_id        | integer   | not null, indexed, foreign key |
| guest_id        | integer   | not null, indexed, foreign key |