# BitBabble User Stories

## 0. Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the /signup page:
      * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
      * I would like the website to log me in upon successful completion of the sign-up form.
         * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
         * So that I can try again without needing to refill forms I entered valid data into.

### Log In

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
         * I can log out of my account and be redirected to a the homepage of the site. 
            * So that I can easily log out to keep my information secure.

## 1. Bytespaces

### Create a Bytespace
   * As a logged in user, I want to be able to create new bytespaces via an easy to use Create Bytespace button which is part of the navigation bar.
      * While on any page of the site:
         * I can create and submit a new bytespace to be created
            * So that I can have a space to work with my colleagues. 

### View Bytespaces  
   
   * As a logged in user, I want to be able to view all public bytespaces via an easy to use view bytespaces button which is part of the navigation bar.
      * While on any page of the site:
         * I click a button and a modal pops up with all of the public bytespaces to join. 
            * So that I can collaborate with my colleagues and others. 

### Edit a Bytespace

   * As a logged in user in a bytespace, I want to be able to edit any bytespace details for spaces that are created by me. 
      *When I am on the `/bytespace/:id` page:
         * I can click on the bytespace name drop down and select edit details to make permanent changes to the bytespace I have created.
            * So that I can update and/or fix any details that need to be changed. 

### Delete a Bytespace

   * As a logged in user in a bytespace, I want to be able to delete a bytespace for spaces that are created by me. 
      *When I am on the `/bytespace/:id` page:
         * I can click on the bytespace name drop down and select delete bytespace to bring up a modal to confirm if I want to permanently delete a bytespace.
            * So that I can delete any bytespaces that are no longer needed.  

## 2. Bytestreams

### Create a Bytestream
   * As a logged in user, I want to be able to create new bytestreams via an easy to use Create Bytestream button which is part of the navigation bar.
      * While on any page of the site:
         * I can create and submit a new workspace to be created
            * So that I can have a space to work with my colleagues. 

### View Bytestreams  
   
   * As a logged in user, I want to be able to view all the bytestreams in my bytespace via an easy to use second side mounted nav bar which includes a drop down of all my streams.
      * While on any stream:
         * I can scroll through all of my streams in the side mounted second nav bar. 
            * So that I can collaborate with my colleagues and others across multiple streams. 

### Edit a Bytestream

   * As a logged in user in a bytestream, I want to be able to edit any bytestream details for streams that are created by me. 
      *When I am on the `/bytestream/:id` page:
         * I can click on the bytestream name drop down and select edit details to make permanent changes to the bytestream I have created.
            * So that I can update and/or fix any details that need to be changed. 

### Delete a Bytestream
   * As a logged in user in a bytestream, I want to be able to delete a bytestream for streams that are created by me. 
      *When I am on the `/bytestream/:id` page:
         * I can click on the bytestream name drop down and select delete bytestream to bring up a modal to confirm if I want to permanently delete a stream.
            * So that I can delete any bytestreams that are no longer needed. 

