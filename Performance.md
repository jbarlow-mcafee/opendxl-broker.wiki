## Service Request/Response

The service request/response performance test determines how many request-response invocations are completed per second across a specific number of clients (10k, 50k, 100k). 

All of the clients send request messages to a particular client (that is representing the service). The client that is exposing the service in turn processes the incoming requests and sends back unique response messages to each invoking client. Each of these round-trips represents a single request-response transaction. In this particular suite of tests, each of the clients sends a total of 50 requests. Subsequent requests were not sent from a given client until the currently outstanding request had completed successfully.

Since Mosquitto does not support a "service-based" model like DXL directly, the clients all send their requests to a well-known topic that represents the "service" being invoked. 

<img src="images/perf-service-request-response.png" alt="" width="704px" height="416px">

### Performance Test Results

| Client Count | Mosquitto Broker (Request-response per second) | DXL Broker (Request-response per second) | Percent Improvement |
| --- | ---:| ---:| ---:|
| 10k | 1,513  | 20,810 | 1275% |
| 50k | 150 | 18,662 | 12341% |
| 100k | 70 | 17,006 | 24194% |

## Events

The events performance test determines how many events are delivered per second across a specific number of clients (10k, 50k, 100k). Each event sent will be received by all of the clients. The test is complete when all of the clients have received all of the sent events.

<img src="images/perf-events.png" alt="" width="709px" height="420px">

### Performance Test Results

| Client Count | Mosquitto Broker (Events per second) | DXL Broker (Events per second) | Percent Improvement |
| --- | ---:| ---:| ---:|
| 10k | 38,458  | 177,469 | 361% |
| 50k | 10,433 | 116,603| 1018% |
| 100k | 4,153| 105,504 | 2440% |
