## `users`
* `GET /api/users/:id` sends information regarding a specific user
* `POST /api/users` new user signup
* `PUT /api/users/:id` edit user information
* `DELETE /api/users/:id` delete user account 

## `session`
* `POST /api/session` login 
* `DELETE /api/session` logout

## `listings`
* `GET /api/listings` returns listings
* `GET /api/listings/:id` return specific listing
* `POST /api/listings` create new listing
* `PUT /api/listings/:id` edit a specific listing
* `DELETE /api/listings/:id` removes a specific listing

## `reservations`
* `GET /api/reservations` returns all upcoming user reservations
* `GET /api/:listingId/reservations` returns all upcoming reservations for a specific listing
* `POST /api/:listingId/reservations` create new reservation
* `PUT /api/reservations/:id` edit a current reservation
* `DELETE /api/reservations/:id` delete reservation

## `reviews`
* `POST /api/reviews` create new review
* `PUT /api/reviews/:id` edit a review
* `DELETE /api/reviews/:id` remove a review