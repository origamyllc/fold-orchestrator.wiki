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
Rate limiting consists of putting a limit on how many requests can be accepted within a defined period of time. Any messages beyond the maximum amount within the time period are rejected. There are two policies in the Anypoint Platform that allow you to do this: Rate Limiting and Rate Limiting - SLA Based.

With the regular rate limiting policy, a limit is imposed globally over all of the requests that reach your API. With the SLA based rate limiting policy, the requests from each application that accesses your API are managed separately.

##Throttling
Throttling works a lot like rate limiting, except that requests that exceeed the limits aren’t rejected, they are delayed and put in a queue. They can then be processed in the following period, or eventually rejected if they get left out repeatedly for an established number of times. There are two policies in the Anypoint Platform that allow you to do this: Throttling and Throttling - SLA Based.

With the regular throttling policy, a limit is imposed globally over all of the requests that reach your API. With the SLA based throttling policy, the requests from each application that accesses your API are managed separately.

You can also set the delay time in between attempts for when requests are not accepted, as well as the amounts of attempts to try.
## Error Retries and Exponential Backoff
Numerous components on a network, such as DNS servers, switches, load balancers, and others can generate errors anywhere in the life of a given request. The usual technique for dealing with these error responses in a networked environment is to implement retries in the client application. This technique increases the reliability of the application and reduces operational costs for the developer.

In addition to simple retries, each the orchestrator  implements exponential backoff algorithm for better flow control. The idea behind exponential backoff is to use progressively longer waits between retries for consecutive error responses. You should implement a maximum delay interval, as well as a maximum number of retries. The maximum delay interval and maximum number of retries are not necessarily fixed values, and should be set based on the operation being performed, as well as other local factors, such as network latency.

## Secure certificates and certificate management 