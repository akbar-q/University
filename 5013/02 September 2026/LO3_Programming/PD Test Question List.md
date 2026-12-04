# PD Test Questions — LO3 HVAC Programming

Purpose
- Tutor-only question list for the professional discussion.
- Questions are based on the live code that reads a TMP36 sensor on A0, a PIR sensor on pin 2, and controls compressor/fan outputs on pins 12 and 13.
- Use 1–2 Pass prompts, one Merit prompt and one Distinction prompt per discussion.

## Pass-level — P4/P5

- P1. Explain the purpose of `pinMode()` in `setup()` and identify the input and output pins used in the code.
- P2. Explain the line `int reading = analogRead(TMP36_PIN);`. What range can `reading` have on a 5 V Arduino, and what does a higher reading represent?
- P3. Trace the exact calculation from ADC reading to temperature:
  `voltage = reading * (5.0 / 1023.0);`
  `temperature = (voltage - 0.5) * 100.0;`
- P4. Calculate the temperature for a TMP36 voltage of 0.75 V and explain whether both cooling outputs should be ON or OFF when the PIR is HIGH.
- P5. Explain what `digitalRead(PIR_PIN) == HIGH` means in this program.
- P6. Show the condition that turns the compressor and fan LEDs ON. Why is 26 °C used?
- P7. Show the condition that turns both outputs OFF. Why is 24 °C used rather than 26 °C?
- P8. Present the initial test plan. Include occupancy, low temperature, high temperature and a 24–26 °C hysteresis test.
- P9. Show the complete code path for: occupied room → temperature above 26 °C → fan and compressor LEDs ON.
- P10. Demonstrate the code behaviour at 25 °C. Explain whether the outputs remain ON or OFF.
- P11. What is the purpose of `delay(1000);`, and when does the code read sensors again?
- P12. What happens to both outputs when the PIR is LOW, regardless of temperature?

## Merit-level — M4

- M1. Present a refined test plan covering boundary values at 24 °C and 26 °C, a value between them, absent occupancy and repeated state transitions.
- M2. Explain why hysteresis is useful in this HVAC control system. What failure could occur with only one threshold?
- M3. Identify a value outside the normal ADC range and explain how the code could check for invalid sensor readings.
- M4. Split the code into `readTemperature()`, `roomIsOccupied()` and `setCoolingState()` functions. Explain why this improves testability.
- M5. Replace `delay(1000)` with `millis()` and explain how the response or structure changes.
- M6. Describe a repeatability test for the PIR. How many trials would you use and what pass/fail criterion would you state?
- M7. Explain how you would test the code using simulation values if physical TMP36/PIR hardware were unavailable.
- M8. Compare the current `LOW`-`HIGH` control with a PWM variable fan. Which parts of the code would need to change?
- M9. State one sensor or wiring fault that could make the system read a false temperature and describe an evidence-based test to find it.
- M10. Explain the difference between testing the output LEDs and testing real compressor or fan hardware.

## Distinction-level — D3

- D1. Present measurements from a working system: raw ADC values, calculated temperatures, PIR state, output state and a comparison against a calibrated thermometer.
- D2. Calculate and evaluate the temperature error. How did sensor accuracy, ADC resolution and noise affect the control decisions?
- D3. Identify an actual software or integration defect found during testing. Show the evidence, the fix and the result of a repeated retest.
- D4. Critically evaluate the 24–26 °C hysteresis band. Does it meet the requirement? Justify the risk of a wider or narrower band.
- D5. Present peer feedback and explain one change made because of that feedback.
- D6. Explain how you would protect real fan/compressor loads using a relay or MOSFET driver. What risks occur if the code is applied directly to the load?
- D7. Explain a safe shutdown improvement for sensor failure, false PIR signals or loss of control output.
- D8. Recommend and defend at least two changes toward an industrial implementation:
  - sensor range and plausibility checks;
  - debounced or confirmed PIR input;
  - non-blocking `millis()` timing;
  - separate fan/compressor logic;
  - compressor minimum off-time;
  - external ADC or improved sensor calibration;
  - relay/MOSFET protection and isolation.
- D9. Discuss the limitations of using LEDs as a substitute for real fan and compressor outputs. What timing or load evidence cannot be proven with LEDs alone?
- D10. Compare the code's output response to the requirements. Include at least one result that does not meet a likely real-world performance expectation and propose a justified improvement.

## Live offline programming test — 45–60 minutes

### Core task

Write, or modify, an Arduino-style program that:

1. Defines `TMP36_PIN` on A0, `PIR_PIN` on pin 2, `COMPRESSOR_LED` on pin 12 and `FAN_LED` on pin 13.
2. Configures the PIR pin as an input and both outputs as outputs.
3. Reads the TMP36 and converts the ADC value to voltage and temperature.
4. Reads the PIR.
5. Turns both output pins HIGH when the PIR is HIGH and temperature is 26 °C or greater.
6. Turns both output pins LOW when the PIR is LOW or temperature is 24 °C or lower.
7. Prints the ADC reading, temperature and both output states to Serial.
8. Uses a short test plan and verifies boundary behaviour.

Assessor may permit simulation or hardware. Internet lookup is not permitted.

### Pass — P4/P5

- The code compiles and uses the required pins.
- Temperature conversion is structurally correct.
- PIR and both output states are distinguishable.
- At least 24 °C and 26 °C test cases are demonstrated.
- Student explains one initial test and the expected result.

### Merit — M4

- Code is organised into named functions or clearly separated setup/decision sections.
- A boundary test covers 25 °C without an unintended output change.
- ADC or temperature plausibility is checked.
- A refined test table documents normal, boundary and PIR-absent cases.
- `millis()` or another non-blocking timing approach is used, or the student gives a defensible reason why `delay(1000)` is acceptable for this scope.

### Distinction — D3

- Student calibrates or compares the TMP36 result against a second temperature measurement.
- Student measures repeatability or response timing and presents a result.
- Student discusses and implements or proposes a clear fail-safe improvement.
- Student separates or defends fan/compressor hardware control, relay/MOSFET protection and state behaviour.
- Student evaluates peer feedback and explains an evidence-based iteration.

## Targeted follow-up prompts

- "Show the exact ADC-to-temperature calculation and explain 0.5 V."
- "What happens at 25 °C in the current implementation?"
- "If the PIR changes during `delay(1000)`, how quickly is the state noticed?"
- "Give an ADC reading that is impossible or implausible for a normal TMP36 test."
- "How would you test this code without opening a serial monitor?"
- "What is the difference between the two output LEDs and real 12 V fan/compressor loads?"
- "How would you stop a compressor short-cycling?"
- "What evidence would you show to prove that a temperature error came from calibration rather than wiring?"