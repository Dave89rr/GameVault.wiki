# User Routes

## `/`

### Homepage

This page displays:
* Logged In user:
  * List of games available to add to their collection
* Logged out user:
  * Welcome banner with CTA button (Sign Up) and sample of games

A logged out user will be redirected to the log-in page for most of the following routes:
* `GET /`
* `POST /entries`
* `GET /log-in`
* `GET /games/:gameId`
* `GET /sign-up`
* `GET /users/:userID`


## `/login`

### Log in page

This page displays a log in form

* `GET /login`
* `POST /login`

## `/sign-up`

### This page display s a signup form

* `GET /sign-up`
* `POST /sign-up`

## `/users/:userId`

### User's Profile page and Collections

This page displays a user's information, along with their collections of games

* `GET /users/:userId`
* `GET /collections/:collectionId`

## `/collections/:collectionId`

### Collection Page

This page displays a user's collection of games

* `GET /collections/:collectionId`
* `POST /entries`
* `GET /games/:gameId`

## `/games/:gameId`

### Game's Page

This page display's a game's information page as well as its reviews

* `GET /games/:gameId`
* `POST /entries` - Add game to collection
* `PATCH /entries/:entryId` - Edit played status of
* `POST /reviews` - Post a review
* `PATCH /reviews/:reviewId` - Edit a review
* `DELETE /reviews/:reviewId` - Delete a review
* `GET /users/:userId` - Visit a user's profile
