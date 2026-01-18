\# Fall Detection Wearable v1.1 (Apple Watch-style)



\## Goal

Wearable detects falls and escalates alerts only when needed.

\- If user recovers quickly (moves/stands) within 3s -> no alert

\- If user is inactive >= 3s -> ask for response (vibrate+buzzer+countdown)

\- If no response -> Emergency alert with location via phone gateway



\## Hardware

\- ESP32-S3 (BLE + optional Wi-Fi)

\- 6-axis IMU (acc+gyro)

\- Vibration motor + buzzer

\- Cancel/SOS button

\- Small display (optional in week 1)

\- LiPo battery + charger/protection



\## State Machine

MONITORING

&nbsp; -> SUSPECTED\_FALL (impact + orientation change)

&nbsp; -> RECOVERY\_CHECK (0..3s)

&nbsp;     - if motion indicates recovery -> RESOLVED (Recovered quickly)

&nbsp;     - else if inactivity >= 3s -> NEED\_RESPONSE

&nbsp; -> NEED\_RESPONSE (countdown)

&nbsp;     - if button pressed OR strong motion -> RESOLVED (User responded)

&nbsp;     - else -> EMERGENCY\_SENT



\## Gateway (Android Phone)

\- BLE receives event: FALL\_EMERGENCY

\- Gets GPS: lat/lon + accuracy + maps link

\- Sends Telegram alert

\- Opens SMS template (optional auto-send later)

\- Contact list A/B/C with escalation if not handled after X seconds



\## Metrics (A-level)

\- Confusion matrix, Precision/Recall for Fall

\- False alarm rate during daily activities

\- Latency: fall confirmed -> alert delivered

\- Battery runtime estimate



