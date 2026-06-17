Got it — you want a **fully clean, professional README with ZERO emojis**, like a real startup / research project.

Here is the final version:

---

# RakshaRide – AI-Powered Golden Hour Decision System

> “When phones fail, decisions shouldn’t.”

RakshaRide is an intelligent emergency response prototype designed for two-wheeler accidents. It improves Golden Hour decision-making using rider verification, vehicle movement analysis, and tilt-based crash detection.

---
##ppt
ppt:
[https://drive.google.com/file/d/1t4KQzMzRU92lzEVE84_uTh540b9A-yls/view?usp=drivesdk](https://drive.google.com/file/d/1t4KQzMzRU92lzEVE84_uTh540b9A-yls/view?usp=drivesdk)
## project

Deployed Project:
[https://ai-43xsf61v5-kaviya1122s-projects.vercel.app](https://ai-43xsf61v5-kaviya1122s-projects.vercel.app)

---

## Demo Video

Watch Demo:
[https://drive.google.com/file/d/1SrHqrbtvCcxLwPw6f-NaN5Aq73CZTIUv/view?usp=drivesdk](https://drive.google.com/file/d/1SrHqrbtvCcxLwPw6f-NaN5Aq73CZTIUv/view?usp=drivesdk)

---

## Screen Recording

Full Walkthrough:
[https://drive.google.com/file/d/1CE-gz4OBLuIdySx3lH5CKNyk2UosCYZZ/view?usp=drivesdk](https://drive.google.com/file/d/1CE-gz4OBLuIdySx3lH5CKNyk2UosCYZZ/view?usp=drivesdk)
---

## Problem Statement

Road accidents often become fatal due to delays in emergency response during the Golden Hour (first 60 minutes).

Key challenges:

* Phones may be damaged or unreachable during accidents
* Emergency alerts may trigger false positives
* Existing systems rely heavily on a single device
* Lack of intelligent verification before escalation

---

## Proposed Solution

RakshaRide introduces a multi-layer intelligent decision system:

* Detects accidents using speed and tilt analysis
* Verifies rider status through automated call simulation
* Uses vehicle movement as a fallback when the phone is unreachable
* Escalates emergency only when necessary

---

## Key Features

### Accident Detection

* Speed drop analysis
* Tilt angle and direction detection
* Crash probability estimation

### Rider Verification System

* Automated emergency call simulation
* Response options:

  * Safe
  * Need Help
  * No Response (timeout)

### Vehicle Movement Intelligence

* Tracks movement after incident
* Determines rider safety even if phone fails
* Reduces false emergency alerts

### Tilt Direction Analysis

* Left and right fall detection
* Frontal collision estimation
* Improves crash detection accuracy

### Risk Scoring Engine

* Multi-factor decision model:

  * Speed drop
  * Tilt angle
  * Response status
  * Vehicle movement
* Outputs severity level:

  * Safe
  * Moderate
  * Critical

---

## System Architecture

Vehicle Sensors / Simulated Data
↓
Accident Detection Engine
↓
Rider Verification System
↓
Decision Engine
↓
Safe / No Response Handling
↓
Vehicle Movement Analysis
↓
Emergency Escalation (if required)

---

## Tech Stack

* Python
* Streamlit
* Pandas
* NumPy
* Plotly
* Folium
* Streamlit Session State

---

## Screenshots

Home Screen
(Add screenshot)

Accident Detection Screen
(Add screenshot)

Verification Call Interface
(Add screenshot)

Emergency Dashboard
(Add screenshot)

---

## Demo Flow

1. Start Ride
2. Simulate normal journey
3. Trigger accident event
4. Verification call is initiated
5. User response handling:

   * Safe → Continue monitoring
   * Need Help → Emergency mode
   * No Response → Vehicle movement analysis
6. Final decision is generated

---

## Innovation Highlights

* Works even if the phone is damaged or unreachable
* Uses post-incident vehicle movement logic
* Reduces false emergency alerts
* Combines physics-based signals with decision intelligence
* Focuses on Golden Hour decision-making rather than only detection

---

## Risk Scoring Model

Risk Score =
Speed Drop Factor +
Tilt Angle Factor +
No Response Factor +
Stationary Duration Factor +
Movement Recovery Factor

Severity Levels:

* 0–40: Safe
* 41–70: Moderate
* 71–100: Critical

---

## Future Scope

* Integration with real GPS trackers
* Smart helmet sensors
* Ambulance API integration
* Hospital pre-arrival alerts
* Real-time emergency dispatch system

---

## Team

kaviya – AI Logic and Decision Engine
kasthuri – UI Development (Streamlit)
shrinithi – Maps, PPT, and Demo

---

## Setup Instructions

git clone [https://github.com/your-username/raksharide.git](https://github.com/your-username/raksharide.git)
cd raksharide
pip install -r requirements.txt
streamlit run app.py

---

## Closing Statement

RakshaRide does not just detect accidents. It determines what should happen next when communication fails.


