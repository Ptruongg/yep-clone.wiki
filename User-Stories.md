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
    * I would like the website to log me in upon successful completion of the log-up form.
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
    * I can log out of my account and be redirected to a the landing page.
      * So that I can easily log out to keep my information secure.

## Businesses
* As a logged in user, I want to be able to create a business 
  * When a business is created, I should be able to adjust my business information.
  * When a business is created, we should be redirected to the business page.
* As a logged in user, I want the ability to edit my business info as well as delete the entire business.
* As a logged out user, I should have the ability to see other businesses on the main page and click into them
  * When a business is clicked I should be redirected to that business's page.

## Reviews
* As both a logged in and logged out user, I should have the ability to see reviews on every business.
* As a logged in user, I should be able to leave reviews on any business as well as my own.
* As a logged in user, we should be able to delete our reviews created as well as edit them.

## Bookmarks
* As a logged in user, I should have the ability to bookmark any business.
* As a logged in user, I should be able to remove a business from my bookmarks.
* As a logged out user, I should be able to see users bookmarks.

## Follows
* Logged in users will have the ability to follow other users
* Logged in users will have a profile page with a follow button.
* Both logged in and logged out users can see user profiles
  * But only logged in users have the ability to follow
* Logged in users can unfollow other users
