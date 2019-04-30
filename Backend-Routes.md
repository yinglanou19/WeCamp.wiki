## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `listings`
* `GET /api/listings` - fetch listings
* `GET /api/listings/:id` - fetch listing
* `POST /api/listings` - create a listing
* `PATCH /api/listings/:id` - update a listing

### `bookings`
* `GET /api/bookings` - fetch a user's bookings 
* `POST /api/bookings/` - create a booking
* `DELETE /api/bookings/:id` - delete a booking

### `reviews`
* `GET /api/reviews/:id` - fetch a review 
* `POST /api/reviews` - create a review
* `DELETE /api/reviews/:id` - delete a review



