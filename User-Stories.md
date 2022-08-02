## Users

### Sign Up
- As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
    - When I'm on the /signup page:
        - I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
        - I would like the website to log me in upon successful completion of the sign-up form.
            - Petsagram should take me to my home feed page so that I can browse recent posts of accounts I'm following
    - When I enter invalid data on the sign-up form:
        - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
        - So that I can try again without needing to refill forms I entered valid data into.

### Log In
- As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
    - When I'm on the /login page:
        - I would like to be able to enter my email or username and password on a clearly laid out form.
        - I would like the website to log me in upon successful completion of the log-in form.
    - When I enter invalid data on the log-in form:
        - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
        - So that I can try again without needing to refill forms I entered valid data into.

### Demo Login
- As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
    - When I'm on either the /signup or /login pages:
        - I can click on a Demo User button to log me in and allow me access as a normal user.
            - So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out
- As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
    - While on any page of the site:
        - I can log out of my account and be redirected to a page displaying popular servers.
            - So that I can easily log out to keep my information secure.

## Posts

### Upload (Create)
- As a logged in user, I want to be able to upload photos to my own feed with the option of a caption
  - So that other users who follow my account can see my posts on their feed


### View (Read)
- As a logged in user, I want to be able to scroll on my home feed and see all of the recent posts of accounts I'm following 
- I also want to be able to see all of the photos I uploaded on my profile page
- When I click on one of my photos on my profile page, a modal of that of that post will pop up 
_ I want to be able to view all the posts of a specific user on their profile page

### Edit (Update)
- I want to be able to be able to edit my post from both my feed and my profile
- There should be a button on my post that I can click on to access the menu modal
  - On the menu pop up, there should be an edit option that allows me to access the edit form through a modal
    - I should only be able to edit my caption 

### Delete
- I want to be able to delete my post from both my feed and my profile
- There should be a button on my post that I can click on to access the menu modal
  - On the menu pop up, there should be a delete option that allows me to dynamically delete my post 
    - Upon clicking delete, a modal will pop up to confirm my action 
    - Upon deleting my post, I will no longer see it on my profile or feed

## Comments

### Add (Create)
- As a logged in user, I want to be able to comment on the posts of other accounts I am following
- I also want to be able comment or reply to comments on my own post

### View (Read)
- As a logged in user, I want to be able to see all the comments on my posts as well as all the comments on posts of other accounts

### Edit (Update)
- As a logged in user, I want to be able to edit the comments I made on other users posts

### Delete
- As a logged in user, I want to be able to delete the comments I've made on other users posts

