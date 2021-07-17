## users 

> * GET /api/users - returns the user information for the User Search feature
> * GET /api/users/:username - returns details on an individual user
> * PATCH /api/users/:username - updates user profile if username matches current user's username 
> * POST /api/users - sign up for Spartner

## likes

> * POST /api/likes/:userid - adds a like relationship that goes from the liker to the liked 
> * GET  /api/likes/likes-you/:userid - gets all people that like you
> * GET  /api/likes/you-like/:userid  - gets all people that you like
> * DELETE /api/likes/:userid - deletes the record/s with the corresponding user-id(other user)

## Answers

> * GET /api/answers/:userid - gets the answers record for the corresponding user
> * POST /api/answers/:userid - creates a new record of answers corresponding with the user
> * PUT /api/answers/:userid - updates a new record of answers corresponding with the user

## Disciplines

> * GET /api/disciplines/:userid - gets the discipline/s record of the corresponding user
> * POST /api/disciplines/:userid - creates a new record of discipline/s corresponding with the user
> * DELETE /api/disciplines/:userid - deletes a new record of discipline/s corresponding with the user