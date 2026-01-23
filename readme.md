# Smart Library Study Table Monitoring System

An Arduino-based autonomous monitoring system that manages library noise levels and tracks table occupancy to enhance the library experience for both patrons and staff.

![Arduino](https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=Arduino&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)

## 📋 Overview

This project addresses two critical challenges in modern libraries:
- **Noise Management**: Automated monitoring and progressive alert system for noise violations
- **Table Occupancy Detection**: Real-time tracking to prevent space hoarding and improve resource utilization

The system achieves **95% accuracy** in occupancy detection and uses a 5-stage progressive alert mechanism before requiring staff intervention.

## ✨ Features

- **Dual Occupancy Detection**: Combines ultrasonic (HC-SR04) and IR sensors for reliable presence detection
- **Smart Noise Monitoring**: KY-038 sound sensor with exponential moving average filtering
- **Progressive Alert System**: 5-stage warning cycle (LEDs → Buzzer → SMS to staff)
- **Temporary Leave Management**: 20-minute seat hold feature for brief absences
- **Real-time Display**: 16×2 LCD shows current table status
- **Remote Notifications**: GSM module sends SMS alerts to library staff
- **Low Power Design**: Energy-efficient components suitable for long-term deployment

## 🔧 Hardware Components

| Component | Model/Type | Purpose |
|-----------|------------|---------|
| Microcontroller | Arduino Uno R3 | Central processing unit |
| Distance Sensor | HC-SR04 Ultrasonic | Primary occupancy detection |
| Proximity Sensor | IR Obstacle Avoidance | Secondary occupancy confirmation |
| Sound Sensor | KY-038 | Noise level monitoring |
| Communication | SIM800L GSM Module | SMS notifications |
| Display | 16×2 LCD (I2C) | Status display |
| Power | 3.7V Li-ion Battery | GSM module power supply |
| Indicators | LEDs (Red, Yellow, Green, Blue) | Visual status feedback |
| Alert | Active Buzzer | Audible warnings |

**Total Cost**: ~৳2,554 BDT (~$21 USD)

## 📊 System States

### Table Status
- 🟢 **Green LED**: Table unoccupied and available
- 🔴 **Red LED**: Table occupied, noise monitoring active
- 🟡 **Yellow LED**: Temporary hold (user left briefly)

### Noise Alert Stages
1. Blue LED blinks (initial warning)
2. Continued blue LED blinking
3. Additional visual indicator
4. Buzzer activation
5. SMS sent to library staff via GSM module

## 🚀 How It Works

### Occupancy Detection
1. Both ultrasonic and IR sensors must detect presence simultaneously
2. Presence must persist for **30 seconds** to confirm occupancy (prevents false positives from passing people)
3. Red LED activates and noise monitoring begins
4. If user leaves, system enters 20-minute hold period (Yellow LED)
5. If user doesn't return within 20 minutes, table marked as available (Green LED)

### Noise Monitoring
- Monitors speech volatility using threshold of 2.2
- Uses exponential moving average to smooth sensor readings
- Noise must persist for **10 seconds** to trigger alerts (filters out coughs, dropped items)
- Progressive escalation through 5 warning stages
- Final stage sends SMS notification to staff

## 📈 Performance Metrics

| Metric | Result |
|--------|--------|
| True Positive Rate | 95% |
| False Positive Rate | 5% |
| Detection Time | 30 ± 0.3 seconds |
| Noise Response Time | 10 seconds sustained |

### Noise Detection Accuracy
- **Whisper (35-40 dB)**: No trigger ✓
- **Normal talk (55-60 dB)**: Triggers after 10s ✓
- **Loud talk (70-75 dB)**: Triggers after 10s ✓
- **Ambient library (40-45 dB)**: No trigger ✓

## 🛠️ Technical Implementation

### Communication Protocols
- **I2C**: LCD display (2-wire communication)
- **UART**: GSM module (asynchronous serial)

### Key Design Decisions

**Challenge**: False positives from bags/coats  
**Solution**: Dual-sensor approach (ultrasonic + IR) with 30s confirmation

**Challenge**: GSM module power issues  
**Solution**: Separate 3.7V battery for GSM module

**Challenge**: Sound sensor sensitivity  
**Solution**: 10-second sustained noise requirement + exponential moving average

**Challenge**: LCD flickering  
**Solution**: Update display only on state changes

**Challenge**: Timing conflicts  
**Solution**: Use `millis()` instead of `delay()` for non-blocking code

## 🌱 Sustainability

- **Low Power**: All components operate at 5V or 3.7V with minimal current draw
- **Modular Design**: Individual components easily replaceable/repairable
- **Rechargeable Battery**: Eliminates disposable battery waste
- **Reusable Components**: Arduino and sensors can be repurposed for other projects
- **Energy Efficient**: Suitable for continuous operation in library environments

## 🔮 Future Enhancements

- [ ] **Library Table Network**: Connect multiple tables to a central hub
- [ ] **Mobile App**: Real-time monitoring dashboard for staff and students
- [ ] **Remote Occupancy View**: Students can check table availability before visiting
- [ ] **Computer Vision**: ML-based occupancy detection for improved accuracy
- [ ] **Data Analytics**: Track usage patterns and peak hours
- [ ] **Individual Noise Source Detection**: Identify which person is causing disturbance

## ⚠️ Known Limitations

- **Sound Sensor Quality**: High sensitivity requires complex noise calculation algorithms
- **Short-Term Absences**: Cannot detect belongings, only human presence (hence 20-min hold)
- **Power Requirements**: Currently needs external power connection for extended use
- **Memory Constraints**: Arduino Uno (2KB RAM) limits statistical data collection
- **Multi-Person Scenarios**: Cannot identify specific noise source when multiple people present
- **Placement Sensitivity**: Large bags placed directly above ultrasonic sensor can trigger false positives (5% rate)

## 📚 Research Foundation

This project addresses documented library challenges:
- Modern libraries experience noise levels reaching **70.5 dB** during peak hours (Ali, 2024)
- WHO recommends **35-45 dB** for study environments
- Students at 60 dB report **3× higher mental workload** than in quiet conditions
- **62% of patrons** are disturbed by noise, but formal complaints are rare (only 0.05% of visitors)
- Significant space inefficiency due to unattended belongings (Breen, 2018)

## 👥 Contributors

**Shiva Prasad Sarkar** (23101302)
- Hardware implementation
- Noise monitoring system development
- Sound sensor integration and calibration
- Buzzer and LED logic implementation

## 📄 License

This project was developed as part of CSE360: Computer Interfacing course at BRAC University.

## 🔗 References

1. Ali, R. S. (2024). Noise level in Kirkuk University Library. *Ibn Al-Haitham Journal for Pure and Applied Sciences*, 37(4), 226–235.
2. Breen, M., Dundon, M., & McCaffrey, C. (2018). Making every seat count: Space management at peak times in a university library. *New Review of Academic Librarianship*, 24(1), 105–118.
3. Chaputula, A. H. (2021). Effects of digital devices on noise levels in an academic library. *Digital Library Perspectives*, 37(4), 395–408.
4. Nasuli, J. A. T., et al. (2023). Enhancing library silence: NOISYFIER-SVM with machine learning analysis. *International Journal of Advanced Research and Publications*, 6(8), 30–34.

## 📧 Contact

For questions or collaboration opportunities, please open an issue in this repository.

---

**Course**: CSE360 - Computer Interfacing  
**Institution**: BRAC University, Department of Computer Science and Engineering  
**Date**: January 2026
