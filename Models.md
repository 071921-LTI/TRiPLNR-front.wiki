# auth0User
defines an Auth0 user mode felids: 
`<br>` email
* email_verified
* name
* nickname
* picture 
* sub, for authentication purposes 

# friend-request
friend request model fields: requestId number, from- contains user object that sent request, to- contains user object for requested user

# passenger-request
model fields: requestId, from- contains user object that sent request, to- contains user object for requested user, trip - contains trip object 

# trip
model fields: tripId, destination, origin, tripName, manager, stops-list of stops, passengers-list of users, startTime, endTime, spotify - contains URL of a spotify playlist, snacks- assigned to role, navigator- assigned to role, music- User assigned to role 

# user
model fields: userId, sub - for authentication, firstName, lastName, address, trips - list of tirip objects user is in, friends - list of Users who are friends

# weather
model fields: datetime, temp, feelslike, humidity, precip, precipprob, snow, snowdepth, windgust, sindspeed, cloudcover, visibility, uvindex, severerisk, sunrise, sunset, conditions, icon