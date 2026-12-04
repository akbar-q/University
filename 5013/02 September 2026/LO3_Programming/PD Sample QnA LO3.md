# Professional Discussion — Sample Q&A for LO3

Purpose
- This file supports the LO3 professional discussion for the HVAC cooling system implemented in the offline test.
- The code reads a TMP36 temperature sensor, detects occupancy with a PIR sensor, controls an air-conditioner LED and drives a fan LED, and reports status through the serial monitor.
- Questions cover P4, P5, M4 and D3, with follow-up prompts to assess understanding rather than memorised answers.

## System implemented in the code

```cpp
const int TMP36_PIN = A0;
const int PIR_PIN = 2;
const int COMPRESSOR_LED = 12;
const int FAN_LED = 13;

float temperature;

void setup() {
  pinMode(PIR_PIN, INPUT);
  pinMode(COMPRESSOR_LED, OUTPUT);
  pinMode(FAN_LED, OUTPUT);
}

void loop() {
  int reading = analogRead(TMP36_PIN);
  float voltage = reading * (5.0 / 1023.0);
  temperature = (voltage - 0.5) * 100.0;

  if (digitalRead(PIR_PIN) == HIGH) {
    if (temperature >= 26) {
      digitalWrite(COMPRESSOR_LED, HIGH);
      digitalWrite(FAN_LED, HIGH);
    }
    if (temperature <= 24) {
      digitalWrite(COMPRESSOR_LED, LOW);
      digitalWrite(FAN_LED, LOW);
    }
  } else {
    digitalWrite(COMPRESSOR_LED, LOW);
    digitalWrite(FAN_LED, LOW);
  }

  delay(1000);
}
```

---

## Structured Q&A

### Question A — P4: Explain the purpose and structure of the implementation

**Q:** Walk through the code from sensor input to both outputs.

**Model answer:**
- `TMP36_PIN` is connected to analogue input A0, while `PIR_PIN` is configured as a digital input on pin 2.
- The compressor and fan LEDs are outputs on pins 12 and 13.
- `analogRead(A0)` gives a value from 0 to 1023 on a 5 V reference. The code converts this to voltage using `reading × (5.0 / 1023.0)`.
- The TMP36 transfer relationship is approximately `(voltage - 0.5) × 100`, so 0.5 V corresponds to 0 °C and each additional 10 mV represents 1 °C.
- In `loop()`, occupancy is checked first. If the PIR output is HIGH and the temperature is at least 26 °C, both outputs are switched on. If temperature falls to 24 °C or below, both are switched off.
- The 24–26 °C interval provides hysteresis. It prevents rapid switching if the temperature fluctuates around one threshold.

**Follow-up:** What happens at a temperature of 25 °C, and why is that possible?  
**Expected answer:** The outputs keep their previous state because neither the ≥26 °C activation nor the ≤24 °C deactivation condition is true.

**Follow-up:** Which pin has the occupancy sensor and what logic level means occupied?  
**Expected answer:** Pin 2 receives the PIR output; `HIGH` means motion/occupancy is detected.

### Question B — P4: Explain the pin configuration and constants

**Q:** Why are `const int` values used for the pin definitions, and what is wrong if the sensor pin is also used as an output?

**Model answer:** Named constants make the pin assignments explicit and reduce the risk of a wrong number being entered in several places. They are not hardware configuration by themselves. `pinMode()` assigns each pin its role: the PIR as input and the two LEDs as outputs.

**Follow-up:** What would happen if `pinMode(PIR_PIN, INPUT)` were omitted?  
**Expected answer:** The pin may remain at an undefined or unsuitable digital mode depending on the board state, so occupancy detection cannot be trusted.

### Question C — P5: Initial test plan

**Q:** Present an initial test plan for the system.

**Model answer:** Test normal operation with known ADC values or a controlled temperature source. Record both PIR states and the temperature band.

| Test | Input | Expected output | Evidence |
|---|---|---|---|
| Sensor conversion | TMP36 output 1.0 V | approximately 50 °C | Serial or calculated result |
| High temperature, occupied | PIR HIGH, temperature 27 °C | Compressor LED and fan LED HIGH | Screenshot or serial log |
| Low temperature, occupied | PIR LOW, temperature 23 °C | Both LEDs LOW | Screenshot or serial log |
| Empty room | PIR LOW, temperature 30 °C | Both LEDs LOW | Screenshot or serial log |
| Hysteresis boundary | Occupied, temperature change 27 → 25 → 23 °C | On at 27 °C, remains on at 25 °C, off at 23 °C | Logged state sequence |

