# Frontend Routes

* /login - display log in form
* /dashboard - user's home page
* /post/new - create post
* /post/:id - view post
* /workouts - view your workouts (page to display all workouts cleanly in a table)
* /post/:id/workouts/new - create workout
* /post/:id/workouts/:workout_id - view workout
* /post/:id/photos/new - create photo
* /post/:id/photos/:photo_id - view photo



# API Endpoints

## Users
* POST /api/users - create user (create)
* GET /api/users/:id - show/profile page (show)

## Session
* POST api/session - log in (create)
* DELETE api/session - log out (destroy)

## Posts
* GET /api/workouts - gets all workouts for a user (index)
* GET /api/workouts/:id - shows the specific workout (show)
* POST /api/workouts - creates a new workout (create)
* PATCH /api/workouts/:id - edits a workout (update)
* DELETE /api/workouts/:id - deletes a workout (destroy)

## Workouts
* GET /api/workouts/:id - shows the specific workout (show)
* POST /api/workouts - creates a new workout (create)
* PATCH /api/workouts/:id - edits a workout (update)
* DELETE /api/workouts/:id - deletes a workout (destroy)

## Photos
* GET /api/photos/:id - shows the specific photo (show)
* POST /api/photos - creates a new photo (create)
* PATCH /api/photos/:id - edits a photo (update)
* DELETE /api/photos/:id - deletes a photo (destroy)

## Comments
* GET /api/comments/:id - shows the specific comment (show)
* POST /api/comments - creates a new comment (create)
* PATCH /api/comments/:id - edits a comment (update)
* DELETE /api/comments/:id - deletes a comment (destroy)

## Likes
* GET /api/likes/:id - shows the specific like (show)
* POST /api/likes - creates a new like (create)
* PATCH /api/likes/:id - edits a like (update)
* DELETE /api/likes/:id - deletes a like (destroy)