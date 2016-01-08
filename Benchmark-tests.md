# Benchmark tests
On this page the test results for the command `ab.exe -c 100 -n 10000 localhost:8080/status` are described. The tests have been conducted for different number of the utilized threads and the ways of their distribution among handlers.  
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