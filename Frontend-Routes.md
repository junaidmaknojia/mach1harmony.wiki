# Frontend

# User-Facing Routes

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
This page displays the user's stories list (aka their profile page)
* `GET /user`

### /create
This page creates a new user story
* `GET /stories/create`
* `POST /stories/create`

### /:id
This page displays a specific story the user has created
* `GET /user/:id`
* `DELETE /user/:id`
* `PUT /user/:id`