# 📡 FPGA-Based Ultrasonic Obstacle Avoidance System  
### Real-Time Distance Measurement • 7-Segment Display • ESP32 Wireless Dashboard  
*(Using Verilog on Basys-3 FPGA)*

---

## 🚀 Project Overview  
This project implements an **FPGA-based ultrasonic distance measurement and obstacle alert system** using Verilog.  

It features:  
- HC-SR04 ultrasonic sensor interface  
- FSM-based distance measurement (0–49 cm, ±1 cm accuracy)  
- Two-digit multiplexed 7-segment display  
- UART streaming to ESP32  
- WiFi-enabled browser dashboard with live updates and proximity alerts  

Full documentation is included in the project report.

---

## 🧩 System Features  

### ✔️ Ultrasonic Distance Measurement  
- Generates 10 µs trigger pulse  
- Measures echo pulse width in hardware  
- Converts duration → BCD distance  
- 7-segment display output  
- Timeout handling for out-of-range objects  

### ✔️ Wireless Dashboard via ESP32  
- Receives distance using UART @ 115200 baud  
- Hosts local web page with auto-refresh  
- Displays real-time distance  
- Visual alert when distance < 10 cm  

### ✔️ Hardware  
- Basys-3 FPGA  
- HC-SR04 Ultrasonic Sensor  
- Digilent Pmod ESP32  
- USB-TTL Converter  
- 100 MHz Onboard Clock  

---


---

## 🛠️ How It Works  

### **1️⃣ FSM Flow**  
1. IDLE  
2. Trigger pulse generation  
3. Wait for echo rising edge  
4. Measure echo pulse width  
5. Convert width → distance  
6. Update display  
7. Send distance to ESP32 (only when changed)  
8. 25 ms cooldown  

---

## 🔢 Output Behavior  
The ultrasonic sensor reports **round-trip time**, so FPGA BCD value is **2 × actual distance**.  
ESP32 dashboard divides by 2 to show correct value.

| Actual Distance | FPGA Value | ESP32 Display |
|----------------|------------|---------------|
| 49 cm | 99 | 49 cm |
| 2 cm | 4 | 2 cm |

---

## 📊 Resource & Power Use  
Minimal FPGA resource usage:  
- LUT: ~1.13%  
- FF: ~0.49%  
- IO: ~22%  
- Power: ~0.086 W  

---

## 🔧 Important Pin Mapping (Basys3.xdc)  
| Signal | Pin |
|--------|------|
| clk | W5 |
| reset | U18 |
| trig | K17 |
| echo | N17 |
| uart_tx | A16 |
| seg[0–6] | W7 → U7 |
| an[0–3] | U2, U4, V4, W4 |

---

## 🌐 ESP32 Web Dashboard  
Live webpage features:  
- Auto refresh every 250 ms  
- Distance display  
- Red alert indicator when object < 10 cm  

---

## ▶️ Getting Started  

### FPGA  
1. Open Vivado → Create project  
2. Add `.v` files & `Basys3.xdc`  
3. Synthesize & Generate bitstream  
4. Program Basys-3 board  

### ESP32  
1. Open Arduino IDE  
2. Upload provided WiFi + UART code  
3. View IP in Serial Monitor  
4. Open browser → enter ESP32 IP  

---

## 🏁 Conclusion  
This project demonstrates a complete **real-time FPGA sensing + wireless IoT system**, integrating Verilog hardware design, UART communication, embedded WiFi, and web visualization.

---

