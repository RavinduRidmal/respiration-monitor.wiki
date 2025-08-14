# System Design

## Architecture Overview

The respiration monitor system consists of three main components:

1. Embedded Hardware Device - Sensor unit integrated into the mask
2. Mobile Application - Android app for monitoring and alerts
3. Communication Layer - Wireless data transmission between components

## Hardware Design

### Core Components
- CO<sub>2</sub> Sensor: High-precision sensor.
- Humidity Sensor: SHT41 humidity sensor with high frequency sampling rate.
- Microcontroller: Low-power MCU for data processing and wireless communication
- Battery: Rechargeable lithium battery for extended operation
- Wireless Module: Bluetooth Low Energy (BLE) for secure communication
- Alert System: LED indicators and vibration motor for immediate alerts

<img width="1244" height="564" alt="image" src="https://github.com/user-attachments/assets/e73b7049-794a-42cc-8176-b4e257dbb5df" />

### Physical Constraints
- Size: Must fit within mask constraints without affecting breathability
- Weight: Lightweight design to ensure user comfort
- Mounting: Secure attachment mechanism that doesn't compromise mask seal
- Sensor safety: Most sensors get damaged in high-humidity environments due to condensation. So, ha ydrophobic PTFE membrane is used to protect the sensor surfaces from humidity.

## Software Design

### Embedded Firmware
- Data Acquisition: Continuous CO<sub>2</sub> level monitoring
- Signal Processing: Real-time calculation of respiration patterns
- Frequency pattern recognition.
- Alert Logic: Threshold-based detection of abnormal conditions
- Communication Protocol: Secure BLE data transmission
- Power Management: Sleep modes and power optimization

### Mobile Application (Android)
- User Interface: Simple, intuitive dashboard
- Real-time Monitoring: Live display of CO<sub>2</sub> levels and respiration rate
- Alert System: Push notifications and audio/visual alerts
- Data Logging: Historical data storage and visualization
- Settings: Customizable thresholds and preferences

![StateDiagramEmbeddedDevice](https://github.com/user-attachments/assets/19a2413a-63b9-45c5-853b-8ea00aa9c2df)

![StateDiagramMobileApp](https://github.com/user-attachments/assets/57ad2945-0523-4903-a454-cce93e540863)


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
1. Visual: app notifications
2. Haptic: Vibration alerts on phone
3. Audio: Configurable sound alerts on mobile app and the device

<img width="1307" height="554" alt="image" src="https://github.com/user-attachments/assets/9de68026-f7e7-4d9f-8bfd-1d02a8b6cde9" />

## Power Management

### Battery Life Optimization
- Sleep Modes: MCU enters low-power states between measurements
- Dynamic Sampling: Adjust sampling rate based on detected patterns
- BLE Optimisation: Connection interval management
- Battery Monitoring: Real-time power level tracking

### Expected Performance
To-Do
## Security Considerations

### Data Protection
Not implemented or available features.
- Encryption: AES-256 encryption for all transmitted data
- Authentication: Device pairing and authentication protocols
- Privacy: Local data processing where possible
- Compliance: HIPAA-compliant data handling

### Network Security
NOt sure whether these featue will be implemented.
- Data Integrity: Checksums and validation
- Access Control: User authentication on mobile app
