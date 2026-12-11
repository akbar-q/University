# AME4064 - Introduction to Mechatronics Quiz

**Instructions:** Choose the one best answer for each question. Each question is worth 1 mark.  
**Total:** 12 marks

## Questions

### 1. Which description best captures a mechatronic system?

A. A mechanical product with no electrical components  
B. A system combining mechanics, electrical/electronic elements, sensing, control and actuation  
C. A circuit used only to measure voltage  
D. A motor connected directly to a battery

### 2. Which sequence shows a typical energy path for a small vehicle?

A. Limit switch → controller → sensor → battery  
B. Battery → fuse and switch → motor driver → motor → wheel  
C. Motor → controller → fuse → battery  
D. Sensor → motor → battery → wheel

### 3. A 9 V supply is connected across a 3 kΩ resistor. Assuming an ideal resistor, what current flows?

A. 0.3 mA  
B. 3 mA  
C. 27 mA  
D. 3 A

### 4. A circuit operates at 6 V and draws 0.20 A. What is its electrical input power?

A. 0.03 W  
B. 1.2 W  
C. 6.2 W  
D. 30 W

### 5. What is the purpose of a pull-up or pull-down resistor on a switch input?

A. To increase the motor's torque  
B. To give the input a defined logic state when the switch is open  
C. To protect the battery from overcharging  
D. To convert an analogue signal into a mechanical movement

### 6. How should a multimeter be connected to measure the voltage across a component?

A. In series with the component  
B. Across the component, with the meter set to measure voltage  
C. In parallel, with the meter set to measure current  
D. With both probes connected to the same terminal

### 7. Why should a motor driver be selected with the motor's stall current in mind?

A. Stall current is always lower than the normal running current  
B. A motor can draw a large current when starting or prevented from turning  
C. Stall current determines the motor's colour  
D. The motor driver sets the battery's capacity

### 8. For an ideal 5:1 gearbox, what happens to motor speed and torque at the gearbox output?

A. Speed is about five times higher and torque is about five times lower  
B. Speed and torque both stay the same  
C. Speed is about five times lower and torque is about five times higher  
D. Speed and torque both become zero

### 9. What is the main effect of connecting identical battery cells in series?

A. Pack voltage increases while amp-hour capacity stays the same  
B. Pack voltage stays the same while amp-hour capacity increases  
C. Both voltage and amp-hour capacity decrease  
D. The cells no longer supply electrical energy

### 10. What is a key function of an H-bridge motor driver?

A. Measuring battery capacity  
B. Controlling motor direction, including forward and reverse  
C. Replacing the microcontroller's program  
D. Increasing the voltage of every sensor input

### 11. Which statement about controlling a motor with a microcontroller is correct?

A. Connect the motor directly to a GPIO pin to supply its power  
B. Use a motor driver between the microcontroller and motor  
C. Connect the motor to an analogue sensor input  
D. The motor does not need a suitable power source

### 12. What should you do before measuring a component's resistance with a multimeter?

A. Leave the circuit powered so the meter can detect current  
B. Disconnect the component from power  
C. Move the red lead to the current terminal  
D. Connect the probes across the battery

## Answer Key

1. **B** — A mechatronic system integrates mechanical, electrical/electronic, sensing, control and actuation elements.
2. **B** — This follows the path that supplies energy from the battery to the wheel.
3. **B** — By Ohm's law, \(I = V/R = 9/3000 = 0.003\) A, or 3 mA.
4. **B** — \(P = VI = 6 \times 0.20 = 1.2\) W.
5. **B** — The resistor prevents the input from being left floating when the switch is open.
6. **B** — Voltage is measured across two points, with the multimeter set to the appropriate voltage mode.
7. **B** — Starting or stalled motors can draw much more current than they draw while running freely.
8. **C** — Ideally, a 5:1 reduction lowers output speed by a factor of five and raises output torque by a factor of five.
9. **A** — Series connection adds cell voltages; amp-hour capacity remains that of one matched cell.
10. **B** — An H-bridge can switch the polarity across a motor to control its direction.
11. **B** — A motor driver handles motor power; a GPIO pin provides a control signal and must not power the motor directly.
12. **B** — Resistance should be measured with the component disconnected from power.
