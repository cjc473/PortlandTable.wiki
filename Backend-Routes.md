## HTML
* GET / StaticPagesController#root

## API Endpoints

## users
* `POST /api/users` - sign up
* `GET /api/users/:userId` - show page info for user profile

## session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

## restaurants
* `GET /api/restaurants` - returns restaurants within index/search/filter params
* `GET /api/restaurants/:id` - returns a restaurant

## reservations
* `GET /api/reservations` - returns upcoming reservations for a user or restaurant
* `POST /api/reservations` - create a reservation
* `PATCH /api/reservations/:id` - edit an upcoming reservation
* `DELETE /api/reservations/:id` - cancel an upcoming reservation

## reviews
* `GET /api/reviews` - returns reviews for a restaurant or by a user
* `POST /api/reviews` - create a review
* `PATCH /api/reviews/:id` - edit a review
* `DELETE /api/reviews/:id` - delete a review
