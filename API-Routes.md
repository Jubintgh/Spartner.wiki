## users 

> * GET /api/users - returns a list of all the users
> * GET /api/users/<int:id> - returns details on an individual user

## authentication/ authorization

> * GET /api/auth - authenticates the user
> * GET /api/auth/logout - logs the user out
> * GET /api/auth/unauthorized - return unauthorized JSON
> * POST /api/auth/login - logs the user in
> * POST /api/auth/signup - registers the new user in the database

## likes


> * GET  /api/users/<int:id>/likes/- get all the matches
> * GET  /api/users/<int:id>/likes/praisers - gets all people that have liked the user
> * GET  /api/users/<int:id>/likes/praised - gets all people that the user has liked
> * POST /api/users/<int:id>/likes/<int:id> - adds a like relationship that goes from the liker to the liked 
> * DELETE /api/users/<int:id>/likes/<int:id> - deletes the record/s with the corresponding user-id(other user)

## Answers

> * GET /api/users/<int:id>/answers/- gets the answers record for the corresponding user
> * POST /api/users/<int:id>/answers/ - creates a new record of answers corresponding with the user
> * PUT /api/users/<int:id>/answers/ - updates a new record of answers corresponding with the user

## Disciplines

> * GET /api/disciplines/<int:id> - gets the discipline/s record of the corresponding user
> * POST /api/disciplines - creates a new record of discipline/s corresponding with the user
> * DELETE /api/disciplines/<int:id> - deletes a new record of discipline/s corresponding with the user