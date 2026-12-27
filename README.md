
# 🤖 Crystal_Cube – Advanced STM32-Based Line Follower Robot

**Crystal_Cube** is an advanced autonomous Line Follower Robot (LFR) developed using the STM32F103C8T6 microcontroller. The project combines custom PCB design, multi-channel sensor interfacing, PID-based motion control, and intelligent navigation with obstacle avoidance.

The robot features a **14-channel IR sensor array** interfaced through a **74HC4067 analog multiplexer**, enabling precise line detection and tracking. A custom-designed PCB integrates the microcontroller, sensor interface, motor driver, OLED display, and push-button controls into a compact hardware platform.

Beyond basic line following, Crystal_Cube incorporates obstacle detection and avoidance, multiple navigation modes, and intelligent track handling for complex paths and intersections.

An interactive OLED-based interface provides real-time sensor visualization, automatic sensor calibration, and on-board configuration of speed and PID parameters. Persistent parameter storage allows calibration settings to be retained between power cycles.

Throughout development, extensive testing and iterative PID tuning were performed to minimize overshoot, reduce steady-state error, and improve navigation speed, stability, and precision.

### ✨ Key Features

- STM32F103C8T6-based embedded control system.
- 14-channel IR sensor array with 74HC4067 multiplexer.
- PID-based autonomous navigation.
- Obstacle detection and avoidance.
- Multiple navigation and operating modes.
- Automatic sensor calibration.
- Real-time sensor monitoring through OLED.
- On-board speed and PID parameter tuning.
- Custom-designed PCB and integrated control interface.

### 🛠️ Technologies Used

**Hardware:** STM32F103C8T6, TCRT5000 IR Sensors, 74HC4067, TB6612FNG, OLED Display.

**Programming:** Embedded C/C++, STM32 Arduino Framework.

**Control:** PID Control, Sensor Processing, Autonomous Navigation.
