# Overview

With the updated radio for the 2024-2025 season, Open-Mesh to the VH-109, the network setup is a little different. The main difference here is instead of the RoboRIO and Computer being connected to the network switch, they are instead connected to the radio directly.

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