## This web app uses the following API routes:

# Song
A logged in user can view any and create/update/delete their own song
* `GET /api/songs`
* `GET /api/songs/:song-name`
* `POST /api/songs/song-name`
* `DELETE /api/stories/:song-name`
* `PUT /api/stories/:song-name`

# Comments
A logged in user may view/create/update/delete comments on a song without causing a refresh/redirect.
* `GET /api/stories/:id/comments`
* `POST /api/stories/:id/comments`
* `DELETE /api/stories/:id/comments/:id`
* `PUT /api/stories/:id/comments/:id`