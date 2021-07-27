## HTML
- `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
- `GET /api/users` - user information of boards and pins
- `POST /api/users` - sign up

### `session`
- `POST /api/session` - log in
- `DELETE /api/session` - log out

### `boards`
- `POST /api/posts` - create a post
- `GET /api/posts/:post_id` - post show page
- `PATCH /api/posts/:id` - edit signed in user's own post
- `DELETE /api/posts/:id` - delete signed in user's own post