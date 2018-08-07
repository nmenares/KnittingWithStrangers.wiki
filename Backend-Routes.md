# Backend Routes

## HTML
* GET / :point_right: StaticPagesController#root

## API Endpoints

### users 
* GET /api/users :point_right: user info and user's knitting times info.
* POST /api/users :point_right: sign up
* GET api/users/:id :point_right: user showpage

### session
* POST /api/session :point_right: log in
* DELETE /api/session :point_right: log out

### knitting times
* GET /api/knittingtimes :point_right: index relevant knittingtimes
* GET /api/knittingtimes/:id :point_right: show a specific knittingtime
* POST /api/knittingtimes :point_right: create a new knittingtime (only a user can)
* PATCH /api/knittingtimes/:id :point_right: update a specific knittingtime (only the host can)
* DELETE /api/knittingtimes/:id :point_right: delete a knittingtime (only the host can)

### knitting times enrollments
* POST /api/enrollments :point_right: book a new knittingtime (only a user can)
* PATCH /api/enrollments :point_right: update an existing knittingtime (only the host can)
* DELETE /api/enrollments :point_right: delete an existing knittingtime (only the host can)

