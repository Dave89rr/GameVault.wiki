# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Users
* A logged in user can edit their bio and icon without causing a refresh/redirect
  * `PUT /api/users/:userId`

## Collections

* A logged in user can add/drop games to a collection without causing a refresh/redirect
  * `POST /api/entries`
  * `POST /api/entries/:entryId`
* A logged in user can edit the name and description of their collections without causing a refresh/redirect
  * `PUT /api/collections/:collectionId`

## Reviews

* A logged in user may create a review without causing a refresh/redirect.
  * `POST /api/reviews`
* A logged in user may delete one of their own reviews, removing it from the list of visible reviews without causing a refresh/redirect.
  * `DELETE /api/reviews/:id`
* A logged in user may edit one of their own reviews without causing a refresh/redirect.
  * `PUT /api/reviews/:id`

## Played Status

* A logged in user can change played status on a game without causing a refresh/redirect
  * `PATCH /api/entries/:entryId`

