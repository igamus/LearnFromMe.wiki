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

## Courses

### Create

* As a logged-in user, I would like to be able to upload my courses through an intuitive form series (to prevent fatigue and to customize my course structure) on a `/courses/new` page
  * If I attempt to skip through filling out my form, I would like to be prevented from doing so and alerted as to how to progress
    * So that I can know what information I am missing
  * If I attempt to send bad data, I would like to be prevented from doing so and be shown validation errors without losing my current input
    * So that I can easily fix up my inputs
  * I would like to be able to navigate back-and-forth in the form series and see my input data
    * So that I can update data if I realize I've forgotten something
  * Courses should be video uploads
  * If I submit valid data, I would like the course to be created and to be navigated to its `/class/:classId` page
    * So I can see what I created
    * So that I can share knowledge!

### Read

* As an unregistered or logged-in user, I would like to be able to peruse courses by departments in respective `/:department` pages
* As an unregistered or logged-in user, I would like to see details about a specific course on a `/course/:courseId` page
  * As a logged-in user who owns the course, I would like to see videos from the course on the `/course/:courseId` page
    * To learn and grow as a human being or pass pre-calc, for whichever reason I want to use the app :)
* As a logged-in user, I would like to view all of the courses I own on a centralized `/courses/current` page from where I can navigate to their respective `/course/:courseId` pages

### Update

* As a logged-in user that has created a course, I would like to be able to update that course through a pre-populated form
  * If I submit invalid data, I would like to be stopped by validators and corrected
    * So that I can submit correct data
  * If I submit valid data, I would like to be navigated to my updated course
    * So that I can see my updates
    * So that I can maintain my course

### Delete

* As a logged-in user that has created a course, I would like to be able to delete that course
  * When I attempt to delete the course, I would like to be warned by a modal/some system with the option to 
    * Confirm, resulting in the deletion of the course
    * Change my mind, escaping the modal/system

## Shopping Cart

### Create

* As a logged-in or unregistered user, I would like to be able to click on a button on a course from the `/browse` or a `/course/:courseId` page to add the course to my cart

* I would like to be able to click a button on the cart to navigate to check-out from a `/checkout` page 
  * As a logged-in user, I would like to check-out, relating me to the course, provided the right financial information or coupon. Then, I would like to be navigated to the course page where I can consume the materials
  * As an unregistered user, I would like to be encouraged to log-in or register

### Read

* As a logged-in or unregistered user, I would like to be able to view my cart
  * At any time, from the nav bar
  * From a `/cart` page

### Update

* As a logged-in or unregistered user, I would like to be able to update my cart
  * From a `/cart` page
  * Up until my cart is empty 

### Delete

* As a logged-in or unregistered user, I would like to be able to clear my cart with the push of a single button on the `/cart` page