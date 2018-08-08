# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users` 
* `GET /api/users` - user info and user's knitting times info.
* `POST /api/users` - sign up
* `GET api/users/:user_id` - user showpage
* `PATCH api/users/:user_id` - update user information

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `knitting_times`
* `GET /api/knittingtimes` - index relevant knittingtimes
* `GET /api/knittingtimes/:knittingtime_id` - show a specific knittingtime
* `POST /api/knittingtimes` - create a new knittingtime
* `PATCH /api/knittingtimes/:knittingtime_id` - update a specific knittingtime
* `DELETE /api/knittingtimes/:knittingtime_id` - delete a knittingtime

### `knitting_times_enrollments`
* `POST /api/knittingtimes/:knittingtime_id/enrollments` - book a new knittingtime
* `DELETE /api/enrollments/:enrollment_id` - delete an existing knittingtime

### `area`
* `POST /api/areas` - create a new area
