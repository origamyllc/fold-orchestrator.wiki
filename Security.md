# API Authentication 

Before your application can access private data using a Fold API, it must obtain a token that grants access to that API.
In order to grant access to an API to a user the following steps need to be taken 

###  1) Get access token by username and password 

In order to use the APIs sign into the developer console with username and password this will generate the access token and return it as a response 

###  2) Exchange the user token for a JWT token 

once you have the access token you exchange the access token for the JWT token by setting it in the request header and calling get JWT token the JWT token will be added as a  response header 

###  3) Verify the JWT Token 

Next you verify the JWT Token if the verification is sucessfull then permissions will be added to the JWT and a new JWT is created ans sentback as x-authorization-header 

###  4) Make request 

Each subsequent request should now have the x-authorization-header set in the request headers  

# Login in 
