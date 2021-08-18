# Routes that return an HTML page that the user can interact with

All pages will have navigation bar with register/login and logout buttons. Logged in users will see a link to their profile in the nav.

## /signup
Signup will be displayed as a modal
* GET users/signup
* POST users/signup

## /login
Login will be displayed as a modal
* GET users/login
* POST users/login

## /
The homepage displays various categories of events with 2-3 events per category, with a link to see all related events. Logged in users have a button to go to their profile page. Logged out users have a register button.
* GET /

## /homes
This page shows the user's profile page, which includes their home/s and the next upcoming booking. Only the homeowner can see their homes and only their homes are displayed.
* GET homes
* POST homes

## /homes/:id
This page displays all the bookings for one of the user's homes. Only the homeowner can see the home's page. 
Bonus: calendar view of events
Bonus: icon snippet preview of events in list
* GET /homes/:id (view a home and its bookings)
* PUT /homes/:id (update a home)
* DELETE /homes/:id (delete a home)
* POST /homes/:id/bookings (add booking to home)
* DELETE /homes/:id/bookings/:id (edit or delete booking from home)

## /events
This page displays all of the events in the database. 
Bonus: filter by category
* GET /events

## /events/:id
This page displays all of the available details of an individual event with "schedule" button.
* GET /events/:id

## /bookings/new
This page, preferably modal, displays a form for creating a custom booking. This is based on one event that acts as a template to be edited.
* GET /bookings/new
* POST /bookings/new

## /bookings/:id
This page, preferably modal, displays a form with which a logged in user can edit a booking. Includes buttons to save the update or delete the event completely.
* PUT /bookings/:id
* DELETE /bookings/:id