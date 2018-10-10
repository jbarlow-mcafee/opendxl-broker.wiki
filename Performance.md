# Overview

## Service Request/Response

<img src="images/perf-service-request-response.png" alt="" width="704px" height="416px">

| Client Count | Mosquitto Broker Request/response per second | DXL Broker Request/response per second |
| ----------|-----|--------|
| 10k | 1,513  | 20,810 |
| 50k | 150 | 18,662 |
| 100k | 70 | 17,006 |
