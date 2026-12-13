# STM32 Smart Security Alarm System

An STM32-based door security alarm prototype developed using the **STM32G431CBU6** microcontroller, **Embedded C**, and the **STM32 HAL**.

The system monitors a normally-open (NO) magnetic reed switch. When the system is armed, moving the magnet away from the reed switch opens the contact and causes the alarm to activate. The alarm remains active until the user presses the DISARM button.

> **Project status:** Completed prototype. Confirm the pin assignments and hardware details below against the final hardware before publishing.

## Features

- ARM and DISARM push-button control
- Door-open detection using a normally-open magnetic reed switch
- GPIO input and output control
- External interrupt (EXTI) event detection
- Interrupt callback sets an event flag; the main loop handles the event
- Three-state control logic: `DISARMED`, `ARMED`, and `ALARM`
- Time-based button debouncing using `HAL_GetTick()`
- LED status indication and buzzer alarm
- Detects an already-open door when the system is armed

## System Behaviour

| System state | Door condition | Expected behaviour |
|---|---|---|
| DISARMED | Closed | Alarm OFF |
| DISARMED | Open | Alarm OFF |
| ARMED | Closed | Monitoring; alarm OFF |
| ARMED | Open | Enter ALARM state |
| ALARM | Closed or open | Alarm remains active |
| ALARM | DISARM button pressed | Return to DISARMED; alarm OFF |

The alarm is latched: closing the door does not silence it. The user must press DISARM.

## Hardware

- STM32G431CBU6 development board
- ST-LINK V2 programmer/debugger
- Normally-open (NO) magnetic reed switch
- ARM and DISARM push buttons
- Green and red LEDs with current-limiting resistors
- Buzzer (use a suitable transistor driver if its current exceeds the MCU GPIO pin rating)
- Breadboard and jumper wires

## Pin Configuration

The following pin mapping is the project's documented example configuration. Verify it against the final CubeIDE `.ioc` file and wiring before using the firmware.

| Function | STM32 pin | Configuration |
|---|---|---|
| ARM button | PA0 | GPIO input, pull-up |
| DISARM button | PA1 | GPIO input, pull-up |
| NO reed switch | PA2 | GPIO external interrupt, pull-up, rising edge |
| Green LED | PA3 | GPIO output |
| Red LED | PA6 | GPIO output |
| Buzzer control | PA7 | GPIO output |

### Normally-open reed switch wiring

- Connect one reed-switch terminal to **PA2**.
- Connect the other reed-switch terminal to **GND**.
- Configure PA2 with the STM32 internal **pull-up**.

With this wiring:

| Magnet position | Reed contact | PA2 level |
|---|---|---|
| Magnet near (door closed) | Closed | LOW |
| Magnet away (door open) | Open | HIGH |

The rising edge on PA2 therefore indicates that the door has opened. The firmware should check the PA2 input level when processing the event.

**Electrical safety:** Do not drive a buzzer directly from an MCU pin unless its current is within the STM32 pin's specified limits. Use an appropriate transistor/MOSFET driver and a suitable supply where required. Ensure all connected circuits share a common ground.

## Firmware Logic

1. Initialize the GPIO pins and EXTI interrupt.
2. Start in the `DISARMED` state.
3. When ARM is pressed, transition to `ARMED`.
4. On arming, read PA2 immediately. If the door is already open (PA2 HIGH), enter `ALARM`.
5. When the PA2 EXTI callback runs, set a `doorEvent` flag only.
6. In the main loop, consume the event flag and check PA2. If the system is `ARMED` and PA2 is HIGH, transition to `ALARM`.
7. In `ALARM`, keep the alarm output active until DISARM is pressed.
8. Update the LEDs and buzzer according to the current state.

The EXTI callback should remain short. Avoid delays or lengthy application logic inside an interrupt callback.

## Software and Tools

- **Microcontroller:** STM32G431CBU6
- **Language:** Embedded C
- **IDE:** STM32CubeIDE
- **Peripheral library:** STM32 HAL
- **Programmer/debugger:** ST-LINK V2

## Concepts Practised

- GPIO input and output configuration
- Internal pull-up resistors
- External interrupts (EXTI) and interrupt callbacks
- `volatile` event flags shared between interrupt and main-loop code
- State-machine-based firmware design
- Time-based button debouncing with `HAL_GetTick()`
- Reading and interpreting digital sensor signals
- Hardware/firmware integration and debugging

## Repository Contents

Expected project files include:

- `Core/` — application source and header files
- `Drivers/` — STM32 HAL and CMSIS dependencies, if included by the CubeIDE project
- `*.ioc` — STM32CubeMX/CubeIDE peripheral and pin configuration
- `.project` and `.cproject` — Eclipse-based IDE project settings
- Linker script (`*.ld`)
- `README.md` — project documentation
- `Documentation/` — circuit photographs and wiring/diagram files, if available

Generated build output such as `Debug/` and `Release/` is normally excluded from version control.

## Build and Flash

1. Install STM32CubeIDE.
2. Clone or download this repository.
3. In STM32CubeIDE, choose **File → Open Projects from File System** and select the project folder.
4. Open the `.ioc` file and verify the pin configuration.
5. Build the project.
6. Connect the STM32 board using ST-LINK V2 and flash the firmware.
7. Test the system using the behaviour table above.

The exact project import/build steps may vary with the STM32CubeIDE version.

## Testing Checklist

- [ ] Power-up starts in `DISARMED`.
- [ ] Magnet near the reed switch gives PA2 LOW.
- [ ] Magnet away gives PA2 HIGH.
- [ ] Opening the door while DISARMED does not activate the alarm.
- [ ] Arming with the door closed enters `ARMED`.
- [ ] Opening the door while ARMED activates the alarm.
- [ ] Arming while the door is already open activates the alarm.
- [ ] Closing the door after the alarm has activated does not silence it.
- [ ] Pressing DISARM silences the alarm and returns to `DISARMED`.

## Author

**Mohamed Minhaj**  
Instrumentation and Automation Technology  
University of Colombo – Faculty of Technology

