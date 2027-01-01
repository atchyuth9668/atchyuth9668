# Engineering project portfolio

These case studies describe hands-on project concepts and designs. Diagrams are simplified functional architectures, not electrical wiring schematics. Validation plans are proposed checks, not recorded test results. Firmware, photographs and measured performance are not included.

## ESP32 smart home automation

**Objective:** Integrate environmental sensing, appliance control and security modes.

**Hardware:** ESP32, PIR, DHT11, ultrasonic sensor, relay modules, servo, buzzer and manual switches.

```mermaid
flowchart LR
 S[Sensors and switches] --> E[ESP32]
 E <--> C[IoT dashboard]
 E --> A[Relays and servo]
 E --> B[Buzzer]
```

Design considerations: manual override, safe relay defaults, sensor filtering, network-loss behavior. Use isolated low-voltage demonstration loads; mains installations require qualified electrical work.

Validation plan: test each input independently, verify mode transitions, simulate connectivity loss and check restart behavior.

## Autonomous mobile robotics

**Objective:** Build obstacle-avoiding and line-following mobile robots.

**Hardware:** Arduino Uno, L298N, DC geared motors, HC-SR04 ultrasonic sensors or digital IR sensors.

```mermaid
flowchart LR
 S[Distance or line sensors] --> M[Arduino control logic]
 M --> D[Motor driver]
 D --> W[Left and right motors]
```

Design considerations: PWM speed tuning, sensor thresholds, ultrasonic cross-talk, obstacle recovery and common ground.

Validation plan: straight tracks, curves, blocked paths, sensor dropout and low-battery behavior.

## RFID smart parking

**Objective:** Demonstrate controlled entry with occupancy sensing and a model barrier.

**Hardware:** MFRC522 RFID reader, IR sensor, OLED and servo.

```mermaid
flowchart LR
 R[RFID reader] --> C[Microcontroller]
 I[IR occupancy sensor] --> C
 C --> O[OLED status]
 C --> S[Servo barrier]
```

Validation plan: authorized and unauthorized cards, occupied-space handling, repeated scans and power cycling. A model servo barrier is not a safety-rated real vehicle gate.

## Ultrasonic radar visualization

**Objective:** Display distance measurements across a rotating sensor sweep.

**Hardware and software:** Arduino, ultrasonic sensor, servo, serial interface, Python and Flask.

```mermaid
flowchart LR
 U[Ultrasonic sensor] --> A[Arduino]
 A --> S[Servo sweep]
 A --> P[Serial data]
 P --> F[Python Flask visualization]
```

Validation plan: known-distance targets, angle consistency, no-echo handling and serial reconnection. This is an acoustic ranging demonstration, not radio-frequency radar.

## ESP32 health monitoring prototype

**Objective:** Explore optical pulse sensing and temperature display.

**Hardware:** ESP32, MAX30100, DS18B20 and TFT display.

Validation plan: verify sensor communication, display configuration, invalid readings and stable sampling. Educational prototype only; not a medical device or suitable for clinical decisions.

## Documentation roadmap

For each project, publish original source code, exact board and library versions, wiring, bill of materials, photographs and measured validation results after reviewing ownership and removing confidential information.
