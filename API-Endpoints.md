# RideBuddies API Endpoints

## Users
* POST `/api/user/register`- register a new user
* POST `/api/user/login`- login a user 

## Rides
* GET `/api/rides/` - get all rides
* GET `/api/rides/view/:id` - get a ride with a specific id
* GET `/api/rides/myRides` - get all rides for a specific users
* POST `/api/rides/add` - create a new ride and save it to the database
* DELETE `/api/rides/:id` - delete a ride from the database
* POST `/api/rides/join/:id` - add a user to join a ride