**Follow-up:** Which test first proved that the sensor-to-temperature conversion worked independently of the HVAC logic?  
**Expected answer:** A fixed simulated voltage or known temperature test that compared `temperature` with the calculated reading.

### Question D — P5: Temperature conversion test

**Q:** How would you verify that a TMP36 reading of 512 is converted correctly?

**Model answer:** At 5 V and 512 counts, `voltage` is approximately 2.50 V. The code calculates `(2.50 - 0.5) × 100 = 200 °C`, which is physically possible according to the displayed calculation but clearly unrealistic for a TMP36 room sensor. I would also test a plausible room reading, for example about 0.748 V at 25 °C:

```cpp
float voltage = 512 * (5.0 / 1023.0);
float temperature = (voltage - 0.5) * 100.0;
```

This highlights that the arithmetic alone is correct only for the assumed 5 V reference and an appropriate ADC reading. For 512 at 5 V the sensor voltage is 2.50 V, corresponding to 200 °C; this may indicate an incorrect calibration, wiring, or test input.

**Follow-up:** What ADC reading corresponds approximately to 25 °C on a 5 V Arduino?  
**Expected answer:** 25 °C gives approximately 0.75 V, and `0.75 / 5 × 1023 ≈ 154` counts.

### Question E — M4: Refined test plan and edge cases

**Q:** How would you refine the P5 test plan to cover all significant branches and faults?

**Model answer:** A refined plan should include:
- PIR LOW and PIR HIGH at low, middle and high temperatures.
- Boundary values at 24 °C and 26 °C, because the code uses `<=` and `>=`.
- Repeated transitions to detect relay/LED contact bounce and false PIR pulses.
- Minimum and maximum valid ADC readings.
- Sensor disconnected or shorted, represented in a simulation or by forced ADC values.
- Long-running tests to check repeatability and the 1-second loop delay.
- Power-up/power-cycle behaviour.

The pass criterion should state the required output, not just whether the code ran. For example, at 26 °C with PIR HIGH, both outputs must become HIGH within one loop period; when PIR goes LOW, both outputs must become LOW in the next loop iteration.

**Follow-up:** Why is 25 °C an edge condition?  
**Expected answer:** It is inside the hysteresis band, so no threshold action occurs and the prior state is preserved.

### Question F — M4: Hysteresis and switching

**Q:** Why does the code use separate 26 °C and 24 °C thresholds instead of one 25 °C threshold?

**Model answer:** Two thresholds create hysteresis. A single threshold can cause repeated output changes if the measured temperature oscillates by a fraction of a degree due to sensor noise. The wider band means the system remains stable once cooling starts and does not stop until the room is genuinely cooler.

**Follow-up:** What are the two risks of making the hysteresis band too large or too small?  
**Expected answer:** A too-small band can cause excessive cycling; a too-large band can leave the room hot or cold for too long.

### Question G — M4: Code quality and modularity

**Q:** What is this code's main limitation, and how would you improve its structure?

**Model answer:** `loop()` contains sensing, conversion, decision and output control together. It is understandable for a short implementation, but a more maintainable design would have separate functions such as `readTemperature()`, `roomIsOccupied()` and `setCoolingState()`. The threshold constants would be named rather than embedded in `if` statements, and serial diagnostics could be printed for test evidence.

Example structure:

```cpp
const float COOL_ON_THRESHOLD = 26.0;
const float COOL_OFF_THRESHOLD = 24.0;

float readTemperature() {
  int reading = analogRead(TMP36_PIN);
  float voltage = reading * (5.0 / 1023.0);
  return (voltage - 0.5) * 100.0;
}

void setCooling(bool coolingOn) {
  digitalWrite(COMPRESSOR_LED, coolingOn ? HIGH : LOW);
  digitalWrite(FAN_LED, coolingOn ? HIGH : LOW);
}
```

**Follow-up:** How could you test the 24 °C/26 °C decision logic without hardware?  
**Expected answer:** Put the threshold decision in a function that accepts a temperature value and PIR result, then test it with values below, at and above each threshold.

### Question H — M4: Non-blocking timing and response

