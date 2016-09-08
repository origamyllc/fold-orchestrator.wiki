Welcome to the fold-orchestrator wiki!
![](https://docs.strongloop.com/download/attachments/9634255/loopback-oauth2.png?version=1&modificationDate=1456428574000&api=v2)
# Features 

## HTTPS: 
Ensure all communication is done securely via HTTPS.
## OAuth 2.0 authentication and authorization: 
Authenticate client applications and authorize them to access protected endpoints with approval from resource owners.
## Reverse proxy: 
forward the requests to the server that hosts the api endpoint
## Rate limiting:
 control how many requests can be made within a given time period for identified api consumers.
## Error Retries and Exponential Backoff
Numerous components on a network, such as DNS servers, switches, load balancers, and others can generate errors anywhere in the life of a given request. The usual technique for dealing with these error responses in a networked environment is to implement retries in the client application. This technique increases the reliability of the application and reduces operational costs for the developer.

In addition to simple retries, each the orchestrator  implements exponential backoff algorithm for better flow control. The idea behind exponential backoff is to use progressively longer waits between retries for consecutive error responses. You should implement a maximum delay interval, as well as a maximum number of retries. The maximum delay interval and maximum number of retries are not necessarily fixed values, and should be set based on the operation being performed, as well as other local factors, such as network latency.

## Secure certificates and certificate management 