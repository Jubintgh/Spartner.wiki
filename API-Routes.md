## users 

> * GET /api/users - returns the user information for the User Search feature
> * GET /api/users/:username - returns details on an individual user
> * PATCH /api/users/:username - updates user profile if username matches current user's username 
> * POST /api/users - sign up for Spartner

## likes

> * POST /api/likes - adds a like relationship that goes from the liker to the liked 
> * GET  /api/likes - get all the matches
//> * GET  /api/likes/praisers - gets all people that have liked the user
> * GET  /api/likes/praised - gets all people that the user has liked
> * DELETE /api/likes/:likeid - deletes the record/s with the corresponding user-id(other user)

## Answers

> * GET /api/answers - gets the answers record for the corresponding user
> * POST /api/answers - creates a new record of answers corresponding with the user
> * PUT /api/answers - updates a new record of answers corresponding with the user

## Disciplines

> * GET /api/disciplines/:userid - gets the discipline/s record of the corresponding user
> * POST /api/disciplines - creates a new record of discipline/s corresponding with the user
> * DELETE /api/disciplines/:userid - deletes a new record of discipline/s corresponding with the user