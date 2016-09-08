This informational guide is geared towards application developers, and provides an overview of OAuth 2 roles, authorization grant types, use cases, and flows.

# OAuth Roles
OAuth defines four roles:

* Resource Owner
* Client
* Resource Server
* Authorization Server

# Login in a user :white_check_mark:

for login to work the application assumes that the user has login at least once before and that an access token already exists for the given user in order to login the following steps need to be taken 

### 1) get the access token using the username and password

 post the username and password to the API endpoint with the access token set as request authorization header 

### 2) get the JWT token using the access token 

 If the JWT token exists then  the JWT token  will be set as authorization header in the response headers

### 3) get the x-authorized-header 

with  the JWT token set as the header in the request make a request to verify JWT token if the verification is successfull 

###  4) make request 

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


# Changing user permissions

# Updating user information 

# Forgotten Password 

# Changing passwords

# Refreshing tokens 

# Deleting users


