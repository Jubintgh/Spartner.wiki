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


> * GET  /api/users/<int:id>/matches/- get all the matches
> * GET  /api/users/<int:id>/<int:id>/liked - gets all people that have liked the user
> * GET  /api/users/<int:id>/likes/ - gets all people that the user has liked
> * POST /api/users/<int:id>/<int:id>/like - adds a like relationship that goes from the liker to the liked 
> * DELETE /api/users/<int:id>/like - deletes the like record of current user with the corresponding user-id(other user)

## Answers

> * GET /api/users/<int:id>/answers/- gets the answers record for the corresponding user
> * POST /api/users/<int:id>/answers/ - creates a new record of answers corresponding with the user
> * PUT /api/users/<int:id>/answers/ - updates a new record of answers corresponding with the user
