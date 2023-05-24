## HTML

+ `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### `users`
+ `GET /api/users/:id` - returns a user with the specified id
+ `POST /api/users` - Creates a user using the provided email, username and password
+ `PATCH /api/users/:id` - edits a user with the provided username and password


### `session`
+ `GET /api/session` - restore session
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `businesses`
+ `GET /api/businesses` - returns a list of all businesses
+ `GET /api/chirps/:id` - returns the business specified by the id 

### `reviews`
+ `GET /api/reviews/:id` - returns review specified by id
+ `POST /api/reviews` - creates a review
+ `PATCH /api/reviews/:id` - edit a review
+ `DELETE /api/reviews/:id` - remove a review