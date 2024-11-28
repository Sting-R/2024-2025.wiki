# Overview

![RoboRIO 2.0](https://cdn.andymark.com/product_images/ni-roborio-2/6165f0a8fdc8c543df4a4a5e/detail.jpg?c=1634070696)

The RoboRIO 2.0 is designed with FIRST in mind. This is the main controller that can be used to control your robot. It has a variety of ports to add additional devices.

**Ports and Connectors**
- Micro SD Card x1
- I2C x1
- SPI x1
- MXP x1
- CAN x1
- RS-232 x1
- RSL (For connecting to the RSL Light)
- USB Type-A Host x2
- USB Type-B Client x1
- Analog In x4
- Relay x4
- Digital Input Output (DIO) x10
- PWM x10

> [!CAUTION]
> The onboard I2C controller is known to cause system lockups if used. The cause and frequency of the lockups is still unknown but it appears to be hardware specific (A different RoboRIO may experience better usage). A workaround can be applied by using another I2C controller from the MXP port (An example would be from the navX) or to use a different device altogether for I2C communication, such as a Raspberry Pi. More information can be found [here](https://docs.wpilib.org/en/stable/docs/yearly-overview/known-issues.html#onboard-i2c-causing-system-lockups).

# Status Lights

| LED    | Color          | Status                                                                  |
| ------ | -------------- | ----------------------------------------------------------------------- |
| Power  | Green          | Power Good                                                              |
|        | Amber          | Brownout, Voltage Below 7.85V                                           |
|        | Red            | Power Fault; Short Circuit on Power Rails                               |
| Status | Off            | RoboRIO Booted Successfully                                             |
|        | Amber Solid    | RoboRIO Booting Up                                                      |
|        | 2 Flashes      | Software Error or Firmware Corrupt; Reimage RoboRIO                     |
|        | 3 Flashes      | RoboRIO in Safe Mode; Reboot RoboRIO                                    |
|        | 4 Flashes      | RoboRIO Crashed Twice Without Rebooting; Reboot RoboRIO                 |
|        | Stays Flashing | Unrecoverable Error; Likely Hardware Failure                            |
| Radio  | Not Used       | N/A                                                                     |
| Comm   | Off            | No Established Communication                                            |
|        | Red            | Communication with Driver Station Established, But No User Code Running |
|        | Red Flashing   | Emergency Stop Triggered                                                |
|        | Green          | Communication with Driver Station Established; User Code Running        |
| Mode   | Off            | Robot Disabled; Outputs Disabled                                        |
|        | Amber          | Autonomous Enabled                                                      |
|        | Green          | Teleop Enabled                                                          |
|        | Red            | Test Enabled                                                            |
| RSL    | Off            | RoboRIO Off                                                             |
|        | Solid          | Robot Disabled. Follows RSL Light                                       |
|        | Flashing       | Robot Enabled. Follows RSL Light                                        |