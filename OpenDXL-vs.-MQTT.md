# Overview

## Feature Comparison

| Feature | MQTT Broker | DXL Broker | 
|---------|--------------|-----|
| 100% standards compliant | `yes` | no |
| Full topic wildcarding | `yes` | no (only supports multi-level) | 
| All QOS levels | `yes` | no (only supports QOS 0) |
| Supports unencrypted connections | `yes` | no (TLS-based mutual authentication only) |
| Persistent session support | `yes ` | no |
| RESTful-like services | no | `yes` |
| Service registry and meta-data | no | `yes` |
| Load-balanced services | no | `yes` |
| Geographic service affinity (zones) | no | `yes` |
| Service failover | no | `yes` |
| Multi-broker hubs (failover) | no | `yes` |
| Topic-based routing | no | `yes` |
| Supports multi-tenancy | no | `yes` |
| Message filtering in broker (to specific clients) | no | `yes` |
| Message filtering in broker (to specific brokers) | no | `yes` |
| Client and CA-based certificate topic authorization | no | `yes` |
| Highly performant for large numbers of clients and topics | no | `yes` (see [[Performance]] ) |
