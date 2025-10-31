# 🌬️ SmartAir – Intelligent Air Quality Monitoring & Alert System

> 🧠 An IoT-based smart air quality monitoring solution designed for **healthy and productive classrooms**, created under the **Smart Education** theme.

---

## 🧾 Overview
**SmartAir** is an intelligent, affordable, and scalable IoT system that continuously monitors indoor air quality in classrooms.  
It measures **CO₂, PM2.5, temperature, and humidity**, predicts deteriorating air conditions using AI, and sends **real-time alerts** to ensure students and teachers breathe clean air.

This project was developed under **Problem Statement ID: PSH017 – Mini Air Quality Monitor**, for the **Make-a-thon / Smart India Hackathon**, by **Team Novaminds**.

---

## 🎯 Purpose
Classrooms often face **poor ventilation** and **rising CO₂ levels**, which directly affect student health and focus.  
SmartAir was designed to:
- Detect dust, smoke, CO₂, humidity, and temperature levels in real-time  
- Provide early warnings before conditions become unsafe  
- Help schools make **data-driven decisions** to maintain healthy environments  
- Promote **environmental awareness** and **eco-friendly habits** among students  

---

## 💡 Key Features
✅ **Continuous Monitoring:** Tracks CO₂, dust, temperature, and humidity throughout the day.  
✅ **Smart AI Decisions:** Predicts air quality trends and recommends preventive actions.  
✅ **Quick Safety Alerts:** Sends buzzer, LED, or message alerts when air quality worsens.  
✅ **Central Dashboard:** Displays all classroom data in one interface with reports and analytics.  
✅ **Sustainable Design:** Runs on low power or solar energy; easily deployable in schools.  
✅ **Affordable Innovation:** Costs less than ₹3,000 per unit – up to 70% cheaper than commercial monitors.  
✅ **Educational Impact:** Encourages environmental responsibility among students.  

---

## 🧩 System Architecture
**Hardware Components:**
- ESP32 / NodeMCU (Wi-Fi microcontroller)  
- MQ135 Gas Sensor (Air pollutants: CO₂, NH₃, Benzene, VOCs)  
- PM2.5 Sensor (Dust and fine particles)  
- DHT22 Sensor (Temperature & Humidity)  
- LCD / LED Indicators  
- Buzzer Module  
- Solar or Rechargeable Power Supply  

**Software & Cloud:**
- Arduino IDE for firmware  
- Firebase / ThingSpeak / InfluxDB for cloud storage  
- Grafana / React-based Dashboard for data visualization  
- TensorFlow Lite / Scikit-learn for AI prediction  
- MQTT or Wi-Fi protocol for data transmission  

---

## 🔬 Technical Approach
| Stage | Description |
|--------|-------------|
| **Research & Requirement Analysis** | Identify key parameters (CO₂, PM2.5, temperature, humidity) and select low-cost sensors meeting WHO & CPCB standards. |
| **Hardware Design** | Interface ESP32 with sensors, calibrate for accuracy, and test indoor air data collection. |
| **Software Development** | Develop Arduino firmware, connect to cloud database, and create a user-friendly dashboard. |
| **AI & Automation** | Implement ML-based air quality prediction and alert mechanisms (LED/buzzer/SMS). |
| **Integration & Testing** | Deploy multiple nodes, sync data to dashboard, test stability, accuracy, and alerts. |

---

## ⚙️ Feasibility & Viability
- 🔌 **Low Cost & Scalable:** Modular PCB design using affordable IoT components.  
- 🌐 **Reliable Networking:** Uses Wi-Fi mesh for multi-classroom connectivity.  
- ⚡ **Energy Efficient:** Operates on solar or rechargeable batteries.  
- 🔍 **Accurate Readings:** Auto-calibration and data filtering for precision.  
- 🧑‍🏫 **User Awareness:** Simple LED indicators and intuitive dashboards for staff and students.  

---

## 📈 Impact & Benefits

| Category | Benefits |
|-----------|-----------|
| **Health** | Reduces respiratory issues, prevents headaches, and improves overall well-being. |
| **Education** | Boosts student focus, attendance, and environmental awareness. |
| **Economic** | 60% cheaper than commercial systems, low maintenance, and energy-saving. |
| **Environment** | Supports sustainable practices and reduces indoor CO₂ buildup. |
| **School Management** | Enables data-driven ventilation and maintenance decisions. |

---

## 🌱 Alignment with UN Sustainable Development Goals (SDGs)
| Goal | Contribution |
|------|---------------|
| **3 – Good Health & Well-Being** | Ensures clean air, reducing respiratory risks. |
| **4 – Quality Education** | Improves classroom conditions and promotes awareness. |
| **7 – Affordable & Clean Energy** | Supports solar and low-power operation. |
| **11 – Sustainable Cities & Communities** | Contributes to smart school and smart city ecosystems. |
| **13 – Climate Action** | Encourages eco-conscious behavior and air quality improvement. |

---

## 🧠 Value Proposition
- **Health & Productivity:** Enhances focus and reduces absenteeism.  
- **Smart Decision-Making:** Enables proactive ventilation management.  
- **Sustainability:** Reduces energy waste and supports green initiatives.  
- **Scalability:** Easily deployable across schools and institutions.  
- **Educational Impact:** Builds awareness and encourages environmental responsibility.  

---

## 🧰 Future Enhancements
- Add **AI-powered prediction** for long-term air quality trends.  
- Integrate **voice/SMS alerts** for teachers and staff.  
- Implement **automated ventilation control systems**.  
- Expand dashboard for **district-wide monitoring**.  

---

**Category:** Hardware  
**Theme:** Smart Education  
**Hackathon:** Make-a-thon / Smart India Hackathon  

---

