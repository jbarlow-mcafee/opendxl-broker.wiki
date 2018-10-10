# Overview

## Service Request/Response

<img src="images/perf-service-request-response.png" alt="" width="704px" height="416px">

| Client Count | Mosquitto Broker Request/response per second | DXL Broker Request/response per second | Improvement |
| ----------|--  ---: --|---  ---: ---|-  ---: -|
| 10k | 1,513  | 20,810 | 12.7 x |
| 50k | 150 | 18,662 | 123.41 x |
| 100k | 70 | 17,006 | 241.94 x |
