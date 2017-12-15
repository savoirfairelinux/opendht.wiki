# Goal

A dht node should have the ability to send push notifications to clients to informs values.

# Overview

A dhtnode can forward values to a device via push notifications. The gateway send wake up notifications to device vendor push provider which sends a push notifications.

```
         +---------------------------------------------+  +-------------------+
         |                                             |  |                   |
         |                    Distant Node             |  |   Device Vendor   |
         |                                             |  |                   |
         |+-------------------+     +----------------+ |  | +---------------+ |
         ||                   |     |                | |  | |               | |
         ||    OPENDHT Node   +----->  Push Gateway  +------> Push Provider | |
         ||    (with proxy)   |     |                | |  | |    (FCM/APN)  | |
         |+-^-----------------+     +----------------+ |  | +----+----------+ |
         +--|------------------------------------------+  +-------------------+
 OpenDHT    |                                                    |
 Proxy API  |      +                                            |
            |      |                                             |
            |   +--+-+                                           |
            |   |    <-------------------------------------------+
            +---+    |
                |    |                  
                +----+

           Android or iOs device
```

# Push notifications Step by step

# Mitigations