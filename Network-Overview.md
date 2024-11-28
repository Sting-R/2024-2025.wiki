# Overview

Since we are using the VH-109 Radio instead of the Open-Mesh Radio, some of the network wiring is a little different. Most notably, there is 3 devices that will be connected directly to the radio. These are the computer (during testing), the RoboRIO, and a network switch that connects to the rest of the devices. This differs from how the Open-Mesh Radio worked where everything ran through the network switch alone, including the RoboRIO and the Radio itself.

The diagram of our current network is displayed below.

**Network Diagram**

> [!NOTE]
> There will only be a single connection from the computer to the Radio/RoboRIO at a time. However, all types of connections are present so we can document how they are connected to each other for IP address assignment.

```mermaid
---
config:
  look: classic
  layout: elk
  theme: neo-dark
---
flowchart TD
    RoboRIO["RoboRIO 2.0
    (10.50.98.2)
    (172.22.11.2 via USB)"] <-- Ethernet --> Radio["VH-109 Radio
    *(DHCP Server)*
    (10.50.98.1)"]
    NetworkSwitch["Network Switch
    *Unmanaged*"] <-- Ethernet --> Radio & Limelight1["Limelight 1
    *Limelight 3G*
    (10.50.98.X)"] & Limelight2["Limelight 2
    *Limelight 2+*
    (10.50.98.Y)"] & Limelight3["Limelight 3
    *Limelight 2+*
    (10.50.98.Z)"]
    Computer["Computer
    (10.50.98.W)
    (172.22.11.1 via USB)"] <-- WiFi --> Radio
    Computer <-- USB --> RoboRIO
    Computer <-- Ethernet --> Radio
    NetworkSwitch@{ shape: card}
    Computer@{ shape: tag-proc}
```

An alternate network diagram with an Open-Mesh Radio (OM5P-AC) is shown below. Note that this is just an alternate and not are current configuration

**Network Diagram with Open-Mesh Radio**
```mermaid
---
config:
  look: classic
  layout: elk
  theme: neo-dark
---
flowchart TD
    RoboRIO["RoboRIO 2.0
    (10.50.98.2)
    (172.22.11.2 via USB)"] <-- Ethernet --> NetworkSwitch["Network Switch
    *Unmanaged*"]
    NetworkSwitch <-- Ethernet --> Radio["Open-Mesh Radio
    *(DHCP Server)*
    (10.50.98.1)"] & Limelight1["Limelight 1
    *Limelight 3G*
    (10.50.98.X)"] & Limelight2["Limelight 2
    *Limelight 2+*
    (10.50.98.Y)"] & Limelight3["Limelight 3
    *Limelight 2+*
    (10.50.98.Z)"] & Computer["Computer
    (10.50.98.W)
    (172.22.11.1 via USB)"]
    Computer <-- WiFi --> Radio
    Computer <-- USB --> RoboRIO
    NetworkSwitch@{ shape: card}
    Computer@{ shape: tag-proc}
```