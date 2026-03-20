# Gshare Branch Predictor (Verilog)

## 📌 Overview

This project implements a **Gshare Branch Predictor** in Verilog simulated in **Xilinx Vivado**.
It uses a **Global History Register (GHR)** and a **Branch History Table (BHT)** with 2-bit saturating counters to predict branch outcomes.

---

## 🧠 Concept

- **Indexing:** `PC ⊕ GHR`
- **Prediction:** MSB of 2-bit counter
- **Update:** Based on actual branch outcome
- **GHR:** Shift register storing recent branch history

---

## 📁 Project Contents

- Verilog source code
- Testbench
- Vivado project files
- Simulation waveforms
- Synthesized design reports
- I/O planning screenshots
- Implementation results

---

---

## 📊 Results

### 🔹 Simulation Waveform

![waveform](waveform.png)

### 🔹 Synthesized Design

![synthesis](synthesised.png)

### 🔹 I/O Planning

![io_planning](ioplanning.png)

---

## 🚀 How to Run

1. Open the project in Vivado
2. Run Simulation
3. Run Synthesis
4. Run Implementation
5. View waveforms and reports

---

## 📌 Key Features

- 8-bit Global History Register
- 256-entry Branch History Table
- 2-bit saturating counters
- XOR-based indexing (Gshare)

---

## 👨‍💻 Author

Akshaya S
