# Users 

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

### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a login/home page
      * So that I can easily log out to keep my information secure.

# Tracks

### Create Tracks (for now anyone can create in future only track owner can create)
* As a logged in user, I want to be able to post new Tracks with the appropriate details
  * When I'm on the `/tracks/new` page:
    * I can write and submit a new Track
      * For all the community to see


### Viewing Tracks
* As a logged in user, I want to be able to view a list of tracks with only basic information.
  * When I'm on the `/tracks` page:
    * I can view all  tracks.
      * So that everyone can see the tracks
* As a logged in user, I want to be able to view a specific track and its details.
  * When I'm on the `/tracks/:id` page:
    * I can view the content of the Track, as well as its attributes.
      * So that I can view the expanded details of the specific task and edit it if need be and decide if I would like to book the track(future)

### Updating Tracks
* As a logged in user, I want to be able to edit my Tracks by clicking an Edit button associated with the Track anywhere that Track appears.
  * When I'm on the `/tracks`, `/tracks/:id`,  pages:
    * I can click "Edit" to make permanent changes to Tracks I have posted.
      * So that I can fix any errors I make in my Tracks or update the timing.

### Deleting Tasks
* As a logged in user, I want to be able to delete my Tracks by clicking a Delete button associated with the Track anywhere that Track appears.
  * When I'm on the `/tracks`, `/tracks/:id`, pages:
    * I can click "Delete" to permanently delete a Track I have posted.
      * So that when I no longer need a track or the track no longer exists.

# Reviews

### Create Reviews
* As a logged in user, I want to be able to post new Reviews with the appropriate details
  * When I'm on the `/Reviews/new` page:
    * I can write and submit a new Review
      * So, other people can see what others think of the track

### Viewing Reviews
* As a logged in user, I want to be able to view a list of reviews.
  * When I'm on the `/reviews`,  page:
    * I can view all  Reviews.
      * So I can decide if the track is worth going to.

* As a logged in user, I want to be able to view a specific Review and its details.
  * When I'm on the `/Reviews/:Id` page:
    * I can view the content of the Review, as well as its attributes.
      * 

### Updating Lists
* As a logged in user, I want to be able to edit my Review by clicking an Edit button associated with the Review anywhere that Review appears.
  * When I'm on the `/reviews`, `/reviews/:reviewId`, or  `/tracks/:id/reviews` pages:
    * I can click "Edit" to make permanent changes to Reviews I have posted.
      * So that I can fix any errors I make in my Reviews or update the experience.

### Deleting Lists
* As a logged in user, I want to be able to delete my Reviews by clicking a Delete button associated with the Review anywhere that Review appears.
  * When I'm on the `/reviews`, `/reviews/:reviewId`, or `/tracks/:id/reviews` pages:
    * I can click "Delete" to permanently delete a List I have posted.
      * So that when I no longer need a List, I can get rid of it.

# Bookings (Bonus)

### Create Bookings
* As a logged in user, I want to be able to create new tags with the appropriate details
  * When I'm on the `/bookings/new` page and the `/bookings` page:
    * I can write and submit a new Booking
      * So that I can schedule open track time.

### Viewing Bookings
* As a logged in user, I want to be able to view a list of existing bookings.
  * When I'm on the `/bookings` page:
    * I can view all existing bookings.
      * So that I can see my existing filters
* As a logged in user, I want to be able to view a specific booking and its details.
  * When I'm on the `/booking/:id` page:
    * 
      * So that I can filter my tasks and view certain ones.

### Updating Bookings
* As a logged in user, I want to be able to edit my Booking by clicking an Edit button associated with the booking anywhere that  booking appears.
  * When I'm on the `/bookings`, `/bookings/:id`, :
    * I can click "Edit" to make permanent changes to Bookings I have posted.
      * So that I can fix any errors I make or change the date/time of a booking.

### Deleting Tags
* As a logged in user, I want to be able to delete my Bookings by clicking a Delete button associated with the booking anywhere that booking appears.
  * When I'm on the `/bookings`, `/bookings/:id`, :
    * I can click "Delete" to permanently delete a Tag I have posted.
      * So that when I no longer need a booking or just need to cancel the booking.

