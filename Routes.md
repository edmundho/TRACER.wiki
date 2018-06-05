## Frontend Routes

* `/login`
* `/signup`
* `/dashboard` - activity/routes feed homepage
* `/routes` - user's past routes
* `/routes/new` - new route/activity
* `/user` - user profile 
* `/routebuilder` - route builder 
* `/routes/:id` - route show


## API Endpoints

### `users`
* `GET /api/users/:id` - fetches user profile/show data
* `POST /api/users` - posts new user to database

### `routes(activities)`
* `GET /api/routes` - fetches all routes
* `POST /api/routes` - posts new routes to database

### `photos`
* `POST /api/photos` - posts new photo to database

### `comments`
* `POST /api/comments` - posts new comment to database

