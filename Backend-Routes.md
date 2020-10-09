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
   * `GET api/restaurants` - list all restaurants 
   * `GET api/restaurants/:id` - list 1 restaurant by the wildcard 
### `reviews`
   * `GET api/restaurants/restaurant_id/reviews` - list all reviews from the restaurant 
   * `POST api/restaurants/restaurant_id/reviews` - create new review 
   * `DELETE api/restaurants/restaurant_id/reviews` - delete review 
### `reservations`
   * `POST api/restaurants/:id/reservation` - make new reservation
   * `PATCH api/restaurants/:id/reservations/:id ` - edit reservation
   * `DELETE api/restaurants/:id/reservations/:id` - cancel reservation
### `cities`
   * `GET api/city_name` - list all restaurant from a filter city 