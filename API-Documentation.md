## This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

# Stories
A logged in user can view/create/update/delete a story
* `GET /api/stories`
* `GET /api/stories/:id`
* `POST /api/stories/`
* `DELETE /api/stories/:id`
* `PUT /api/stories/:id`

# Comments
A logged in user may view/create/update/delete comments on a story without causing a refresh/redirect.
* `GET /api/stories/:id/comments`
* `POST /api/stories/:id/comments`
* `DELETE /api/stories/:id/comments/:id`
* `PUT /api/stories/:id/comments/:id`

# Likes
A logged in user can like or unlike a story or comment with visible confirmation without causing a refresh/redirect.
* `POST /api/stories/:id/likes`
* `POST /api/comments/:id/likes`
* `DELETE /api/stories/:id/likes`
* `DELETE /api/comments/:id/likes`

# Follows
A logged in user can follow or unfollow another user without causing a refresh/redirect.
* `GET /api/users/:id/following`
* `GET /api/users/:id/followers`
* `POST /api/users/:id`
* `DELETE /api/users/:id`