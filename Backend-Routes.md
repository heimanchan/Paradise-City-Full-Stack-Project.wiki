# HTML
* GET / StaticPagesController#root

# API Endpoints
### `users`
* `POST /api/users` -Sign up
* `GET /api/users/:id` -User show page

### `session`
* `POST /api/session` -Log in
* `DELETE /api/session` -Log out

### `spots`
* `GET /api/listings` - All spots index
* `GET /api/listings/:id` - Show a specific spot
* `POST /api/listings` - Create a new spot
* `PATCH /api/listings/:id` - Edit a specific spot
* `DELETE /api/listings/:id` - Remove a spot

### `bookings`
* `GET /api/users/:id/bookings` -User show page shows index of all their bookings
* `POST /api/bookings` -Make a booking for a spot
* `PATCH /api/bookings/:id` -Edit a booking
* `DELETE /api/bookings/:id` -Cancel a booking

### `reviews`
* `GET /api/listings/:id/reviews` -Spot show page shows index of all its reviews
* `POST /api/reviews` -Write a review
* `DELETE /api/reviews/:id` -Delete a review