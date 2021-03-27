# User Stories

# Logged Out User
## Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
    * When I'm on the `/signup` page:
       * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
       * I would like the website to log me in upon successful completion of the sign-up form.
       * So that I can seamlessly access the site's functionality
## Log In
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
   * When I'm on the `/login` page:
      * I would like to be able to enter my email and password on a clearly laid out form.
      * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality.
   * When I enter invalid data on the sign-up form:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.
   * When I enter invalid data on the log-up form:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password), so that I can try again without needing to refill forms I entered valid data into.

## Viewable Features
* As a logged out user, I want to be able to view stories
* As a logged out user, I want to be able to view comments on users' stories
* As a logged out user, I want to be able to view a user's followers
   * By clicking on the <followers> button on the user's home page

# Logged In User
## Log Out 
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
   * While on any page of the site:
      * I can log out of my account and be redirected to a page displaying recent stories, so that I can easily log out to keep my information secure.
## Stories
* As a logged in user, I want to be able to create a new story from my profile or home page via a create page.
   * When I'm on the new story page
      * It has text fields for the title and the content of the story
      * It has a submit button to publish the story
* As a logged in user, I want to be able to edit or delete a story from the list of my stories page.
   * When I'm on my stories page
      * There are edit and delete buttons for each of my stories on the right side
   * When I'm on my edit story page
      * It has text fields for the title and the content of the story are pre-filled with existing content
      * It has a submit button to publish the story
* As a logged in user, I want to be able to see all the recent or popular stories from the users I'm following on my home page.
   * When I'm on my home page
      * There is a nav bar
      * The top left section of the body has popular and recent articles of my followers
      * The top right section of the body has icons of my followers linking to their home page
      * The middle body section has trending stories

## Comments
* As a logged in user, I want to be able to view comments on another user's stories.
   * When I click the comments button on the user's story to open up the comments side pane
* As a logged in user, I want to be able to add/edit/delete my comment on another user's story.
   * When I am viewing a user's story
      * The comments and the option to add/edit/delete my comment shows up on the side pane

## Follows & Feed
* As a logged in user, I want to be able to see all the users I'm following as icons in a section on my homepage.
* As a logged in user, I want to be able to view a user's followers
   * By clicking on the <followers> button on the user's home page

## Likes 
* As a logged in user, I want to be able to toggle like/unlike other users' stories
* As a logged in user, I want to be able to toggle like/unlike other users' comments

# Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
   * When I'm on either the `/signup` or `/login` pages:
      * I can click on a Demo User button to log me in and allow me access as a normal user, so that I can test the site's features and functionality without needing to stop and enter credentials.