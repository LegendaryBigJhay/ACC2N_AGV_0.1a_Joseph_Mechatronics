# ACC2N_AGV_0.1a_Joseph_Mechatronics
# ACC2N_AGV_0.1a - Mechatronics: Motor Control and Movement

**Name:** [Kotila Joseph Adeniyi]
**Department:** Mechatronics Engineering

## What I designed
Motor control for the 6x6 skid-steer AGV: ESP32 controller, PWM + DIR
communication with the motor drivers, PID speed control with encoder
feedback, driven by v (m/s) and w (rad/s).

## Controller choice
ESP32: specified in the datasheet, 3.3 V logic, WiFi and Bluetooth,
hardware PWM, enough pins for 6 motors and encoders.

## Files
- ACC2N_AGV_0.1a_Mechatronics.ipynb: Python PID simulation and animation (Google Colab)
- sketch.ino, diagram.json: ESP32 firmware and circuit (Wokwi)
- screenshots/: design and simulation screenshots

## Demonstrations
Forward, reverse, left turn, right turn, stop.

## Video
[]

## Software used
Python (NumPy, Matplotlib), Google Colab, Wokwi (ESP32), Windows Game Bar.

## Notes
DC motor model used in place of a brushless model, as allowed by the datasheet.
Track width of 0.5 m is my assumption.

## Sources
[- ACC2N_AGV_0.1a Project Brief (Accidental Nerds)
- MathWorks: Using PID Controllers, Mobile Robotics Training Part 2 (video)
- Tools: Python (NumPy, Matplotlib) in Google Colab; Wokwi ESP32 simulator
- AI assistance: Claude ]
