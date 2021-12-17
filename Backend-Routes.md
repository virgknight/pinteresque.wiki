# HTML
* `GET /` `StaticPagesController#root`

# API Endpoints
### `users`
* `POST /api/users` creates a new user
* `GET /api/users/:id` returns a user's profile
* `PATCH /api/users/:id` updates user's profile info (logged in user only)
* `DELETE /api/users/:id` deletes a user

### `session`
* `POST /api/session` logs in, returns current user information
* `DELETE /api/session` logs out

### `boards`
* `GET /api/boards` returns boards as specified by query params
* `GET /api/boards/:id` returns a single board
* `POST /api/boards` creates a new board
* `PATCH /api/boards/:id` updates a board's info
* `DELETE /api/boards/:id` deletes a board

### `pins`
* `GET /api/pins` returns pins as specified by query params
* `GET /api/pins/:id` returns a single pin
* `POST /api/pins` creates a new pin
* `PATCH /api/pins/:pin_id` updates a pin's info
* `DELETE /api/pins/:id` deletes a pin

### `follows`
* `POST /api/users/:user_id/follows` follows a user
* `POST /api/boards/:board_id/follows` follows a board
* `DELETE /api/follow/:id` unfollows a user or board