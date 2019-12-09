# Backend Routes

## HTML Endpoints
* `GET /` &rarr; StaticPagesController#root

## API Endpoints
### users
* `GET /api/users/:id` &rarr; Returns a user
* `POST /api/users` &rarr; Sign Up

### session
* `POST /api/session` &rarr; Log In
* `DELETE /api/session` &rarr; Log Out

### campsites
* `GET /api/campsites` &rarr; Returns list of campsites
* `GET /api/campsites/:id` &rarr; Returns an individual campsite

### reviews
* `GET /api/reviews` &rarr; Returns list of reviews
* `POST /api/reviews` &rarr; Creates a review
* `PATCH /api/reviews/:id` &rarr; Edits a review
* `DELETE /api/reviews/:id` &rarr; Removes a review

### reservations
* `GET /api/reservations` &rarr; Returns list of reservations
* `POST /api/reservations` &rarr; Creates a reservation
* `PATCH /api/reservations/:id` &rarr; Edits a reservation
* `DELETE /api/reservations/:id` &rarr; Removes a reservation