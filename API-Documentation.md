## This web app uses the following API routes:

# User
A logged in/ logged out user can see a user's profile page, including their own
## `/api/:username`
* `GET /`

# Songs
A logged in user can view any and create/update/delete their own song
## `/:username/songs`
* `GET /:song-name`
* `GET /create`
* `POST /create`
* `GET /edit/:song-name`
* `PUT /edit/:song-name`
* `DELETE /:song-name`

# Comments
A logged in user may view/create/update/delete their own comments on a song without causing a refresh/redirect.
## `/:username/songs/:song-name/comments`
* `POST /create`
* `DELETE /:id`
* `PUT /:id`



## /users
- `GET /:id` get user by Id
- `POST /` create a new user
- `PUT /:id` edit user profile
- `DELETE /:id` delete user

## /songs
- `GET /:song-name`
- `GET /create`
- `POST /create`
- `PUT /:song-name`
- `DELETE /:song-name`

## /comments
- `POST /`
- `PUT /:id`
- `DELETE /:id`

## /session
- `GET /`
- `POST /`
- `DELETE /`