**Q:** Does the code block while running? What is the role of `delay(1000)`?

**Model answer:** The code is not process-blocking in the sense of waiting for a network or PWM sequence, but `delay(1000)` pauses `loop()` for one second. During that time, the PIR and temperature are not sampled. A more responsive design could use `millis()` to set an output at 1-second intervals while still allowing the loop to continue.

**Follow-up:** If an occupancy signal arrives during the delay, how quickly can the system detect it?  
**Expected answer:** At worst, after the 1-second delay plus the time to execute the next loop, and not necessarily in exactly one second due to scheduling and loop timing.

### Question I — D3: Debugging evidence

**Q:** Give a realistic bug that could occur in this implementation and explain how you would diagnose and fix it.

**Model answer:** If both outputs remain off above 26 °C, I would log the ADC reading, converted voltage and temperature, and log the PIR result on every loop. I could also test the PIR separately with an LED, and test each output pin. A sample diagnosis might reveal that the PIR is configured as LOW on the system used, that pin wiring is incorrect, or that the TMP36 is providing the wrong voltage. The fix would address the identified cause, followed by a boundary retest at 26 °C.

**Follow-up:** How would you prove which of the temperature, PIR or output stages caused the fault?  
**Expected answer:** Test each stage independently: measure sensor voltage, print ADC and temperature values, force a known PIR state, and command the outputs directly before repeating the full decision.

### Question J — D3: Presence, hysteresis and failsafe evaluation

**Q:** Critically evaluate the occupancy and output behaviour.

**Model answer:** The system has a safe fail mode for an empty room because every occupied-temperature branch is subordinate to `PIR_PIN == HIGH`. When the PIR becomes LOW, both outputs are switched off immediately on the next loop. However, false PIR readings, false HIGH pulses and sensor noise can change behaviour. The code has no PIR timeout state, debounce, ADC range check or sensor fault detection.

**Follow-up:** What would you improve first?  
**Expected answer:** Read the PIR several times or apply a short stable-time confirmation, validate the ADC and temperature range, and add serial/log output. On real hardware, the compressor should be driven using an appropriate relay or motor driver rather than directly from an output LED.

### Question K — D3: Fan and compressor control

**Q:** The code switches both LEDs together. If this were adapted for real fan and compressor hardware, what would need to change?

**Model answer:** The LEDs are indicators or outputs for the simulation. Real loads need a suitable relay, MOSFET or motor driver rated for the current and voltage. Flyback protection may be required for an inductive relay coil, and the compressor should include an appropriate minimum off-time to avoid short cycling. The software would then separate fan and compressor control, rather than commanding both as one Boolean state.

**Follow-up:** Could the fan remain on at the same speed while the compressor turns on and off?  
**Expected answer:** Yes, but that is not shown in the current code. It would require separate output pins and independent control logic.

### Question L — D3: Measurement and limitations

**Q:** What measurements would you take to evaluate the working system?

**Model answer:** For each test, record the raw ADC value, calculated voltage and temperature, PIR state, final output state and elapsed test time. Repeat boundary tests several times and count false starts or unwanted shutdowns. I would compare the TMP36-calculated temperature with a calibrated thermometer and calculate the temperature error and maximum drift.

**Example improvement:** Replace blocking `delay(1000)` with `millis()`; add range checking for ADC and temperature; store the previous cooling state; and use separate functions and constants for all thresholds and timing.

### Question M — Professional reflection

**Q:** Which artefacts would you present for P4, P5, M4 and D3?

**Model answer:**
- P4: final source code and a line-by-line explanation of the input, conversion and output decisions.
- P5: initial test plan with simple pass/fail cases and evidence.
- M4: refined boundary, fault and repeatability tests with logs or screenshots.
- D3: measured sensor accuracy, observed output behaviour, peer feedback, one real defect and one evidence-based improvement.

---

## Quick viva prompts

- Show the exact line that converts `analogRead()` to temperature and explain every factor.
- What output state occurs if the room is 25 °C and the PIR is HIGH?
- Why does the code switch both outputs OFF for an unoccupied room regardless of temperature?
- Explain the difference between the 24 °C and 26 °C boundaries.
- How would you test the code if the TMP36 or PIR was unavailable?
- What would you change to make the fan a PWM/variable-speed output?
- What should the code add before controlling real compressor or fan hardware?