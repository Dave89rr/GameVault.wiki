# Users

## Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
* When I enter invalid data on the sign-up form:
  * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
  * So that I can try again without needing to refill forms I entered valid data into.

## Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
* When I enter invalid data on the log-up form:
  * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.


## Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to `/`.
      * So that I can easily log out to keep my information secure.

# Game Vault

## Creating Game Vault

* As a logged in user, I want to be able to:
  * When I'm on `/collections/create`
    * Create a new collection
      * So that I can create a collection to late organize my video games by categories (i.e. RPG collection, vs FPS collection)
  * When I'm on `/collections/:collectionId/games`
    * Add a game to a collection
      * So that I can flesh out the collection by adding games that I want to have in that collection
* As a logged out user, I want to be able to:
  * When I'm on `/sign-up`
    * Create a new account
      * So that I can start creating collections of my own

## View Game Vault
* As a logged in user, I want to be able to:
  * When I'm on `/users/:userId`
    * View my own (or other users') collections
  * When I'm on `/collections/:collectionId`
    * View a specific collection
  * When I'm on `/games/:gameId`
    * View a specific game
      * So I can see information about a specific game 
      
* As a logged out user, I want to be able to:
  * When I'm on `/`
    * View the home page so that I have an idea what the website is about
      * So that I can make a decision if I want to sign up for an account

## Updating Game Vault

* As a logged in user, I want to be able to:
  * When I'm on `/collections/:collectionId`
    * I can edit my collection's name or description
      * So I can keep my collection up-to-date
  * When I'm on `/users/:userId`
    * Edit my profile
      * So that I can keep my profile up-to-date
  * When I'm on `/games/:gameId`
    * Edit my played status
      * So I can show off what games I've been completed

## Deleting Game Vault

* As a logged in user, I want to be able to:
  * When I'm on `/collections/:collectionId`
    * Delete my collection(s)
      * So I can better organize my vault (i.e. delete a duplicate collection, etc)
  * When I'm on `/users/:userId`
    * Delete my profile
      * So I can remove traces of me using this site


# Reviews

## Create Reviews

- When I'm on `/games/:gameId`
    * I want to add a review to a game
      * So that I can share my opinion on a specific game

## View Reviews
- When I'm on `/games/:gameId`
    * I want to view a specific game's reviews
      - So I can view other users' opinions on the game
    * I can click a review and it takes me to `/users/:userId`
      - So I can view their page and collections

## Update Reviews

* When I'm on `/reviews/:reviewId`
    * Edit my reviews
      * So I can fix issues with my original review OR change my opinion about the game

## Delete Reviews

 * When I'm on `/reviews/:reviewId`
    * Delete my review(s)
      * So I can rescind my opinion about a game