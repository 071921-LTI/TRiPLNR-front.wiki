# auth0User
defines an Auth0 user mode felids: 
* email: string
* email_verified: boolean
* name: string
* nickname: string
* picture: string
* sub: string for authentication purposes 

# friend-request
friend request model fields: 
* requestId: number 
* from: User
* to: User

# passenger-request
model fields:
* requestId: number 
* from: User
* to-: User
* trip: Trip

# trip
model fields:
* tripId: number
* destination: string
* origin: string
* tripName: string
* manager: User
* stops: any
* passengers: any 
* startTime: string
* endTime: null
* spotify: string 
* snacks: User
* navigator: User
* music: User

# user
model fields: 
* userId: number
* sub: string
* firstName: string
* lastName: string
* address: string
* trips: any
* friends: any
# weather
model fields: 
* datetime: string
* temp: Float32Array
* feelslike: Float32Array
* humidity: Float32Array
* precip: Float32Array
* precipprob: Float32Array
* snow: number
* snowdepth: number
* windgust: Float32Array
* windspeed: Float32Array
* cloudcover: Float32Array
* visibility: Float32Array
* uvindex: number 
* severerisk: number
* sunrise: string
* sunset: string
* conditions: string
* icon: string