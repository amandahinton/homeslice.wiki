# List of user stories for each feature and their respective acceptance criteria

## Users

### Signing up
* As a registered and unauthorized user, I want to be able to sign up for the app via a registration form.
    * When I'm on any page:
        * I would like to be able to enter my personal information and preferred password on a clearly laid out form.
        * I would like the signup functionality to be available on any page I am allowed to visit.
        * I would like the website to log me in upon successful completion of the sign-up form.
            * So that I can seamlessly access the site's functionality
    * When I enter invalid data on the sign-up form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
        * So that I can try again without needing to refill forms I entered valid data into.

### Logging in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form accessed by a button on the navigation bar.
    * When I'm on any page:
        * I would like the login functionality to be available on any page I am allowed to visit.
        * I would like to be able to enter my username/email and password on a clearly laid out form.
        * I would like the website to log me in upon successful completion of the login form.
            * So that I can seamlessly access the site's functionality
    * When I enter invalid data on the login form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid username.
            * So that I can try again without needing to refill the field I entered valid data into.

### Demo User
* As an unregistered and unauthorized user, I would like an easy-to-find and clear button to allow me to visit the site as a guest without signing up or logging in.
    * When I'm on any public page:
        * I can click on a Demo User button to log me in and allow me access as a normal user.
            * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Logging Out
* As any user, I want to log out via an easy-to-find logout button on the navigation bar.
    * While on any page of the site:
        * I can log out of my account and be redirected to the homepage.
            * So that I can easily end a session and keep my information secure.

## Homes

### Creating Homes


### Updating Homes


### Editing Homes


### Deleting Homes


## Bookings

### Creating Bookings
* As a logged in user, I want to be able to book events for my home.
    * When I find an event that I want to schedule:
        * I can book it with the click of a “Schedule” button
             * So that I can quickly and easily build a to-do list for my home.

### Viewing Bookings
* As a logged in user, I want to be able to view my all the bookings related to my home/s.
    * When I'm on my home’s page:
        * I can view all of the bookings connected to my home’s id
            * So that I can see all upcoming events scheduled for my home.

### Updating Bookings
* As a logged in user, I want to be able to edit my bookings by clicking an Edit button on the booking.
    * When I'm on my home’s page, at the booking preview:
        * I can click "Edit" to open a form to change the name, description, date, and recurrence interval of the booking
            * So that I can tailor bookings specifically for my home and easily make changes to my schedule.

### Deleting Bookings
* As a logged in user, I want to be able to delete a booking for my home.
    * When I'm on my home’s page, at the booking preview:
        * I can click "Remove" to remove a booking
        * I am offered the option to reschedule the event for a future date. (Add a new booking for same event)
            * So that I can remove buttons when I complete the task or when it is not longer applicable.

## Events

### Browsing events
* As any user, I can view a sampling of events available on the app.
    * When I'm on the homepage:
        * I can see various categories of events offered
            * So that I understand the value of the app.
* As a logged in user, I can view all available events available on the app.
    * When I'm on the homepage, event listing page, or event category page:
        * I can see the details of any event by clicking the title or image
            * So that I can learn about different events and determine if that event is relevant to my home.