## HTML
- `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
- `GET /api/users` - user information of boards and pins
- `GET /api/users/:id` - specific user's information of boards and pins
- `POST /api/users` - sign up

### `session`
- `POST /api/session` - log in
- `DELETE /api/session` - log out

### `boards`
- `GET /api/users/:user_id/boards` - all of a specified user's boards
- `GET /api/boards/:id` - specific board
- `POST /api/boards` - create a board
- `PATCH /api/boards/:id` - edit a board
- `DELETE /api/boards/:id` - delete a board

### `pins`
- `GET /api/users/:user_id/pins` - all of a specified user's pins
- `GET /api/pins/:id` - specific pin
- `POST /api/pins` - create a pin
- `PATCH /api/pins/:id` - edit a pin
- `DELETE /api/pins/:id` - delete a pin

### `follows`
- `POST /api/follows/` - creates a follow
- `DELETE /api/follows/:id` - deletes the specified one way follow pair