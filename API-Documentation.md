# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Collections

* A logged in user add games to a collection without causing a refresh/redirect
  * `POST /api/entries`

## Played Status

* A logged in user can change played status on a game without causing a refresh/redirect
  * `PATCH /api/entries/:entryId`


## Reviews

* A logged in user may create one of their own reviews, publishing it without causing a refresh/redirect.
  * `POST /api/reviews`
* A logged in user may delete one of their own reviews, removing it from the list of visible reviews without causing a refresh/redirect.
  * `DELETE /api/reviews/:id`
* A logged in user may edit one of their own reviews **content** without causing a refresh/redirect.
  * `PUT /api/reviews/:id`
* A logged in user may edit one of their own reviews **ratings** without causing a refresh/redirect.
  * `PUT /api/reviews/:id`


Bonus Features:

* Pop-up login form
* Pop-up new collection form
