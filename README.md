# 🧠 FPGA-Based Median Filter Design for Noise Reduction in Digital Images

### *VLSI System Design Project — Amrita Vishwa Vidyapeetham*

📚 **Course Code:** 19ECE341
👨‍💻 **Team ID:** AG17

**Team Members:**

* Dulam Santhosh (CB.EN.U4ECE21012)
* M. Lakshmi Vardhan (CB.EN.U4ECE21030)

---

## 📘 Overview

This project focuses on the **hardware implementation of a 3×3 Median Filter** using **Verilog HDL** for real-time image noise reduction on an **FPGA platform**.
The filter effectively removes **Salt & Pepper noise** while preserving edges — ideal for **medical imaging** and **image-processing applications**.

Unlike software-based filtering, FPGA implementation enables **parallel data handling**, resulting in **high-speed and low-latency performance**.

---

## 🎯 Objectives

1. 🧩 **Design Specification & Planning** – Define requirements, create architecture.
2. ⚙️ **Verilog Implementation** – Implement and optimize for speed and area.
3. 💾 **FPGA Synthesis & Testing** – Verify on Xilinx ISE and FPGA hardware.
4. 📊 **Performance Evaluation** – Analyze timing, power, and image quality.

---

## 🧱 System Architecture

### 🔹 Block Diagram / Flow

The architecture consists of:

* **Input RAM** → stores pixel data
* **Window (3×3)** → slides across image
* **Median Logic** → sorts and picks the middle value
* **Output RAM** → stores filtered pixels
* **Image Out** → denoised image result

---

## 🔍 Methodology

| Step | Process           | Description                        |
| ---- | ----------------- | ---------------------------------- |
| 1️⃣  | Input Acquisition | Load image pixels into RAM         |
| 2️⃣  | Window Selection  | Create 3×3 pixel matrix            |
| 3️⃣  | Median Logic      | Use comparator network for sorting |
| 4️⃣  | Output Storage    | Store median pixels in memory      |
| 5️⃣  | Display Output    | Render clean image                 |

---

## 🧮 Verilog Implementation

* **Modules used:** MedianFilter, Window3x3, Line Buffer, Comparator, and MUX.
* **Timing:** Controlled using counters and D-Flip-Flops.
* **Design verified** with simulation and testbench.

📁 Source Files:

* [`Verilog Code of Median Filter.txt`](Code/Verilog%20Code%20of%20Median%20Filter.txt)
* [`Textbench.txt`](Code/Textbench.txt)

---

## ⚙️ Simulation & Results

### 🔸 RTL Schematic

<p align="center">
  <img src="Images/SCHEMATIC.jpg" width="80%" alt="RTL Schematic">
</p>

---

### 🔸 Simulation Output

<p align="center">
  <img src="Images/SIMULATION_RESULTS.jpg" width="80%" alt="Simulation Results">
</p>

---

### 🔸 Implemented Design

<p align="center">
  <img src="Images/IMPLEMENTED_DESIGN.jpg" width="80%" alt="Implemented FPGA Design">
</p>

---

### 🔸 IO Planning

<p align="center">
  <img src="Images/IO_PLANNING.jpg" width="80%" alt="IO Planning Diagram">
</p>

---

### 🔸 Power Analysis

<p align="center">
  <img src="Images/POWER_ANALYSIS.jpg" width="80%" alt="Power Analysis Results">
</p>

---

## 📊 Observations and Inferences

| Parameter            | Observation              | Result        |
| -------------------- | ------------------------ | ------------- |
| Image Quality        | Noise completely removed | ✅ Clear edges |
| Processing Speed     | Real-time capable        | ✅ High-speed  |
| Resource Utilization | Minimal                  | ✅ Optimized   |
| Stability            | Consistent outputs       | ✅ Reliable    |

**Inference:**
The FPGA-based median filter successfully removes impulse noise with minimal distortion.
It proves effective for **real-time embedded image-processing applications**.

---

## 🧠 Advantages

✅ Preserves image edges
✅ Real-time operation
✅ Low power consumption (0.089 W)
✅ Compact FPGA resource usage

---

## 💻 Tools & Technologies

| Tool                    | Purpose                 |
| ----------------------- | ----------------------- |
| **Verilog HDL**         | Logic design            |
| **Xilinx ISE / Vivado** | Simulation & Synthesis  |
| **FPGA Board**          | Hardware implementation |
| **MATLAB (Optional)**   | Image preprocessing     |

---

## 📂 Folder Structure

```
FPGA-Median-Filter/
│
├── Images/
│   ├── SCHEMATIC.jpg
│   ├── SIMULATION_RESULTS.jpg
│   ├── IMPLEMENTED_DESIGN.jpg
│   ├── IO_PLANNING.jpg
│   ├── POWER_ANALYSIS.jpg
│
├── Code/
│   ├── Verilog Code of Median Filter.txt
│   └── Textbench.txt
│
├── Documents/
│   ├── REPORT.pdf
│   ├── FPGA_Based_Digital_Filters_Design_to_Remove_Noise_from_ECG_Signal.pdf
│
└── README.md
```

---

## 🧾 References

1. S. R. Ramesh, *FPGA-Based Digital Filters Design to Remove Noise from ECG Signal*, IEEE Symposium on Smart Electronic Systems, 2021.
2. Xilinx ISE Documentation — *Verilog HDL User Guide*.

---

## 👨‍💻 Contributors

**Team AG17** — Amrita School of Engineering, Coimbatore

* **Dulam Santhosh** (CB.EN.U4ECE21012)
* **M. Lakshmi Vardhan** (CB.EN.U4ECE21030)

📧 [santhosh.dulam45@gmail.com](mailto:santhosh.dulam45@gmail.com)
🔗 [LinkedIn Profile](https://linkedin.com/in/santhosh-dulam-94b8b9242)

---

## 🪪 License

This project is released under the **MIT License**.

