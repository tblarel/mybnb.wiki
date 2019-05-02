# HTML

* `GET /`   `StaticPagesController#root`


# API Endpoints

## `users`

* `POST /api/users`  - sign up
* `GET /api/users/:id`  - user profile

## `session`

* `POST /api/session`  - log in
* `DELETE /api/session`  - log out

## `spots`

* `GET /api/spots`  - get all spots (optionally filtered by params)
* `GET /api/spots/:id`  - get spot by id
* `PATCH /api/spots/:id`  - edit a spot
* `DELETE /api/spots/:id`  - remove a spot
* `POST /api/spots`  - create and add a new spot

## `locations`

* `GET /api/locations`  - get all locations 
* `GET /api/locations/:id`  - get location by id (view all spots for that loc)

## `bookings`

* `GET /api/bookings`  - get all bookings (filtered by current_user or spot)
* `POST /api/spots/:id/bookings`  - add a new booking to a spot
* `PATCH /api/bookings/:id`  - edit a booking
* `DELETE /api/bookings/:id`  - remove a booking

## `reviews`

* `GET /api/reviews`  - get all review (filtered by spot)
* `POST /api/spots/:id/reviews`  - add a new review to a spot
* `PATCH /api/reviews/:id`  - edit a review
* `DELETE /api/reviews/:id`  - remove a review


