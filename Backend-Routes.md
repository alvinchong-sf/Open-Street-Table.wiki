# Backend Routes

## HTML
   * `GET /` `StaticPagesController#root`

## API Endpoints 
### `users`
   * `GET api/users` - displays popular restaurants and the search restaurant feature for making reservation
   * `POST api/users` - sign up

### `session`
   * `POST /api/session` - log in
   * `DELETE /api/session` -log out

### `restaurants`
   * `GET api/cities/:id/restaurants` - list all restaurants from a filter city
   * `GET api/restaurants/:id` - list 1 restaurant by the wildcard 
### `reviews`
   * `POST api/reviews` - create new review 
   * `PATCH api/reviews/:id` - edit review 
   * `DELETE api/reviews/:id` - delete review 
### `reservations`
   * `POST api/reservation` - make new reservation
   * `PATCH api/reservations/:id ` - edit reservation
   * `DELETE api/reservations/:id` - cancel reservation