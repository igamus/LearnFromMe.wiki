# MVP User Stories

## Courses

### Create

* As a logged-in user, I would like to be able to upload my courses on an intuitive form on a `/courses/new` page
  * If I attempt to send bad data, I would like to be prevented from doing so and be shown validation errors without losing my current input
    * So that I can easily fix up my inputs
  * Courses should be video uploads
  * If I submit valid data, I would like the course to be created and to be navigated to its `/course/:courseId` page
    * So I can see what I created
    * So that I can share knowledge!

### Read

* As an unregistered or logged-in user, I would like to be able to peruse all courses on a `/browse` page
* As an unregistered or logged-in user, I would like to see details about a specific course on a `/course/:courseId` page
* As a logged-in user, I would like to view all of the courses I created on a centralized `/teach` page where I can manage the courses and from where I can navigate to their respective `/learn/:courseId` pages 
  * Where I can view the videos of the courses
  * Where I have additional capacity to manage the courses
  * If I do not own these pages and attempt to access them, I would like to be redirected/unable to access the page 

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

* As a logged-in user, I would like to be able to click on a button on a course to add the course to my cart 
  * from the `/browse` page, or
  * from a `/course/:courseId` page 
* As an unregistered user, I would like to be encouraged to log-in or sign-up when I click these buttons

### Read

* As a logged-in user, I would like to be able to view my cart in the `/cart` page

### Update/Delete

* As a logged-in user, I would like to be able to update my cart on the `/cart` page, being able to remove courses
* As a logged-in user, I would like to be able to clear my cart with the push of a single button on the `/cart` page
* I would like to be able to click a button on the cart to "check-out"
  * Whereupon my cart empties and I see an alert "confirming" my "purchases" (no purchasing in MVP)

# Updated db diagram

![learningspree (8)](https://github.com/igamus/LearnFromMe/assets/80405823/43ae5a13-76e0-4207-8f61-3bd637220e5e)

# Next steps

## Previously thought to be MVP goals:
* Categories & departments
* Purchases
* Update user profiles