# Overview

The purpose of the broker state policy file is to define how the brokers comprising a DXL fabric should connect (bridge) to each other.

**It is important to note that an identical copy of this policy file must exist on each broker within the fabric for bridging to work correctly**

## Example

```json
{
    "hubs": [
        {
            "id": "rootHub",
            "primaryBroker": "broker1",
            "secondaryBroker": "broker2",
            "name": "Root Hub"
        }
    ],
    "brokers": [
        {
            "id": "broker1",
            "hostname": "broker1",
            "port": "8883",
            "altHostname": "192.168.1.1"
        },
        {
            "id": "broker2",
            "hostname": "broker2",
            "port": "8883",
            "altHostname": "192.168.1.2"
        },
        {
            "id": "broker3",
            "hostname": "broker3",
            "port": "8883",
            "altHostname": "192.168.1.3",
            "parentId": "rootHub"
        },
        {
            "id": "broker4",
            "hostname": "broker4",
            "port": "8883",
            "altHostname": "192.168.1.4",
            "parentId": "rootHub"
        },
        {
            "id": "broker5",
            "hostname": "broker5",
            "port": "8883",
            "altHostname": "192.168.1.5",
            "parentId": "broker4"
        }
    ]
}
```