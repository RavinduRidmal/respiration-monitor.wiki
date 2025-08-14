# Functional Requirements

- The device should be able to detect CO<sub>2</sub> levels inside the mask with high accuracy.
- The humidity and the temperature of the air the user is breathing are also analysed, and it is used to alert the user if the values are not at an appropriate level.
- The humidity sensor data should be used in calculating the respiration rate of the individual.
- If the CO<sub>2</sub> level is too high, it must be able to notify the users.
- The device should provide real-time alerts for abnormal respiratory patterns.
- The system should record data for later for analysis by healthcare professionals in an emergency.

# Non-functional Requirements

| **Category**      | **Details**                                                                                                                                         |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Portability**   | - Must fit inside a mask: small and lightweight.<br>- Powered by a battery.<br>- Wireless communication with mobile app.                            |
| **Availability**  | - Low power consumption for long-term use.<br>- Real-time alerts for critical respiratory issues.                                                   |
| **Security**      | - Personal data must be secured.<br>- Communication with the mobile app should be encrypted and secure.                                             |
| **Compatibility** | - Initial release should support Android OS.<br>- Future iterations may expand platform support.                                                    |
| **Usability**     | - Easy to operate for users from all technical backgrounds.<br>- Hardware must not interfere with mask breathability or compromise the seal.        |
| **Accuracy**      | - Humidity sensor must operate at ≥ 1 Hz with high accuracy.<br>- Algorithms should be used to extract reliable breathing patterns (e.g., rate, rhythm). |
