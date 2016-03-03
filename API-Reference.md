# Backend API Reference
(documentation in progress) 

The API Reference page provides an easy way for you to see the methods that are provided by back-end service and how to call them. It provides general information and explains the parameters that are required by methods when called from different languages. It includes a description of the results sent back from the API calls.

## Fetching Recommended Ad
For a front end application showing the recommended ad, this is typically the only API call you need to make. It will accept a picture of the crowd, and any accompanying meta data to recommend the best ad in the database to show.

### POST api/fetchad
**Method**: POST  
**Request Parameters**:
* crowdPic: file handle for the picture of the crowd  
* lat: (OPTIONAL) the latitude of the geolocation the request came form  
* long: (OPTIONAL) the longitude of the geolocation the request came from  

**Response**:  

    {
        bestAd: { Ad Json String },
        pythonDebug: Debug output from python process
    }

### GET api/getsessioninfo/:id
### GET api/getsessionimage/:id
### GET api/getads
### GET api/getads/:id
### GET api/getadsloc/:lat/:lng
### POST api/postrecommendation

## Persistent Authentication
You want persistent authentication if you require access to restricted resources or require alternate behavior. For example authenticated requests to /fetchAd will return recommendations only on ads that the authenticated user has on their accounts.

### POST api/login - Persistent Login  
**Method**: POST  
**Request Parameters**:
* username: Username to login 
* password: Password for login  
 
**Response**:
`{
   message: status message
}`

Initiates a persistent login session using the specified credentials. Persistent access requires the client to support sessions.

### POST api/register - Register New User
**Method**: POST  
**Request Parameters**:
* username: Username for the new user 
* password: Password for the new user
* confirmpassword: Repeat of the password  

**Response**:
`{
   message: status message
}`

Creates a new account using the given credentials 

### GET api/logout - Logout of persistent session
**Method**: GET  
**Request Parameters**: N/A  
**Response**:
`{
   message: 'successfully logged out'
}`

Creates a new account using the given credentials 

### GET api/authenticated - Current Authorization
**Method**: GET  
**Request Parameters**: N/A  
**Response**:
`{
   message: authorized/not authorized
}`

Check the status of  your current authorization for your session. Typically if the client closes the session then they are automatically logged out. 
