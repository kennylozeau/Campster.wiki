# Backend Routes

## HTML Endpoints
* `GET /` &rarr; StaticPagesController#root

## API Endpoints
### users
* `POST /api/users` &rarr; Sign Up

### session
* `POST /api/session` &rarr; Log In
* `DELETE /api/session` &rarr; Log Out

### campsites
* `GET /api/campsites` &rarr; Returns list of campsites
* `GET /api/campsites/:id` &rarr; Returns an individual campsite

### reviews
* `GET /api/reviews` &rarr; Returns list of reviews
* `GET /api/reviews/:id` &rarr; Returns an individual review
* `POST /api/reviews` &rarr; Creates a review
* `PATCH /api/reviews/:id` &rarr; Edits a review
* `DELETE /api/reviews/:id` &rarr; Removes a review

### reservations
* `GET /api/reservations` &rarr; Returns list of reservations
* `GET /api/reservations/:id` &rarr; Returns an individual reservation
* `POST /api/reservations` &rarr; Creates a reservation
* `PATCH /api/reservations/:id` &rarr; Edits a reservation
* `DELETE /api/reservations/:id` &rarr; Removes a reservation