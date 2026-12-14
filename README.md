## Hi, I'm Kiran Gowda T

I work on **making AI run fast on the hardware it actually ships on**: phones, embedded boards and field robots.

I came to this from robotics. I spent years building a rocker-bogie field robot, and getting its weed detector to run in real time on the robot is what pulled me into systems research.

📍 Bengaluru, India · B.E. (Honours) Electronics & Communication Engineering, VTU, 2026  
🌐 **Homepage:** [kirangowda-t.github.io](https://kirangowda-t.github.io)

---

### Research

**Accepted Is Not Accelerated: NNAPI and GPU Delegation on Four Mobile SoCs** — preprint, 2026  
[Paper (DOI)](https://doi.org/10.5281/zenodo.24816944) · [Data & code](https://github.com/kirangowda-t/nnapi-delegation-data)

Up to 312 TensorFlow Lite models measured on the CPU, NNAPI and GPU of four phones (MediaTek Dimensity, Samsung Exynos, Qualcomm Snapdragon, Google Tensor). A delegate "accepting" a model says little about whether it gets faster: of the models NNAPI accepted, 94% ran more than 10% faster than the CPU on the Dimensity phone, but only 10% did on the Exynos phone, even though its driver claimed nearly all of their operators. One script reproduces every number in the paper.

**AI laser-weeding agricultural robot** — OAIC 2026 (accepted, first author)  
An autonomous rocker-bogie robot that detects weeds with an onboard vision model and removes them with a laser.

<img src="https://kirangowda-t.github.io/img/robot_tilled.jpg" alt="Rocker-bogie robot on tilled soil" width="420">

**Split-node wearable vision-to-speech aid for visually impaired users** — IEEE ICEAMST 2026 (accepted, first author)  
Lightweight eyewear carries only a camera; a waist-worn Raspberry Pi with an Edge TPU runs detection and reads text only when needed. In a pilot with eight visually impaired volunteers it identified 498/500 banknotes and 490/500 objects.

**Portable vision-to-speech assistive system on Raspberry Pi** — ICGCP 2026 (published, first author)  
The CPU-only first version of the aid: a YOLOv11n TFLite detector on a Raspberry Pi 4B with offline speech output. Its 418 ms per frame is what pushed me towards dedicated accelerators.

**Edge TPU compiler partitioning (in progress)**  
Characterising how the Edge TPU compiler splits models between the accelerator and the CPU across 100+ architectures, and predicting the outcome without running the compiler.

---

### Experience & recognition

- **Project Intern, CMTI Bengaluru** (Central Manufacturing Technology Institute), May 2025 – May 2026
- **Pre-incubation agreement, AIC-RRU**, Nov 2024, for the agricultural robot
- **1st Prize**, TechnoTricks, IEEE National Symposium of Research Scholars, IIT Patna (2023)
- **3rd Prize**, National Conference on Robotics, CMTI + IISc (2023)

---

### Contact

✉️ tkirangowda15@gmail.com · 🆔 [ORCID 0009-0003-3360-226X](https://orcid.org/0009-0003-3360-226X)
