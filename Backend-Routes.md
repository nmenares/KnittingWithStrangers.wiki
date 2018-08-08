# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users` 
* `GET /api/users` - user info and user's knitting times info.
* `POST /api/users` - sign up
* `GET api/users/:userId` - user showpage
* `PATCH api/users/:userId` - update user information

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `knitting times`
* `GET /api/knittingtimes` - index relevant knittingtimes
* `GET /api/knittingtimes/:knittingtimeId` - show a specific knittingtime
* `POST /api/knittingtimes` - create a new knittingtime
* `PATCH /api/knittingtimes/:knittingtimeId` - update a specific knittingtime
* `DELETE /api/knittingtimes/:knittingtimeId` - delete a knittingtime

### `knitting times enrollments`
* `POST /api/knittingtimes/:knittingtimeId/enrollments` - book a new knittingtime
* `DELETE /api/enrollments/:enrollmentid` - delete an existing knittingtime

### `area`
* `POST /api/areas` - create a new area
