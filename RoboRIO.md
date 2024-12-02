# Overview

![RoboRIO](https://cdn.andymark.com/product_images/electronic-bundles/roboRIO/5cd054e561a10d5ecf6a82e3/detail.jpg?c=0)

The roboRIO is designed with FIRST in mind. This is the main controller that can be used to control your robot. It has a variety of ports to add additional devices.

**Ports and Connectors**
- CAN x1
- MXP x1
- I2C x2 (1 on the MXP port)
- SPI x2 (1 on the MXP port)
- RS-232 x2 (1 on the MXP port)
- RSL (For connecting to the RSL Light)
- USB Type-A Host x2
- USB Type-B Client x1
- Analog In x8 (4 on the MXP port)
- Relay x4
- Digital Input Output (DIO) x26 (16 on the MXP port)
- PWM x20 (10 on the MXP port)

> [!CAUTION]
> The onboard I2C controller is known to cause system lockups if used. The cause and frequency of the lockups is still unknown but it appears to be hardware specific (A different RoboRIO may experience better usage). A workaround can be applied by using another I2C controller from the MXP port (An example would be from the navX) or to use a different device altogether for I2C communication, such as a Raspberry Pi. More information can be found [here](https://docs.wpilib.org/en/stable/docs/yearly-overview/known-issues.html#onboard-i2c-causing-system-lockups).

# Controlling With Code

### SPI Port

> [!TIP]
> The SPI Interface has Chip Select lines that tell the connected device to output data when it is selected. Make sure you have the Chip Select on your device set up before you set it up in code! You can have up to 4 devices, with Chip Select 0-3. Each device needs to have a unique Chip Select to not interfere.

**Java**

> [!NOTE]
> Some devices may have their own libraries, but utilize the SPI Port. One such example is the ADXRS450 Gyro. The code for which is found below

```java
import edu.wpi.first.wpilibj.ADXRS450_Gyro;
import edu.wpi.first.wpilibj.SPI;

public class SPIGyro {

    // Create an ADXRS450 Gyro object
    private ADXRS450_Gyro gyro;

    public SPIGyro() {
        // Set the gyro to use the SPI port with Chip Select 0
        gyro = new ADXRS450_Gyro(SPI.Port.kOnboardCS0);
    }

    public double getAngle() {
        // Get the angle of the gyro
        // Since this is a single axis gyro, there is only one angle
        return gyro.getAngle();
    }
}
```

### Analog Input Headers

**Java**

```java
import edu.wpi.first.wpilibj.AnalogInput;

public class AnalogInputControl {
    
    // Create a new AnalogInput object
    private AnalogInput analogInput;

    public AnalogInputControl(int port) {
        // Set the analogInput object to a new AnalogInput object with the port
        // number to read from
        analogInput = new AnalogInput(port);
    }

    public double getChannel() {
        // Return the channel from the analogInput object
        return analogInput.getChannel();
    }

    public double getVoltage() {
        // Return the voltage from the analogInput object
        return analogInput.getVoltage();
    }

    public double getAverageVoltage() {
        // Return the average voltage from the analogInput object
        return analogInput.getAverageVoltage();
    }

    public int getValue() {
        // Return the value from the analogInput object
        return analogInput.getValue();
    }

    public double getAverageValue() {
        // Return the average value from the analogInput object
        return analogInput.getAverageValue();
    }
}
```

### Relay Headers

**Java**

```java
import edu.wpi.first.wpilibj.Relay;

public class RelayControl {

    // Create a new Relay object
    private Relay relay;

    public RelayControl(int channel) {
        // Set the relay to the channel
        relay = new Relay(channel);
    }

    public void getChannel() {
        // Get the channel of the relay
        relay.getChannel();
    }

    public void setForward() {
        // Set the relay to forward
        relay.set(Relay.Value.kForward);
    }

    public void setReverse() {
        // Set the relay to reverse
        relay.set(Relay.Value.kReverse);
    }

    public void setOff() {
        // Turn the relay off
        relay.set(Relay.Value.kOff);
    }

    public void setOn() {
        // Turn the relay on
        relay.set(Relay.Value.kOn);
    }

    public Relay.Value getDirection() {
        // Get the direction of the relay
        return relay.get();
    }
}
```

### Digital Input Output (DIO) Headers

**Java**

```java
import edu.wpi.first.wpilibj.DigitalInput;
import edu.wpi.first.wpilibj.DigitalOutput;

public class DIOControl {

    // Create a new DigitalInput object
    private static DigitalInput limitSwitch;

    // Create a new DigitalOutput object
    private static DigitalOutput led;

    public DIOControl(final int port1, final int port2) {
        // Set the limitSwitch object to a new DigitalInput object and pass in
        // the port number to read from
        limitSwitch = new DigitalInput(port1);

        // Set the led object to a new DigitalOutput object and pass in the
        // port number to write to
        led = new DigitalOutput(port2);
    }

    // Digital Input Methods //

    public int getInputChannel() {
        // Return the channel number of the DigitalInput port
        return limitSwitch.getChannel();
    }

    public boolean getInputState() {
        // Return the value of the DigitalInput port
        // False if low, true if high
        return limitSwitch.get();
    }

    // Digital Output Methods //

    public int getOutputChannel() {
        // Return the channel number of the DigitalOutput port
        return led.getChannel();
    }

    public void setOutputState(final boolean state) {
        // Set the value of the DigitalOutput port
        // False if low, true if high
        led.set(state);
    }

    public boolean getOutputState() {
        // Return the value of the DigitalOutput port
        // False if low, true if high
        return led.get();
    }

    public void pulseOutput(final double pulseLength) {
        // Pulse the DigitalOutput port
        led.pulse(pulseLength);
    }

    public void enablePWMOutput(final double dutyCycle) {
        // Enable PWM output on the DigitalOutput port
        // This switches the port to PWM mode and sets the duty cycle
        led.enablePWM(dutyCycle);
    }

    public void disablePWMOutput() {
        // Disable PWM output on the DigitalOutput port
        // This switches the port back to Digital mode
        led.disablePWM();
    }
```

### PWM Headers

**Java**

```java
import edu.wpi.first.wpilibj.PWM;

public class PWMControl {

    // Create a PWM object
    PWM pwm;

    public PWMControl(int port) {
        // Set the PWM object to the port
        pwm = new PWM(port);
    }

    public void setSpeed(final double speed) {
        // This is primarily for motor controllers with a value of -1 to 1.
        pwm.setSpeed(speed);
    }

    public void setPosition(final double position) {
        // This is primarily for servos with a value of 0 to 1.
        pwm.setPosition(position);
    }

    public void setPulseTimeMicroseconds(final int value) {
        // This is for setting a microsecond pulse on the PWM channel.
        // The range is 0 to 4096 microseconds.
        pwm.setPulseTimeMicroseconds(value);
    }

    public void setPeriodMultiplier(final PWM.PeriodMultiplier value) {
        // This is for setting the period multiplier on the PWM channel.
        // The options are k1X, k2X, and k4X from the PWM.PeriodMultiplier
        // enum.
        // This is primarily used for older devices that require a slower PWM
        // frequency.
        pwm.setPeriodMultiplier(value);
    }

    public void setBoundsMicroseconds(final int max, final int deadbandMax, final int center, final int deadbandMin, final int min) {
        // This is for setting the bounds of the PWM channel.
        // The values are in microseconds.
        // This is primarily used for fine-tuning the PWM channel.
        pwm.setBoundsMicroseconds(max, deadbandMax, center, deadbandMin, min);
    }

    public void setAlwaysHighMode() {
        // This is for setting the PWM channel to high
        pwm.setAlwaysHighMode();
    }

    public void setZeroLatch() {
        // This is for setting the PWM channel to zero.
        pwm.setZeroLatch();
    }

    public void setDisabled() {
        // This is for disabling the PWM channel.
        // The channel is re-enabled by setting any value to it.
        pwm.setDisabled();
    }
}
```

### Other RoboRIO Controls

**Java**

```java
import edu.wpi.first.hal.can.CANStatus;
import edu.wpi.first.wpilibj.RobotController;

public class RoboRIO {

    public double getInputVoltage() {
        // Returns the input voltage of the RoboRIO
        return RobotController.getBatteryVoltage();
    }

    public double getInputCurrent() {
        // Returns the input current of the RoboRIO
        return RobotController.getInputCurrent();
    }

    public double getVoltage3V3() {
        // Returns the voltage of the 3.3V rail
        return RobotController.getVoltage3V3();
    }

    public double getCurrent3V3() {
        // Returns the current of the 3.3V rail
        return RobotController.getCurrent3V3();
    }

    public double getVoltage5V() {
        // Returns the voltage of the 5V rail
        return RobotController.getVoltage5V();
    }

    public double getCurrent5V() {
        // Returns the current of the 5V rail
        return RobotController.getCurrent5V();
    }

    public double getVoltage6V() {
        // Returns the voltage of the 6V rail
        return RobotController.getVoltage6V();
    }

    public double getCurrent6V() {
        // Returns the current of the 6V rail
        return RobotController.getCurrent6V();
    }

    public double getBatteryVoltage() {
        // Returns the current of the RoboRIO
        return RobotController.getBatteryVoltage();
    }

    public boolean getEnabled3V3() {
        // Returns whether the 3.3V rail is enabled
        return RobotController.getEnabled3V3();
    }

    public void setEnabled3V3(final boolean enabled) {
        // Enables or disables the 3.3V rail
        RobotController.setEnabled3V3(enabled);
    }

    public int getFaultCount3V3() {
        // Returns the fault count of the 3.3V rail
        return RobotController.getFaultCount3V3();
    }

    public boolean getEnabled5V() {
        // Returns whether the 5V rail is enabled
        return RobotController.getEnabled5V();
    }

    public void setEnabled5V(final boolean enabled) {
        // Enables or disables the 5V rail
        RobotController.setEnabled5V(enabled);
    }

    public int getFaultCount5V() {
        // Returns the fault count of the 5V rail
        return RobotController.getFaultCount5V();
    }

    public boolean getEnabled6V() {
        // Returns whether the 6V rail is enabled
        return RobotController.getEnabled6V();
    }

    public void setEnabled6V(final boolean enabled) {
        // Enables or disables the 6V rail
        RobotController.setEnabled6V(enabled);
    }

    public int getFaultCount6V() {
        // Returns the fault count of the 6V rail
        return RobotController.getFaultCount6V();
    }

    public boolean isBrownedOut() {
        // Returns whether the RoboRIO is browned out
        return RobotController.isBrownedOut();
    }

    public boolean isSysActive() {
        // Returns whether outputs are enabled
        return RobotController.isSysActive();
    }

    public boolean getUserButton() {
        // Returns the state of the User button

        // WARNING: Since this is also used for preventing user code from
        //          running if held for 5 seconds, it is not recommended to
        //          use this for other purposes.
        return RobotController.getUserButton();
    }

    public boolean getRSLState() {
        // Returns the state of the Robot Signal Light
        return RobotController.getRSLState();
    }

    public void setRadioLEDState(final RobotController.RadioLEDState state) {
        // Sets the radio LED to Off, Green, Orange, or Red
        RobotController.setRadioLEDState(state);
    }

    public void setBrownOutVoltage(final double voltage) {
        // Sets the voltage at which the RoboRIO is considered browned out
        RobotController.setBrownoutVoltage(voltage);
    }

    public CANStatus getCANStatus() {
        // Returns the status of the CAN bus
        return RobotController.getCANStatus();
    }

    public double getCPUTemp() {
        // Returns the temperature of the RoboRIO's CPU
        return RobotController.getCPUTemp();
    }

    public int getCommsDisableCount() {
        // Returns the number of times the robot has been disabled due to
        // communication loss
        return RobotController.getCommsDisableCount();
    }

    public long getFPGARevision() {
        // Returns the FPGA revision of the RoboRIO
        return RobotController.getFPGARevision();
    }

    public String getSerialNumber() {
        // Returns the serial number of the RoboRIO
        return RobotController.getSerialNumber();
    }
}

```

# Status Lights

| LED    | Color          | Status                                                                  |
| ------ | -------------- | ----------------------------------------------------------------------- |
| Power  | Green          | Power Good                                                              |
|        | Amber          | Brownout; Voltage Below 7.85V                                           |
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