# User Stories
## Users
### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
    * When I'm on the /signup page:
        * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
        * I would like the website to log me in upon successful completion of the sign-up form.
            * So that I can seamlessly access the site's functionality
    * When I enter invalid data on the sign-up form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
        * So that I can try again without needing to refill forms I entered valid data into.
### Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
    * When I'm on the /login page:
        * I would like to be able to enter my email and password on a clearly laid out form.
        * I would like the website to log me in upon successful completion of the lob-up form.
            * So that I can seamlessly access the site's functionality
    * When I enter invalid data on the log-up form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
            * So that I can try again without needing to refill forms I entered valid data into.
### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
    * When I'm on either the /signup or /login pages:
        * I can click on a Demo User button to log me in and allow me access as a normal user.
            * So that I can test the site's features and functionality without needing to stop and enter credentials.
### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
    * While on any page of the site:
        * I can log out of my account and be redirected to the splash page.
            * So that I can easily log out to keep my information secure.
## Events
### Create Events
* As a logged in user, I want to be able to create new Events.
    * When I'm on the /users/:userId or /events/:eventId pages:
        * I can fill out the New Event form and submit a new Event.
            * So that I can submit matches and track my performance.
### Viewing Events
* As a logged in user, I want to be able to view a selection of the events that I've been a part of.
    * When I'm on the /users/:userId or /events/:eventId pages:
        * I can view the events I've competed in.
            * So that I can select a particular event and view the matches related to it.
### Updating Events
* As a logged in user, I want to be able to edit my events by clicking an Edit button associated with the Event.
    * When I'm on the /events/:eventId page:
        * I can click "Edit" to make permanent changes to Events I've been a part of.
            * So that I can fix any errors I make in my Events.
### Deleting Events
* As a logged in user, I want to be able to delete my events by clicking a Delete button associated with the Event.
    * When I'm on the /events/:eventId page:
        * I can click "Delete" to delete an Event I've been a part of.
            * So that I can remove Events that are redundant or extraneous.
## Matches
### Creating Matches
* As a logged in user, I want to be able to create new Matches.
    * When I'm on the /events/:eventId page:
        * I can fill out the New Match form and submit a new Match.
            * So that I can submit match information and track my performance.
### Viewing Matches
* As a logged in user, I want to be able to view a selection of the matches that I've been a part of.
    * When I'm on the /events/:eventId or /matches/:matchId pages:
        * I can view the matches I've competed in.
            * So that I can the details of a particular match I've competed in.
### Updating Matches
* As a logged in user, I want to be able to edit my Matches by clicking an Edit button associated with the Match.
    * When I'm on the events/:eventId/matches or /matches/:matchId pages:
        * I can click "Edit" to make permanent changes to Matches I've been a part of.
            * So that I can fix any errors I make in my Matches.
### Deleting Matches
* As a logged in user, I want to be able to delete my Matches by clicking an Delete button associated with the Match.
    * When I'm on the events/:eventId or /matches/:matchId pages:
        * I can click "Delete" to remove Matches I've been a part of.
            * So that I can remove redundant or extraneous Matches.
## Decks
### Creating Decks
* As a logged in user, I want to be able to create decks.
    * When I'm on the users/:userId page:
        * I can fill out the deck form and submit a new Deck.
            * So that I can track its performance through the matches it competes in.
### Viewing Decks
* As a logged in or logged out user, I want to be able to view specific Decks.
    * When I'm on the /decks/:deckId page:
        * I can view the content of the Deck and its related performance data
### Updating Decks
* As a logged in user, I want to be able to edit my decks by clicking an Edit button associated with the Deck.
    * When I'm on the /decks/:deckId or /user/:userId or /matches/:matchId pages:
        * I can click "Edit" to make permanent changes to Decks I have posted.
            * So that I can keep my decks up to date as I change them in the physical world.
### Deleting Decks
* As a logged in user, I want to be able to delete my decks by clicking a Delete button associated with the Deck.
    * When I'm on the /decks/:deckId or /user/:userId or /matches/:matchId pages:
        * I can click "Delete" to remove the Deck I have posted.
            * So that I can remove the decks that I have deconstructed in the physical world.
## Cards
* As a logged in or logged out user, I want to be able to view cards in a specific deck.
    * When I'm on the /decks/:deckId page:
        * I can view the card images by hovering over them in the decklist container, as well as see deck stats based on the cards that make it up.