# Advanced_Mechatronics_Capstone
## Introduction

Our Fall 2026 semester project was the design, fabrication, and testing of a 3DOF balancing cube. It was inspired by [ETH Zurich's Cubli](https://www.youtube.com/watch?v=n_6p-1J551Y). Our cube was designed to be able to balance on either its edge or corner once placed there, then activated via a button press. Switching between edge and corner modes was also done via button press. 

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
| `IMU RESET` | Resets and reinitializes the BNO055, then restores the hard-coded calibration offsets. |
| `ADC STATUS` | Performs one DMA scan of the three current-sense channels for each motor and prints their raw 12-bit ADC counts. |
| `HALL STATUS` | Prints the current three-bit Hall state for motors 1–3 and identifies whether each state is valid. |
| `HALL WATCH ON` | Enables continuous reporting of Hall-state transitions while a motor wheel is turned by hand. |
| `HALL WATCH OFF` | Disables continuous Hall-state reporting. |
| `DRV CONFIG` | Reads and prints CTRL2, CTRL4, CTRL5, and CTRL6 configuration registers for all three DRV8316 motor drivers. |
| `DRV WRITE TEST` | Runs a DRV8316 configuration-write/readback test on motor 1. |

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

The current-sense ADC signals saturate near the STM32 3.3 V ADC limit and are not used for motor control. DRV8316 SPI communication and register reads function correctly; however, configuration writes currently do not persist in the drivers. For safety, motor PWM is not enabled and the shared DRVOFF signal remains asserted. Further testing requires a redesign of the board to fix motor driver shorts to the board.

## Firmware File Map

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

The board has successfully demonstrated:
- BNO055 I2C communication, quaternion/Euler readings, calibration reporting, and offset restoration.
- UART, Bluetooth UART, and USB CDC command communication.
- Valid Hall-state transitions from all three motors when turned by hand.
- ADC DMA scan operation, although the installed current-sense signals currently saturate near the ADC’s 3.3 V range and are not suitable for control.
- DRV8316 SPI signaling and readable status/configuration registers.
The DRV8316 devices return readable SPI data but currently cannot retain configuration writes.

[View our published ME 5305 capstone website here](https://deltaxepsilon-ship-it.github.io/Advanced_Mechatronics_Capstone/)
