# ECG (EKG) Monitoring System — Arduino Based Heart Signal Project

---

## 1. Abstract

This project presents a simple ECG (electrocardiogram) monitoring system built using Arduino. The system captures very small electrical signals from the human body and converts them into digital data that can be visualized on a computer.

Our goal was to understand, at a basic level, how medical devices are able to measure and display heart activity.

---

## 2. Motivation

We chose this project because we were interested in biomedical engineering and how biological signals can be detected using simple electronic systems.

We wanted to see how such a small electrical signal, like heart activity, can be captured, amplified, and displayed in real time.

---

## 3. Objectives

- Build a simple ECG signal acquisition system  
- Capture electrical signals from the human heart  
- Understand basic biomedical signal concepts  
- Interface an analog sensor with Arduino  
- Display the signal in real time on a computer  

---

## 4. System Overview

The system is divided into three main parts:

### Input
Surface electrodes placed on the body capture the heart’s electrical activity.

### Processing
Arduino reads the analog signal from the ECG module and converts it into digital data.

### Output
The signal is sent to a computer and displayed as a real-time graph.

---

## 5. Hardware Components

- Arduino Uno  
- ECG sensor module  
- Surface electrodes  
- Connecting wires  
- Stable power supply  
- Laptop with serial plotter or visualization software  

---

## 6. How We Built It

We built the system step by step:

### 1. Hardware connection
We connected the electrodes to the ECG module and then linked it to Arduino.

### 2. Signal reading
Arduino reads the analog signal coming from the sensor.

### 3. Visualization
The data is sent to a computer and displayed as a live graph.

---

## 7. Code - Arduino IDE

const int ecgPin = A0;
const int loPlus = 10;
const int loMinus = 11;

void setup() {
  Serial.begin(115200);
  pinMode(loPlus, INPUT);
  pinMode(loMinus, INPUT);
}

void loop() {

  if (digitalRead(loPlus) == 1 || digitalRead(loMinus) == 1) {
    Serial.println(0);   
  } 
  else {
    int ecgValue = analogRead(ecgPin);
    Serial.println(ecgValue);
  }

  delay(4);  
}

## 8. How It Works

The electrodes detect very small electrical signals produced by the heart.

These signals are:
- amplified by the ECG module  
- filtered to reduce noise  
- sent to Arduino for processing  

Arduino does not interpret medical data; it simply forwards the signal for visualization.

---

## 9. Results

We were able to obtain a stable real-time heartbeat waveform.

The signal shows periodic variations that correspond to the cardiac cycle.

However, the signal is sensitive to movement and electrode placement.

---

## 10. Challenges

- High noise levels in the beginning  
- Unstable signal due to electrode placement  
- Sensitivity to body movement  

---

## 11. Solutions

- Improved electrode contact with the skin  
- Reduced external electrical noise  
- Adjusted signal reading stability in software  

---

## 12. What We Learned

- How biomedical signals work in practice  
- How weak electrical signals can be measured  
- How signal amplification is required for ECG systems  
- Why filtering is important in real-world data  

---

## 13. Limitations

This project is purely educational and not intended for medical use.

The signal is simplified and should not be used for diagnosis.

---

## 14. Future Improvements

- More advanced digital filtering techniques  
- Wireless data transmission  
- Heart rate detection algorithms  
- Wearable version of the system  

---

## 15. Conclusion

This project helped us understand how biological signals can be captured and transformed into digital data using embedded systems.

It was one of the most interesting projects because it combines electronics with real human physiological signals.

---

## 16. Authors

Aetherion Robotics Team  
Student Engineering Project  

---
## 17. Attachments

<img width="1090" height="1454" alt="image" src="https://github.com/user-attachments/assets/bd9ecc7f-08cb-4abf-9621-f4b8d2b4c53d" />

<img width="1090" height="1454" alt="image" src="https://github.com/user-attachments/assets/3c960f43-fc8e-48ff-aed9-f0be41c6316d" />

<img width="1090" height="1454" alt="image" src="https://github.com/user-attachments/assets/d462943f-6fa0-477c-990a-af684c990a9a" />

<img width="950" height="563" alt="image" src="https://github.com/user-attachments/assets/c4eab667-dd79-490a-95f7-31a3cf1943a4" />

<img width="1090" height="501" alt="image" src="https://github.com/user-attachments/assets/c3c61f71-b989-4786-b3d0-4143a9e5a45f" />

<img width="1600" height="1200" alt="4504c059-e4d2-4ccd-94ce-3695615046ac" src="https://github.com/user-attachments/assets/2dcf0df2-fc62-473b-8b9f-f6dd518630d9" />

https://github.com/user-attachments/assets/48c9ec66-9361-460d-a106-31883b645488

