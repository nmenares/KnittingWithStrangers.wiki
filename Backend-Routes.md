# Backend Routes

## HTML
* GET / StaticPagesController#root

## API Endpoints

### users 
* GET /api/users -user info and user's knitting times info.
* POST /api/users -sign up

### session
* POST /api/session -log in
* DELETE /api/session -log out

### knitting times
* GET /api/knittingtimes -index relevant knittingtimes
* GET /api/knittingtimes/:id -show a specific knittingtime
* PATCH /api/knittingtimes/:id -update a specific knittingtime (only the host can)
* POST /api/knittingtimes -create a new knittingtime (only a user can)
* DELETE /api/knittingtimes/:id -delete a knittingtime (only the host can)

