# Frontend

## /login
### Log in page
This page displays a log in form
* `GET /login`
* `POST /login`

## /signup
### Sign up page
This page displays a signup form.
* `GET /signup`
* `POST /signup`

## /user
### /
This page displays the user's profile page
* `GET /user`

### /create
This page creates a new song
* `GET /track/create`
* `POST /track/create`

### /:song-name
This page displays a specific song from a user
* `GET /user/:song-name`
* `DELETE /user/:song-name`
* `PUT /user/:song-name`