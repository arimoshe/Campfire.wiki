# Backend Routes

## HTML 

+ `GET /` - `StaticPagesController#root`

## API Endpoints

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `users`

+ `GET /api/users/:id` returns profile information about the user
+ `POST /api/users` - sign up

### `spots`

+ `GET /api/spots` - returns relevant spots (filtered by `filters`)
+ `GET /api/spots/:spotId` = returns a spot

### `bookings`
+ `GET /api/spots/:spotId/bookings` - returns an object with all bookings for a spot
+ `GET /api/bookings/:bookingId` - returns a booking id
+ `POST /api/bookings` - books a Spot
+ `DELETE /api/bookings/:bookingId` = cancels a booking

### `reviews`
+ `GET /api/spots/:spotId/reviews` Returns an with all reviews for a spot
+ `POST /api/reviews` Creates a review
+ `PATCH /api/reviews` - ¿Updates a review?


### `activites`
+ `GET /api/spot/:spotId/activities` - returns all activities for spotId


### `features`
+ `GET /api/spot/:spotId/features` - returns all features for spotId