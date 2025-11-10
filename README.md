## 🧠 “FPGA-Based Median Filter Design for Noise Reduction in Digital Images”

Here’s your **GitHub-ready README.md** — formatted beautifully, including your uploaded files (`schematic`, `simulation results`, `IO planning`, `power analysis`, and `implemented design`).

---

```markdown
# 🧠 FPGA-Based Median Filter Design for Noise Reduction in Digital Images  

### *VLSI System Design Project — AMRITA VISHWA VIDYAPEETHAM*  
📚 Course Code: 19ECE341  
👨‍💻 **Team ID:** AG17  
👥 **Team Members:**  
- D. Santhosh (CB.EN.U4ECE21012)  
- M. Lakshmi Vardhan (CB.EN.U4ECE21030)  

---

## 📘 Overview  
This project focuses on the **hardware implementation of a 3×3 Median Filter** using **Verilog HDL** for real-time image noise reduction on an **FPGA platform**.  
The median filter efficiently removes **Salt & Pepper Noise** while preserving edge details — making it ideal for medical and image-processing applications.  

Unlike traditional software filters, the FPGA implementation offers **parallel processing**, achieving **high speed and low latency**.  

---

## 🎯 Objectives  
1. 🧩 **Design Specification & Planning**  
   - Define project scope and performance requirements.  
   - Plan design milestones for implementation and testing.  

2. ⚙️ **Verilog Implementation**  
   - Implement the median filter algorithm in Verilog HDL.  
   - Optimize for speed and resource utilization.  

3. 💾 **FPGA Synthesis & Hardware Testing**  
   - Synthesize the design on Xilinx FPGA.  
   - Verify performance via simulation and real hardware testing.  

4. 📊 **Performance Evaluation**  
   - Analyze speed, utilization, and image quality improvement.  

---

## 🧱 System Architecture

### 🔹 Block Diagram / Flow
The architecture includes five major blocks:

1. **Input RAM:** Stores input pixel data (N×N×8).  
2. **Window Operation (3×3):** Slides over image pixels to form comparison windows.  
3. **Median Computation:** Sorts pixel values and selects the middle value as the median.  
4. **Output RAM:** Stores filtered pixels after processing.  
5. **Image Out:** Final denoised image output.  

---

## 🔍 Methodology

| Step | Process | Description |
|------|----------|-------------|
| 1️⃣ | Input Acquisition | Image pixel data stored in on-chip RAM |
| 2️⃣ | Window Selection | 3×3 pixel window scanned across image |
| 3️⃣ | Median Logic | Compare-and-swap sorting algorithm |
| 4️⃣ | Output Storage | Median pixel written into output RAM |
| 5️⃣ | Display Output | Filtered image displayed or stored |

---

## 🧮 Verilog Implementation
The design uses modular Verilog blocks for:
- **MedianFilter (Top-level module)**  
- **Window3x3 (sliding window generation)**  
- **Line buffers (RAM-based storage)**  
- **Comparators & MUX modules** for sorting  
- **D flip-flops & counters** for timing and synchronization  

📁 Refer to:
- [`Verilog Code of Median Filter.txt`](Verilog%20Code%20of%20Median%20Filter.txt)  
- [`Textbench.txt`](Textbench.txt) for simulation testbench

---

## ⚙️ Simulation & Results  

### 🔸 RTL Schematic  
<p align="center">
  <img src="Images/SCHEMATIC.jpg" alt="RTL Schematic" width="80%">
</p>

---

### 🔸 Simulation Output  
<p align="center">
  <img src="Images/SIMULATION_RESULTS.jpg" alt="Simulation Results" width="80%">
</p>

---

### 🔸 Implemented Design (FPGA)  
<p align="center">
  <img src="Images/IMPLEMENTED_DESIGN.jpg" alt="FPGA Implementation" width="80%">
</p>

---

### 🔸 IO Planning  
<p align="center">
  <img src="Images/IO_PLANNING.jpg" alt="IO Planning" width="80%">
</p>

---

### 🔸 Power Analysis  
<p align="center">
  <img src="Images/POWER_ANALYSIS.jpg" alt="Power Analysis" width="80%">
</p>

---

## 📊 Observations and Inferences  

| Parameter | Observation | Result |
|------------|--------------|--------|
| Image Quality | Noise successfully removed | ✅ Clearer edges |
| Processing Speed | Real-time capable | ✅ Efficient |
| Resource Utilization | Within FPGA limits | ✅ Optimized |
| Consistency | Stable across test images | ✅ Reliable |

**Inference:**  
- Median filter effectively removes impulse noise.  
- Fast operation proves feasibility for **real-time embedded image processing**.  
- Design is scalable for higher resolutions.

---

## 🧠 Advantages
- Preserves image edges unlike linear filters.  
- FPGA offers parallel data handling for faster processing.  
- High reliability and low power usage.  

---

## 💻 Tools & Technologies  
| Tool | Purpose |
|------|----------|
| **Xilinx ISE / Vivado** | Design synthesis & implementation |
| **Verilog HDL** | Hardware description |
| **FPGA Board** | Hardware testing |
| **MATLAB / Python (Optional)** | Image preprocessing |


---

## 🧾 References  
1. S. R. Ramesh, *FPGA Based Digital Filters Design to Remove Noise from ECG Signal*, IEEE Symposium on Smart Electronic Systems, 2021.  
2. Xilinx ISE Documentation, *Verilog HDL User Guide*.  

---

## 👨‍💻 Contributors  
**Team AG17** — Amrita School of Engineering, Coimbatore  
- D. Santhosh (CB.EN.U4ECE21012)  
- M. Lakshmi Vardhan (CB.EN.U4ECE21030)

📧 [santhosh.dulam45@gmail.com](mailto:santhosh.dulam45@gmail.com)  
🔗 [LinkedIn Profile](https://linkedin.com/in/santhosh-dulam-94b8b9242)

---

## 🪪 License  
This project is open-source under the **MIT License**.

