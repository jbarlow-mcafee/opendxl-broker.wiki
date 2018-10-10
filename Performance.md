# Overview

## Service Request/Response

The service request/response performance test determines how many request-response invocations are completed per second across a specific number of clients (10k, 50k, 100k). 

All of the clients send a request message to a particular client (that is exposing a service method). The client that is exposing the service in turn processes the request and sends back a response message to the invoking client. Each of these round-trips represents a single request-response transaction. In this particular suite of tests, each of the clients sent a total of 50 requests. Subsequent requests were not sent from a given client until the currently outstanding request had completed successfully.

<img src="images/perf-service-request-response.png" alt="" width="704px" height="416px">

| Client Count | Mosquitto Broker (Request-response per second) | DXL Broker (Request-response per second) | Percent -Improvement |
| --- | ---:| ---:| ---:|
| 10k | 1,513  | 20,810 | 1275% |
| 50k | 150 | 18,662 | 12341% |
| 100k | 70 | 17,006 | 24194% |
