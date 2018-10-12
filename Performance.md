# Overview

The following performance results were measured against a recent version of Mosquitto (1.5.2) and a recent version of the OpenDXL Broker.

All of the performance tests were conducted within the same controlled environment. The same server was used to host both the Mosquitto and OpenDXL broker. Further, all of the clients used throughout the tests were identical. Further, the code that is running on all of the clients is identical. Therefore, everything is the same from the MQTT protocol level (payloads, QOS, etc.).

Finally, the numbers reported are from the perspective of the clients being tested (not from the broker's perspective). Thus, network latency and any potential client performance issues are included as part of the results.

## Service Request/Response

The service request/response performance test determines how many request-response invocations are completed per second across a specific number of clients (10k, 50k, 100k). 

All of the clients send request messages to a particular client (that is representing the service). The client that is exposing the service in turn processes the incoming requests and sends back unique response messages to each invoking client. Each of these round-trips represents a single request-response transaction. In this particular suite of tests, each of the clients sends a total of 50 requests. Subsequent requests were not sent from a given client until the currently outstanding request had completed successfully.

Since Mosquitto does not support a "service-based" model like DXL directly, the clients all send their requests to a well-known topic that represents the "service" being invoked. 

![](images/perf-service-request-response.png)

### Performance Test Results

| Client Count | Mosquitto Broker (Request-response per second) | DXL Broker (Request-response per second) | Percent Improvement |
| --- | ---:| ---:| ---:|
| 10k | 1,513  | 20,810 | 1275% |
| 50k | 150 | 18,662 | 12341% |
| 100k | 70 | 17,006 | 24194% |

## Events

The events performance test determines how many events are delivered per second across a specific number of clients (10k, 50k, 100k). Each event sent will be received by all of the clients. The test is complete when all of the clients have received all of the sent events.

![](images/perf-events.png)

### Performance Test Results

| Client Count | Mosquitto Broker (Events per second) | DXL Broker (Events per second) | Percent Improvement |
| --- | ---:| ---:| ---:|
| 10k | 38,458  | 177,469 | 361% |
| 50k | 10,433 | 116,603| 1018% |
| 100k | 4,153| 105,504 | 2440% |
