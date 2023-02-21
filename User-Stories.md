# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

## Notes Feature 1

### Create Note

* As a logged in user, I want to be able to post new Product Listing.
  * When I'm on the `/home` page:
    * I can write and submit a new Plant.

### Viewing Notes

* As a logged in user, I want to be able to view a selection of the most recent notes.
  * When I'm on the `/home` page:
* As a logged in _or_ logged out user, I want to be able to view a note.
  * When I'm on the `/home/noteId` page:
    * I can view the content of the note

### Updating Notes

* As a logged in user, I want to be able to edit my Plant Product by clicking an Edit button.
  * When I'm on the /notes/noteId
    * I can click "Edit" to make permanent changes to notes I have made.
      * So that I can fix any errors I make in my Plant Listing.

### Deleting Notes

* As a logged in user, I want to be able to delete my Plant Product by clicking a Delete button associated with the Plant.
  * When I'm on the the /plants/:plantId
    * I can click "Delete" to permanently delete a Plant Product I have posted.

## Sketchpad Feature 2

### Create Sketchpad
* As a logged in user, I want to be able to post new comments and reviews on a product listing.
  * When I'm on the `/home` page:
    * I can write on the sketchpad

### View Sketchpad

* As a logged in user, I want to be able to view my sketchpad
  * When I'm on the `/home` page:
    *I can view the content of a sketchpad


### Updating Notebooks

* As a logged in user, I want to be able to edit my notebooks by clicking on the sketchpad.
  * When I'm on the /homepage:
    * I can click on the sketchpad to make permanent changes to sketchpad.

### Deleting Sketchpad

* As a logged in user, I want to be able to delete my sketchpad by removing content within the sketchpad.
  * When I'm on the the /home
    * Remove content within the sketchpad by clicking clear sketchpad.


## Notebooks 

### Create Notebooks
* As a logged in user, I want to be able to post new comments and reviews on a product listing.
  * When I'm on the `/notebook/:notebookId` page:
    * I can write and submit a new comments and/or review.
    * URL: /plants/:plantId/review

### View Notebooks

* As a logged in user, I want to be able to view a selection of the most recent Plants and its associated Comments/Reviews.
  * When I'm on the `/notebook/:notebookId` page:
    *I can view the content of a notebook


### Updating Notebooks

* As a logged in user, I want to be able to edit my notebooks by clicking an Edit button.
  * When I'm on the /notebook/:notebookId page:
    * I can click "Edit" to make permanent changes to notebooks I have made.

### Deleting Notebooks

* As a logged in user, I want to be able to delete my notebooks by clicking a Delete button.
  * When I'm on the the /notebook/:notebookId
    * I can click "Delete" to permanently delete a notebook I have made.

