# auth0-service
## isAuthenticated()
Checks authentication returns boolean 

## getUser
returns user

# friend-request-service
## newRequest()
creates post request passing through Friend request and token

## getRequests()
gets request using Authorization header returns array of friend requests

## accept()
put request to update friends list to contain new friend information

## deny()
put request denys request 

# passenger-request-service
## getRequests()
gets request using Authorization header returns array of passenger requests

## accept
put request updating trip with new passenger data

## deny
put request denying passenger request 

# trip-service
## getCoords
get request to google maps api to get coordinates of address

## create()
post request passing through trip object to be saved in database with headers of authorization start time and end time of trip

## update()
put request passing through trip object to be updated in database with headers of authorization start time and end time of trip

## getTrips()
get request returns all trips of current user

## getTripsById()
get request returns trip of current user by unique tripId

# user-service
## update()
put request to update current user profile and preferences 

## getCurrentUser()
get request to get current user information 

## getUser()

##getFriends()

##getProfiles()

##checkIfRegistered()

##createUser()

# weather-service