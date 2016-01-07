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
 
# Project structure
NHS consists of four packages. The following table gives their brief description:  

| Package name                                   | Description                                       
|------------------------------------------------|---------------------------------------------------
| `com.stolser.nettyserver`                      | Contains a class 'ServerStarter' that creates and starts a new server
| `com.stolser.nettyserver.server`               | Classes that represent a Netty http server
| `com.stolser.nettyserver.server.data`          | Entity classes for connections, ip addresses, statistics data and storage
| `com.stolser.nettyserver.server.handlers`      | Server handlers that contain business logic

# Package `com.stolser.nettyserver`
Contains only one class `ServerStarter` which creates an instance of the `NettyHttpServer` class using a builder. During creation a user can specify a port number, a name of the file for storing statistics data and transport. Default values for these parameters are the following:  

| Parameter       | Default value                                       
|-----------------|---------------------------------------------------
| `port number`   | 8080
| `file name`     | "statistics.data"
| `transport`     | `NioServerSocketChannel.class`

# Package `com.stolser.nettyserver.server`  
Contains classes and sub-packages for the server part of the software. 

## Class `NettyHttpServer`  
Represents a server entity. Can be initialized with default parameters or custom ones.
### API and implementation details  
The class is an implementation of the Builder pattern.  
`newBuilder()` - returns a builder instance that allows to customize server parameters.  
`start()` - initializes a new server with an instance of the `HttpServerInitializer` class and makes it started. The server begins immediately to listen to a specified port (8080 by default).

## Class `HttpServerInitializer`
Builds a pipeline for a server.

# Package `com.stolser.nettyserver.server.data`
Contains classes that represent the entities in the system and comprise the DAO pattern. The following is an overview of the package:  

| Type name                  | Description                                       
|----------------------------|---------------------------------------------------
| `IpAddressData`            | a class that represents a unique IP that has sent at least one request to the server. The class contains all the data that is necessary for statistics purposes
| `ConnectionData`           | a class that represents a unique connection to the server.
| `FullStatisticsData`       | a class that represents a complete set of data that is used for generating an html page as a response to the "http://somedomain/status" request. Comprises collections of `IpAddressData` and `ConnectionData` elements and also some extra data
| `StatisticsDataStorage`    | an interface that contains methods for retrieving from and persisting to a storage
| `FileStatisticsStorage`    | a class that implements the `StatisticsDataStorage` interface and represents a storage that uses the Java serialization facility to persist statistics data
| `XMLStatisticsStorage`     | a class that implements the `StatisticsDataStorage` interface and represents a storage that uses the StaX API to persist statistics data (under developing)

## Class `IpAddressData`
An entity class that contains info about one IP: socket address, total number of requests from this IP to the server, a list of unique requests (URIs) and time of the last connection to the server. The class contains methods to set and retrieve information.
## Class `ConnectionData`
An entity class that contains info about one connection: source IP address, target URI, timestamp, bytes sent, bytes received and speed.
## Class `FullStatisticsData`
Encapsulates the whole data that is displayed on the status page. `FileStatisticsStorage` serializes an instance of this class.
### API and implementation details
`update()` - accepts a `ConnectionData` instance, number of active connections at the current moment and redirect in the String form that can be null;  
`generateHtmlContent()` - returns a complete html page in the String form that is sent as a response of the server.
## Class `FileStatisticsStorage`
Implements the `StatisticsDataStorage` interface and uses files and serialization to store data.
### API and implementation details
This class retains a static collection that contains instances of this class mapped to a file name. So, there is only one instance of this class for each file that is used to store and retrieve data.
Methods `retrieveData()` and `persistData(FullStatisticsData data)` are synchronized using a `ReadWriteLock` object.

# Package `com.stolser.nettyserver.server.handlers`
Contains classes that are used to build a pipeline for the server. Each of them represents a part of business logic. The following is an overview of the package:  

