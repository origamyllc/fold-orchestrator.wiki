# API Authentication 

Before your application can access private data using a Fold API, it must obtain a token that grants access to that API.
In order to grant access to an API to a user the following steps need to be taken 

###  1) Get access token by username and password 

In order to use the APIs sign into the developer console with username and password this will generate the access token and return it as a response 

###  2) Exchange the user token for a JWT token 

once you have the access token you exchange the access token for the JWT token by setting it in the request header and calling get JWT token the JWT token will be added as a  response header 

###  3) Verify the JWT Token 

Next you verify the JWT Token if the verification is success full then permissions will be added to the JWT and a new JWT is created and sent back as x-authorization-header 

###  4) Make request for API key 

Each subsequent request should now have the x-authorization-header set in the request headers together with the api key  

### 5) Create an alert for the master administrator

the request for access is then queued for approval

### 6) The master admin signs in and sees the requests queued up

once the master admin sign in the queued up requests should show up on his dashboard

### 7) The master admin approves creation of API key 

at this stage a new API key  is created for the user for that API and API restrictions are added by master admin 

# Login in a user 

for login to work the application assumes that the user has login at least once before and that an access token already exists for the given user in order to login the following steps need to be taken 

### 1) get the access token using the username and password

 post the username and password to the API endpoint with the access token set as request authorization header 

### 2) next get the JWT token using the access token 

 If the JWT token exists then  the JWT token  will be set as authorization header in the response headers

### 3) next get the x-authorized-header 

with  the JWT token set as the header in the request make a request to verify JWT token if the verification is successfull 

###  4) Make request 

Each subsequent request should now have the x-authorization-header and x-transaction-id set in the request headers  

# Registering/Adding new users

as previously stated the above steps presume that an access token already exists for the user if an access token does not exists the user will have to register and wait for permission to access 

### 1) request to be given permission to api console

the user will request to be given access to api console 

### 2) create an alert for the master administrator

the request for access is then queued for approval 

### 3) the master admin signs in and sees the requests queued up 

once the master admin sign in the queued up requests should show up on his dashboard

### 4) the master admin approves adding of user 

at this stage a new access token is created for the user and a role is assigned to them 

# Attaching user to organizations 

# Changing user permissions

# Changing passwords

# Refreshing tokens 

# Deleting users



