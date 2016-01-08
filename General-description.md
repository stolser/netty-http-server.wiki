This page describes functionality, architecture, and features in the major "Netty http server"(NHS) release.
# General description
NHS is a http-server implemented using [Netty framework](http://netty.io/). It has the following functionality:  
1. For the request `"http://somedomain/hello"` a text response "Hello World" with 10 second delay is generated and sent.  
2. For the request `"http://somedomain/redirect"` the server redirects to the default url `"http://example.com/"`.  
3. For the request `"http://somedomain/redirect?url=<url>"` the server immediately redirects to the specified url.  
4. For the request `"http://somedomain/status"` statistics information about requests to the server in the form of an html page is generated and sent. This information contains:  
* the total number of requests;  
* the number of unique requests (one unique request per IP);  
* the counter for each IP in a table form with columns: IP, number of requests, the time of the last request;  
* the number of redirects in a table form with columns: url, number of redirects;  
* the number of active (open) connections at this moment;  
* the log info about the last 16 processed requests in a table form with columns: source IP, URI, timestamp, bytes sent, bytes received, speed(bytes/sec).  
 