| Type name                    | Description                                       
|------------------------------|---------------------------------------------------
| `RequestDataCollector`       | a first custom inbound handler in the pipeline that collects the main information about a current request. The class is used by `FullDataCollector`
| `ActiveConnectionsCounter`   | a handler that tracks the number of active (open) connections
| `MainHttpHandler`            | a handler that contains the main business logic. It analyses a FullHttpRequest object and decides what response should be generated
| `HelloUriHandler`            | a handler that creates a response with the text "Hello World" and schedules its writing to the pipeline with a specified delay
| `StatusUriHandler`           | a handler that using an `StatisticsDataStorage` instance retrieves statistics data and than generates a response in the form of an html page
| `FullDataCollector`          | an unbound handler that gathers full statistics data and then persists it

## Class `MainHttpHandler`
Contains a business logic. It analyses the request's uri and depending on it can redirect the request for further processing to the next handler in the pipeline, such as `HelloUriHandler` or `StatusUriHandler`. By default this handler generates a simple text response "Oops! Nothing found!!!".  
This handler does not change specified parameter <url> for the page "status" in any way. So, it should be a full correct http address, like: "http://docs.oracle.com/javase/8/docs/api/index.html". Without a schema specified a request will be redirected to a page on this server. 
## Class `FullDataCollector`
In order to get all necessary data this handler access instances of other handlers through pipeline. 

# Benchmark tests
Test results for the command `ab.exe -c 100 -n 10000 localhost:8080/status` for different number and distribution of the utilized threads.  
The speed of processing requests depends on the size of a file used for storing statistics data ("statistics.data"). To provide all necessary info for the status page, we need to store the data about each unique IP address (hostname + port number) which a connection has been established with. During executing the "ab.exe" command the system uses a new port number for each request, so as a result after executing the "ab.exe" command there will be about 10 000 unique IP addresses. Given that reading from/writing to a file are very time consuming operations and the more data in the file the more time is needed to process a request, the first requests are processed much quicker than the last ones.  
The size of the "statistics.data" file increases from 2 kB to about 800 kB during executing the "ab.exe" command. According to this the time of processing each next 1000 of requests also increases:  
* the first 1000 of requests are processed in 15 seconds;  
* the second 1000 in 55 seconds;  
* the third 1000 in 95 seconds and so on.  

In the project there are two handlers that access the file: FullDataCollector and StatusUriHandler classes. To achieve better performance they should be executed using separate instances of `EventExecutorGroup`, otherwise the server is incapable to process such number of concurrent request and the "ab.exe" command results in an error `"apr_pollset_poll: The timeout specified has expired (70007)"`.  
Two different approaches have been tested:  
* using the same EventExecutorGroup instance for both FullDataCollector and StatusUriHandler handlers;  
* using different instances for these handlers.  

In each case tests run with different number of active threads.  
## Using the same EventExecutorGroup instance  
This version of the project implementation has the following features:  
* NettyHttpServer class:  
`EventLoopGroup group = new NioEventLoopGroup();  
bootstrap.group(group, group)...;  `
* the same EventExecutorGroup instance (with different NUMBER_OF_THREADS) for both FullDataCollector and StatusUriHandler handlers is used.

| # | The total number of threads | Time taken for tests (seconds)
|---|-----------------------------|---------------------------------------------------
| 1 | 115                         | failed
| 2 | 168                         | failed
| 3 | 218                         | 2 570
| 4 | 316                         | 2 369

