# System Design

## Architecture Overview

The respiration monitor system consists of three main components:

1. Embedded Hardware Device - Sensor unit integrated into the mask
2. Mobile Application - Android app for monitoring and alerts
3. Communication Layer - Wireless data transmission between components

## Hardware Design

### Core Components
- CO<sub>2</sub> Sensor: High-precision sensor capable of ≥1Hz sampling rate
- Microcontroller: Low-power MCU for data processing and wireless communication
- Battery: Rechargeable lithium battery for extended operation
- Wireless Module: Bluetooth Low Energy (BLE) for secure communication
- Alert System: LED indicators and vibration motor for immediate alerts
 
<img width="1253" height="531" alt="image" src="https://github.com/user-attachments/assets/adfb7f89-fb57-4490-b274-00a7b4434d6a" />

### Physical Constraints
- Size: Must fit within mask constraints without affecting breathability
- Weight: Lightweight design to ensure user comfort
- Mounting: Secure attachment mechanism that doesn't compromise mask seal
- Sensor safety: Most sensors get damaged in high humidity environements due to condensation. So, hydrophobic PTFE membrane is used to protect the sensor surface from humidity.

## Software Design

### Embedded Firmware
- Data Acquisition: Continuous CO<sub>2</sub> level monitoring
- Signal Processing: Real-time calculation of respiration patterns
- Alert Logic: Threshold-based detection of abnormal conditions
- Communication Protocol: Secure BLE data transmission
- Power Management: Sleep modes and power optimization

### Mobile Application (Android)
- User Interface: Simple, intuitive dashboard
- Real-time Monitoring: Live display of CO<sub>2</sub> levels and respiration rate
- Alert System: Push notifications and audio/visual alerts
- Data Logging: Historical data storage and visualization
- Settings: Customizable thresholds and preferences

<img width="893" height="627" alt="image" src="https://github.com/user-attachments/assets/b6518dce-9833-4d85-8009-906f535d0d34" />

## Communication Protocol

### Data Transmission
- Technology: Bluetooth Low Energy (BLE) 5.0
- Security: AES encryption for data protection
- Frequency: Real-time streaming with 1Hz minimum update rate
- Range: 10-meter operating range
- Power: Optimized for battery life


## Alert System

### Threshold Levels
- Normal: CO<sub>2</sub> < 1000 ppm
- Warning: CO<sub>2</sub> 1000-5000 ppm
- Critical: CO<sub>2</sub> > 5000 ppm

### Alert Types
1. Visual: Vibraation and sound indicators on device, app notifications
2. Haptic: Vibration alerts on device and phone
3. Audio: Configurable sound alerts on mobile app

<img width="1326" height="547" alt="image" src="https://github.com/user-attachments/assets/a7f67634-faf0-4f4f-8b0d-fc5112ea98d0" />

## Power Management

### Battery Life Optimization
- Sleep Modes: MCU enters low-power states between measurements
- Dynamic Sampling: Adjust sampling rate based on detected patterns
- BLE Optimization: Connection interval management
- Battery Monitoring: Real-time power level tracking

### Expected Performance
- Continuous Operation: 8-12 hours on single charge
- Standby Time: 24-48 hours
- Charging: USB-C charging port with 2-hour charge time

## Security Considerations

### Data Protection
- Encryption: AES-256 encryption for all transmitted data
- Authentication: Device pairing and authentication protocols
- Privacy: Local data processing where possible
- Compliance: HIPAA-compliant data handling

### Network Security
- Data Integrity: Checksums and validation
- Access Control: User authentication on mobile app
