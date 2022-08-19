The whole application lives inside an express JS server. At the moment the html pages are statically served and only two routes exist.

* /home
* /play

The express server contains the socket.io server and functionality which enables instantaneous communication between the client and the server. By their documentation, available [here](https://socket.io/docs/v4/), the communication is defined as a "full duplex and low latency channel".

The main idea is that this application uses both communication protocols (stateful and stateless). The stateless, serves the web pages through REST API requests.

Below is a diagram which roughly describes the architecture (overall communication and web entities) of this application.

<div align="center">
![image](https://user-images.githubusercontent.com/94306030/185614674-0471e430-8e62-4243-8caf-200005ce02d1.png)
</div>