Screenshot for tests.  
## Test number 1
ab.exe - results:  
![ab results](https://github.com/stolser/netty-http-server/blob/master/nettyserver/src/main/resources/images/with%20one%20instance/test-1/01_ab_results.png)  
jconsole screen:  
![jconsole](https://github.com/stolser/netty-http-server/blob/master/nettyserver/src/main/resources/images/with%20one%20instance/test-1/02_jconsole.png)  
## Test number 4
ab.exe - results:  
![ab results](https://github.com/stolser/netty-http-server/blob/master/nettyserver/src/main/resources/images/with%20one%20instance/test-4/01_ab_results.png  )
jconsole screen:  
![jconsole](https://github.com/stolser/netty-http-server/blob/master/nettyserver/src/main/resources/images/with%20one%20instance/test-4/02_jconsole.png  )

## Using different EventExecutorGroup instances  
This version of the project implementation has the following features:  
* NettyHttpServer class:  
`EventLoopGroup bossGroup = new NioEventLoopGroup();`  
`EventLoopGroup workerGroup = new NioEventLoopGroup();`  
`bootstrap.group(bossGroup, workerGroup) ...  ;`  
* each handler (FullDataCollector and StatusUriHandler) uses each own an EventExecutorGroup instance.

| # | The total number of threads | Time taken for tests (seconds)
|---|-----------------------------|---------------------------------------------------
| 1 | 128                         | 2 606
| 2 | 328                         | 2 034
| 3 | 416                         | 1 977
| 4 | 816                         | 2 112

Screenshot for tests.  
## Test number 1
ab.exe - results:  
![ab results](https://github.com/stolser/netty-http-server/blob/master/nettyserver/src/main/resources/images/test-4/01%20-%20ab%20results.png)  
jconsole screen:  
![jconsole](https://github.com/stolser/netty-http-server/blob/master/nettyserver/src/main/resources/images/test-4/02%20-%20jconsole.png)
## Test number 2
![cmd ab.exe command](https://github.com/stolser/netty-http-server/blob/master/nettyserver/src/main/resources/images/test-1/01%20-%20cmd%20command.png)  
ab.exe - results:
![ab.exe - results](https://github.com/stolser/netty-http-server/blob/master/nettyserver/src/main/resources/images/test-1/02%20-%20cmd%20results.png)  
jconsole screen:  
![jconsole](https://github.com/stolser/netty-http-server/blob/master/nettyserver/src/main/resources/images/test-1/03%20-%20jconsole.png)  
Status page  - before testing  
![status page  - before testing](https://github.com/stolser/netty-http-server/blob/master/nettyserver/src/main/resources/images/test-1/04%20-%20status%20page%20-%20before.png) 
 Status page - during testing  
![status page - during testing](https://github.com/stolser/netty-http-server/blob/master/nettyserver/src/main/resources/images/test-1/05%20-%20status%20page%20-%20during.png)  
Status page - after testing  
![status page - after testing](https://github.com/stolser/netty-http-server/blob/master/nettyserver/src/main/resources/images/test-1/06%20-%20status%20page%20-%20after.png)
## Test number 3
ab.exe - results:  
![ab.exe - results](https://github.com/stolser/netty-http-server/blob/master/nettyserver/src/main/resources/images/test-2/01%20-%20results.png)  
jconsole screen:  
![jconsole](https://github.com/stolser/netty-http-server/blob/master/nettyserver/src/main/resources/images/test-2/02%20-%20jconsole.png)  
Status page  - before testing  
![status page - before testing](https://github.com/stolser/netty-http-server/blob/master/nettyserver/src/main/resources/images/test-2/03%20-%20status%20-%20before.png)  
Status page - after testing   
![status page - after testing](https://github.com/stolser/netty-http-server/blob/master/nettyserver/src/main/resources/images/test-2/04%20-%20status%20-%20after.png)
## Test number 4
ab.exe - results:  
![ab.exe - results](https://github.com/stolser/netty-http-server/blob/master/nettyserver/src/main/resources/images/test-3/01%20-%20cmd%20results.png)  
jconsole screen:  
![jconsole](https://github.com/stolser/netty-http-server/blob/master/nettyserver/src/main/resources/images/test-3/02%20-%20jconsole.png)  
Status page  - before testing  
![status page - before testing](https://github.com/stolser/netty-http-server/blob/master/nettyserver/src/main/resources/images/test-3/03%20-%20before.png)  
Status page - during testing  
![status page - during testing](https://github.com/stolser/netty-http-server/blob/master/nettyserver/src/main/resources/images/test-3/04%20-%20during.png)  
Status page - after testing  
![status page - after testing](https://github.com/stolser/netty-http-server/blob/master/nettyserver/src/main/resources/images/test-3/05%20-%20after.png)