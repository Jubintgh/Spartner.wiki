## users 

> * GET /api/users - returns the user information for the User Search feature
> * GET /api/users/:username - returns details on an individual user
> * PATCH /api/users/:username - updates user profile if username matches current user's username 
> * POST /api/users - sign up for Spartner

## l

## likes

> * POST /api/likes - adds a like relationship that goes from the liker to the liked 
> * GET  /api/likes/likes-you/:userid - gets all people that like you
> * GET  /api/likes/you-like/:userid  - gets all people that you like
> * DELETE /api/likes/:userid - deletes the record/s that have the user id

## Answers

> * POST /api/answers/:userid
> * PUT /api/answers/:userid

## Coaching-Preferences

> * GET /api/preference/:userid
> * POST /api/preference/:userid

## Disciplines

> * POST /api/disciplines/:userid
> * DELETE /api/disciplines/:userid
