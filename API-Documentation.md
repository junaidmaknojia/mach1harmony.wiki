## This web app uses the following API routes:

# User
A logged in/ logged out user can see a user's profile page, including their own
* `GET /api/username/songs`

# Song
A logged in user can view any and create/update/delete their own song
* `GET /api/username/songs/:song-name`
* `POST /api/username/songs/create`
* `DELETE /api/username/songs/:song-name`
* `PUT /api/username/songs/:song-name`

# Comments
A logged in user may view/create/update/delete their own comments on a song without causing a refresh/redirect.
* `GET /api/songs/:song-name/comments`
* `POST /api/songs/:song-name/comments`
* `DELETE /api/songs/:song-name/comments/:id`
* `PUT /api/songs/:song-name/comments/:id`