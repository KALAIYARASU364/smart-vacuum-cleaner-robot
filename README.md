# Smart Vacuum Cleaner Robot with Mobile Application

**Project type:** Design Thinking Mini-Project  
**Development status:** Concept / proposed design (not physically built or tested)  
**Domain:** Robotics, Embedded Systems, Mobile Application, Home Automation

## Overview
The Smart Vacuum Cleaner Robot is a proposed home-cleaning system intended to reduce the time and effort required for routine floor cleaning. The concept combines a mobile robotic platform, obstacle detection, a vacuum/dust-collection mechanism, and a companion mobile application.

> **Status note:** This repository documents a design concept. The hardware, firmware, mobile application, and performance described here are proposed designs, not completed or validated implementations.

## Problem Statement
Manual floor cleaning can be repetitive and time-consuming. Users may also find it difficult to clean under furniture or maintain a regular cleaning schedule. This concept explores a compact robot that can move around a room, detect obstacles, collect dust, and be controlled through a mobile interface.

## Proposed Objectives
- Develop a conceptual autonomous floor-cleaning robot.
- Explore obstacle detection and basic navigation.
- Propose a dust collection and suction arrangement.
- Design a mobile-app interface for start, stop, status, and mode selection.
- Consider safety, maintainability, affordability, and future upgrades.

## Proposed Features
- Start / pause / stop control from a mobile application.
- Obstacle detection using front-mounted distance sensors.
- Basic room movement using a differential-drive arrangement.
- Dust collection using a fan and removable dust container.
- Battery-powered operation.
- Status indication in the app (proposed).

These are target features only. They should not be described as implemented until tested on a physical prototype.

## System Concept
```text
             MOBILE APPLICATION
        (Start / Stop / Mode / Status)
                      |
                 Wi-Fi / BLE
                      |
              ROBOT CONTROLLER
             (e.g. ESP32 - proposed)
               /      |       \
              /       |        \
       Motor Driver  Sensors   Vacuum Driver
           |           |            |
      DC Gear Motors  Obstacle     Fan / Suction
                      Detection       |
                                  Dust Container
```

## Repository Guide
- `docs/` — design-thinking and system-planning documents.
- `hardware/` — proposed components, wiring concept, and mechanical notes.
- `firmware/` — controller logic proposal and pseudocode.
- `mobile-app/` — app requirements, screen plan, and UI flow.
- `portfolio/` — concise project summary for a portfolio or resume.
- `images/` — add your own sketches, CAD renders, circuit drawings, and screenshots.

## Proposed Development Roadmap
1. Validate user needs and cleaning requirements.
2. Create a chassis and mechanical layout in CAD.
3. Select motors, sensors, controller, fan, and battery.
4. Prepare circuit and power-distribution design.
5. Implement manual drive and emergency stop.
6. Add obstacle detection and navigation.
7. Integrate the suction and dust collection system.
8. Develop and test the mobile application.
9. Conduct controlled floor-cleaning and safety tests.

## Safety Considerations
- Include a physical power switch and accessible emergency stop.
- Protect fan blades and moving wheels.
- Use a battery protection circuit and correctly rated charger.
- Keep electronics isolated from dust and accidental liquid exposure.
- Do not operate an untested design unattended.

## Current Limitations
- No physical prototype has been built or tested.
- No measured cleaning efficiency, runtime, navigation accuracy, or obstacle-detection performance is available.
- Circuit values, dimensions, and component models must be finalized during detailed design.

## Author
**KALAIYARASU R**  
B.E. Mechanical and Mechatronics Engineering (Additive Manufacturing)  
SNS College of Engineering

## License
This project is released under the MIT License. See `LICENSE`.
