This page describes functionality, architecture, and features in the major "Netty http server"(NHS) release.
# General description

# Project structure
NHS consists of four packages. The following table gives their description:

| Package name                                   | Description                                       
|------------------------------------------------|---------------------------------------------------
| `com.stolser.nettyserver`                      | Contains a class 'ServerStarter' that creates and starts a new server
| `com.stolser.nettyserver.server`               | Classes that represent a Netty http server
| `com.stolser.nettyserver.server.data`          | Entity classes for connections, ip addresses, statistics data and storage
| `com.stolser.nettyserver.server.handlers`      | Server handlers that contain business logic

