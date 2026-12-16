# Advanced_Mechatronics_Capstone
## Introduction

Our Fall 2026 semester project was the design, fabrication, and testing of a 3DOF balancing cube. It was inspired by [ETH Zurich's Cubli](https://www.youtube.com/watch?v=n_6p-1J551Y). Our cube was designed to be able to balance on either its edge or corner once placed there, and it is then activated via a button press. Switching between edge and corner modes was also done via button press. 

## Project Information

**Board revision:** V1  
**MCU:** STM32G483RET6  
**IDE/toolchain:** STM32CubeIDE 2.2.0, STM32CubeMX 
**Programmer/debugger:** ST-Link  
**Terminal software:** PuTTY  
**Firmware language:** C and C++  

[View the published ME 5305 project portfolio here](https://quig-beep.github.io/Advanced_Mechatronics_Capstone/)

## Build, Flash, and Run

1. Download ME5305FinalProject.zip from this repository.
2. Open `ME5305FinalProject.ioc` in STM32CubeIDE.
3. Build the project using **Project → Build Project**.
4. Connect the board through ST-Link.
5. Flash the firmware using **Run** or **Debug** in STM32CubeIDE.
6. Open PuTTY through the active UART, Bluetooth UART, or USB CDC serial port.
7. Send commands such as `PING`, `IMU EULER`, `IMU QUAT`, `HALL STATUS`, or `DRV CONFIG`.

## Serial Commands

Commands can be sent through the active UART, Bluetooth UART, or USB CDC connection using PuTTY. Commands are case-sensitive and must be followed by Enter.

| Command | Function |
|---|---|
| `PING` | Tests communication with the MCU. The board replies with `PONG`. |
| `STATUS` | Returns the basic firmware status message: `Board status: OK`. |
| `IMU EULER` | Prints BNO055 heading, roll, and pitch in degrees. |
| `IMU QUAT` | Prints the BNO055 orientation quaternion as W, X, Y, and Z values. |
| `IMU CAL` | Prints BNO055 calibration levels for system, gyroscope, accelerometer, and magnetometer. Each value ranges from 0 to 3. |
| `IMU OFFSETS` | Reads and prints the BNO055’s 22 calibration-offset bytes. |
| `IMU RESET` | Resets and reinitializes the BNO055, then restores the hard-coded calibration offsets. This does not reset the STM32. |
| `ADC STATUS` | Performs one DMA scan of the three current-sense channels for each motor and prints their raw 12-bit ADC counts. These signals are presently saturated and are not used for control. |
| `HALL STATUS` | Prints the current three-bit Hall state for motors 1–3 and identifies whether each state is valid. |
| `HALL WATCH ON` | Enables continuous reporting of Hall-state transitions while a motor wheel is turned by hand. |
| `HALL WATCH OFF` | Disables continuous Hall-state reporting. |
| `DRV CONFIG` | Reads and prints CTRL2, CTRL4, CTRL5, and CTRL6 configuration registers for all three DRV8316 motor drivers. |
| `DRV WRITE TEST` | Runs a safe DRV8316 configuration-write/readback test on motor 1. It does not enable motor power because the shared DRVOFF signal remains asserted. |

An unrecognized command returns `ERR: unknown command`.

## Dependencies

- STM32CubeIDE 2.2.0
- STM32CubeMX project configuration: `ME5305FinalProject.ioc`
- STM32 HAL and CMSIS libraries
- STM32 USB CDC middleware
- ST-Link programmer/debugger
- PuTTY or another serial-terminal program
- BNO055 IMU
- DRV8316 motor drivers

## Current Hardware and Firmware Status

Testing confirmed BNO055 I2C communication, UART/Bluetooth/USB CDC communication, Hall-sensor transitions from all three motors, ADC DMA scans, and DRV8316 SPI reads.

The current-sense ADC signals saturate near the STM32 3.3 V ADC limit and are not used for motor control. DRV8316 SPI communication and register reads function correctly; however, configuration writes currently do not persist in the drivers. For safety, motor PWM is not enabled and the shared DRVOFF signal remains asserted. Further motor-control testing requires resolving the DRV8316 configuration-write issue.

All of our code is accessible through the ME5305FinalProject.zip file. Code was flashed to our STM32G483RET6 MCU via ST-link and the STM32CubeIDE 2.2.0 software. 

The board has successfully demonstrated:
- BNO055 I2C communication, quaternion/Euler readings, calibration reporting, and offset restoration.
- UART, Bluetooth UART, and USB CDC command communication.
- Valid Hall-state transitions from all three motors when turned by hand.
- ADC DMA scan operation, although the installed current-sense signals currently saturate near the ADC’s 3.3 V range and are not suitable for control.
- DRV8316 SPI signaling and readable status/configuration registers.
The firmware intentionally does not enable motor PWM or release the shared hardware DRVOFF pin yet. The DRV8316 devices return readable SPI data but currently cannot retain configuration writes.

An overview on our driver functionality can be viewed below:
| File | Description |
|---|---|
| `Core/Src/main.c` | CubeMX-generated startup and peripheral initialization. Configures clocks, GPIO, DMA, ADCs, SPI, I2C, timers, UARTs, RTC, and USB before starting the application. |
| `Core/Inc/main.h` | CubeMX-generated pin definitions and shared hardware declarations. |
| `Core/Src/app.cpp` | Main application code. Initializes devices, handles UART/USB commands, manages the active communication connection, reads sensors, and runs periodic tasks. |
| `Core/Inc/app.h` | Declares `App_Init()` and `App_Run()` so CubeMX C startup code can call the C++ application. |
| `Core/Src/bno055.cpp` | BNO055 IMU driver implementation. Handles I2C communication, reset, setup, calibration restoration, and sensor data reads. |
| `Core/Inc/bno055.hpp` | BNO055 driver interface, register definitions, data structures, and function declarations. |
| `Core/Src/drv8316.cpp` | DRV8316 motor-driver SPI implementation. Sends 16-bit SPI frames, reads registers and faults, writes configuration settings, and performs driver diagnostics. |
| `Core/Inc/drv8316.hpp` | Public interface for an individual DRV8316 motor-driver object. |
| `Core/Src/hall_sensor.cpp` | Decodes the three Hall inputs for each motor into valid commutation sectors and an estimated electrical angle. |
| `Core/Inc/hall_sensor.hpp` | Hall-sensor decoder interface, pin structure, state validation, and electrical-angle functions. |
| `Core/Src/pwm_3phase.cpp` | Low-level interface for setting safe three-phase PWM timer compare values. It does not independently enable motor power. |
| `Core/Inc/pwm_3phase.hpp` | Public interface for the three-phase PWM wrapper. |
| `Core/Src/foc_voltage.cpp` | Voltage-mode FOC math that converts requested D/Q voltages and electrical angle into three phase voltage/PWM commands. |
| `Core/Inc/foc_voltage.hpp` | Public interface and data structures for voltage-mode FOC calculations. |

What worked in our project:
-
1. MCU power up​ and code flashing via ST-Link
   - Our power regulation hardware worked properly and facilitated the safe booting of our hardware. The MCU was able to
   communicate with our computer with zero issues.
2. UART communication with MCU via ST-LINK, Bluetooth, and USB connections
   - We had multiple UART connection ports for both redundancy and ease of use. When we were testing, having a wireless connection method allowed for less outside disturbance than a wired one. The ST link was convenient to use when flashing and talking rapidly, as well as for initial UART tests. USB existed purely for redundancy in case the ST link and bluetooth connections failed. Our code includes a neat feature where whenever you communicate to the board, it saves the peripheral location to then send only to that peripheral. For example: if you send a message through the ST link, messages will only be sent through the ST link. However, if you send a message through bluetooth then every message moving forward will be through bluetooth. The code stores the last contacted peripheral in deep memory; if we reflash the code without disconnecting power then the MCU will continue broadcasting through the most recently used peripheral.​
3. Button and Buzzer functionalities
   - Reset button works as planned. Our selector button can toggle between edge and corner modes, with an audible cue from the buzzer to indicate the mode has changed.​
4.IMU read and calibration​
   - Our BNO055 chip successfully calibrated and could output accelerometer and gyroscope data.
5. Motor driver SPI communication with MCU
   - Our DRV8136 drivers successfully connected with our MCU through a shared SPI bus. They could send and receive data through this bus, but a PCB design error made them unable to commit the MCU's SPI commands and change its software configuration.​
6. Motor hall sensor readings
   - The MCU received proper 6 step sequence from each motor​

What did not work:
-
<img width="1338" height="126" alt="Screenshot 2026-12-12 134207" src="https://github.com/user-attachments/assets/1ec744b9-954c-4810-bea7-eeb95c1635f1" />
1. Motor Drivers
   - While designing our PCB, we misread one line in the datasheet for our DRV8316 motor drivers. Instead of tying our nFault pin to the 3v3 plane with a resistor in between, we tied it directly. This caused the nFault pin to short every time on startup. Because this pin was theorized to go straight to power, we did not add room for reworkability on the board and put the 3v3 via directly next to the pin. This made it nearly impossible to add the required resistor to the pin without damaging other parts of the board.
   - This error resulted in other internal failures in the drivers. The one that resulted in a hard stop of the board was the inability to commit changes sent from the SPI bus. Visible in the SPI_SCOPE_TEST.zip file, we inspected the entire transaction between the MCU and the driver. We saw the MCU was sending proper signals to the driver that should have configured it for FOC control, but the driver would only send back the defaults. Since our board was designed for specifically FOC, we were not able to continue with the project past this point.
   - The signals viewable in the photos of the SPI transaction can be differentiated as follows:
      -Yellow signal: Chip Select​
      -Blue signal: Clock ​
      -Red signal: MOSI​
      -Green signal: MISO (returning default values, showing driver cannot commit commands)​ 

What was untested / future test plans:
-
1. Motor rotation and FOC control​
   - Because we could not configure the drivers properly, we could not get our BLDC motors to rotate. The next step after verifying the drivers configuration would have been to calibrate our adcs and implement proper motor driving using assistance of the SimpleFOC online library​ (https://docs.simplefoc.com/)​​
2. Closed loop control system and IMU integration​
   - The IMU would have been triggered to output data continuously and our control model would have been ported over from MATLAB to the MCU.
3. Swap to battery pwoer
   - Up until this point our project has been running on the benchtop power supply. Once we confirmed that our motors were running within proper current levels and we had overcurrent protections in place, the board would have battery connections soldered on to allow for independent powering.
4. Mechanical design properly interfacing with PCB to balance cube
   -​ We would allow the mode set with the input button to change the control method between edge and corner, as well as arm the cube for balancing. We would then begin testing and tuning the hardware/software for consistent and smooth balancing capabilities
