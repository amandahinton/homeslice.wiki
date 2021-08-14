# API routes that return JSON and that will be used by the frontend routes for accessing the database from the backend

## Delete Booking
* A logged in user may delete one of their own Bookings, removing it from the list of visible Bookings without causing a refresh/redirect
    * DELETE /api/bookings/:id

## Add Booking
* A logged in user can add a booking to a home by clicking an event's 'Schedule' button, updating the database in the background without causing a refresh/redirect on the frontend.
    * POST /api/homes/:id/bookings