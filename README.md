# FailSafe: Self-Healing IoT Network with Lightweight Blockchain-Enabled Resilience

## 🚀 Overview

FailSafe is a resilience-focused IoT framework designed for safety-critical domains such as aviation. The project integrates real-time sensor anomaly detection, autonomous self-healing mechanisms, and blockchain-based immutable event logging to ensure continuous and trustworthy operations even in the presence of failures.

This project was originally developed as part of an internship at the **Center for Computer Networks & Cyber Security (CCNCS), PES University** during June–July 2025.

### 🏆 Achievement

- The project **got selected and presented at the ICTCS 2025 Conference, Jaipur**, recognizing its innovative contribution to IoT reliability and blockchain-enabled transparency.
- Additionally, this work was accepted in **ICTCS 2025 Jaipur Conference**.
---

## 🔍 Problem Addressed

Modern aircraft rely on distributed IoT sensor networks to monitor crucial flight parameters. Traditional fault management systems suffer from:

- Purely reactive fault detection  
- Dependence on manual intervention  
- Centralized and vulnerable logging systems  
- Poor transparency and auditability  

FailSafe transforms this landscape by enabling:

- Proactive prediction of sensor failures  
- Instant activation of redundant sensors  
- Fully autonomous recovery  
- Tamper-proof decentralized logging using blockchain  

---

## 🧠 Key Features

### 1. Synthetic Avionics Sensor Data Simulation

- Realistic multi-sensor data generation for **10 flight-critical sensors**
- Flight-phase aware modeling (Takeoff, Cruise, Landing)
- Gaussian noise injection to mimic real-world uncertainties
- Central `FlightPhaseController` ensures synchronized 1Hz readings

### 2. Fault Injection Framework

- Progressive and phase-aware fault simulation
- Two major fault models implemented:
  - **Accelerometer Bias Drift**
  - **Fuel Temperature Thermal Runaway**

### 3. Reactive Layer – Real-Time Anomaly Detection

- Continuous MQTT-based sensor monitoring
- Timeout-based failure identification
- Automated blockchain logging
- Triggering of self-healing when no backup is active

### 4. Proactive Layer – ML-Based Fault Prediction

- Decision Tree classifier trained on simulated telemetry
- Feature extraction from rolling windows
- Early identification of failure trends
- Pre-emptive activation of redundant sensors

### 5. Autonomous Self-Healing

- Centralized `SelfHealingManager.py`
- Redundant sensor pools per type
- Non-blocking recovery threads
- Millisecond-level response without pilot intervention

### 6. Blockchain and Smart Contracts

- Implemented using **Ethereum blockchain on Ganache**
- Immutable logging of:
  - Failure predictions
  - Confirmed anomalies
  - Healing triggers
  - Backup sensor activations
- Smart contracts ensure deterministic, rule-based actions

### 7. Real-Time Dashboard

- Web-based UI for operational transparency
- Live sensor logs
- Interactive graph view
- Visual anomaly alerts
- Acknowledge and initiate-healing controls

---

## 🛠 Technology Stack

- **IoT Communication:** MQTT Protocol
- **Backend:** Python
- **Machine Learning:** Scikit-learn (Decision Trees)
- **Blockchain:** Ethereum (Ganache), Solidity Smart Contracts
- **Frontend:** React.js with Chart.js visualization
- **Environment:** Ubuntu on VirtualBox

---

## ⚙ System Architecture

The system consists of two tightly integrated layers:

- **Reactive Layer:** Detects failures in real time using inactivity timeouts.
- **Proactive Layer:** Predicts failures based on telemetry trends.

Both layers communicate with the blockchain module to maintain a secure audit trail.

---



