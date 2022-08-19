# Introduction

The whole application lives inside an express JS server. At the moment the html pages are statically served and only two routes exist.

* /home
* /play

The express server contains the socket.io server and functionality which enables instantaneous communication between the client and the server. By their documentation, available [here](https://socket.io/docs/v4/), the communication is defined as a "full duplex and low latency channel".

The main idea is that this application uses both communication protocols (stateful and stateless). The stateless, serves the web pages through REST API requests.

Below is a diagram which roughly describes the architecture (overall communication and web entities) of this application.

<div align="center" width="300" height="300">

![overview](https://user-images.githubusercontent.com/94306030/185619471-465615a9-ba8b-4b7c-9e41-032813b86256.jpg {width=40px height=400px})

</div>
