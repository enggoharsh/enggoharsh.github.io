# Harsh Mishra — Portfolio Website

> **Silicon to 6G Intelligence** — Bridging synthesizable RTL processor design, FPGA hardware validation, and machine learning for 6G wireless communications and radar signal processing.

[![Live Site](https://img.shields.io/badge/Live%20Site-enggoharsh.github.io-0ab4ff?style=flat-square&logo=github)](https://enggoharsh.github.io)
[![License](https://img.shields.io/badge/License-Apache%202.0-00e5ff?style=flat-square)](LICENSE)
[![HTML](https://img.shields.io/badge/Built%20With-HTML%20%2F%20CSS%20%2F%20JS-00d4aa?style=flat-square)](index.html)

---

## Overview

Personal portfolio website for **Harsh Mishra** — Final-year B.Tech. Electronics & Communication Engineering undergraduate at **SMVDU Katra** (`CGPA: 8.60 / 10`), **GATE ECE 2026** qualifier, **RTL & FPGA Engineer**, and **6G / mmWave ML & Radar Signal Processing Researcher**. Built as a single, zero-dependency HTML file (`index.html`) with a dark futuristic aesthetic inspired by PCB traces, silicon datapaths, and phased-array beam patterns.

No frameworks. No build step. No Node.js runtime needed. Just open `index.html` and it works.

---

## Live Demo

```
https://enggoharsh.github.io
```

---

## Sections

| # | Section | What's Inside |
|---|---------|---------------|
| 01 | **Hero** | Animated PCB/wireless node canvas, floating RISC-V/RF token stream, scroll-progress bar, scroll-spy nav, mobile menu, and academic/research telemetry strip |
| 02 | **About & Timeline** | 9-node timeline (`JUL 2023 – DEC 2026`), KPI cards (`8.60` CGPA, `87.5%` 6G overhead saved, `88.28%` radar accuracy, `125 MHz` RV32I clock), and education strip (B.Tech., Class XII, Class X) |
| 03 | **Skills** | Five technical cards: `Core Programming`, `Machine Learning & Signals`, `Beamforming & Channels`, `Hardware & RTL Design`, and `EDA & Platforms` |
| 04 | **Projects** | Category filter pills (`ALL (5)`, `6G WIRELESS & AI (2)`, `RTL & FPGA SILICON (3)`) and five hardware/AI projects with live interactive visualizers |
| 05 | **Experience** | Dual internship cards (**NIT Patna** & **NIELIT / SoCTeamup eChipHub 2026**) paired with a tabbed terminal (`nit-patna-research.log`, `nielit-echiphub-2026.log`) |
| 06 | **Achievements** | Five credential cards: `GATE ECE 2026 Qualified`, `NPTEL Elite + Silver (88%)`, `NIELIT eChipHub 2026`, `NIT Patna Research Intern`, and `2× Vice-Chancellor Awards` |
| 07 | **Leadership** | **VLSI Lead @ Tarang Club — VLSI Chapter, SMVDU** (`Jul 2025 – Present`) — team metrics (`6` core members, `20+` workshops, `10–30+` attendees/session) & `W01–W06+` curriculum |
| 08 | **Contact** | Formspree-powered contact form (`enggoharsh@gmail.com`), LinkedIn, GitHub, and phone links |

---

## Featured Projects

### 1. ML-Assisted Initial Access & Beam Selection for mmWave Networks — Flagship 6G / ML (`Dec 2026`)
- Built a `64`-element Uniform Linear Array (`ULA`) wireless simulator across `LOS`, `NLOS`, and `3GPP UMi`-inspired mixed multipath channels (`15,000` train / `2,000` val / `6,000` unseen test samples)
- Trained Random Forest (`Scikit-learn`) and `PyTorch MLP` predictors on noisy phase-aligned `8`-beam wide-probe measurements and coarse UE context
- Reduced beam-training pilot overhead by **87.50%** (Top-1, `8` pilots) and **82.81%** (Top-3 refinement, `11` pilots vs. `64` exhaustive)
- Achieved **91.45%** LOS accuracy at `10 dB` (RF Top-3), **4.503 bps/Hz** effective spectral efficiency at `0 dB` LOS, and **0.005 ms** PyTorch MLP inference
- Includes an **interactive ULA Beam & Benchmark Explorer** (`LOS` / `MIXED 3GPP` / `NLOS` regime pills, UE azimuth slider, and pre-BF SNR slider backed by measured CSV metrics in `MMWAVE_DATA`)
- Repository: [github.com/enggoharsh/mmwave_ml_beam_selection](https://github.com/enggoharsh/mmwave_ml_beam_selection)

### 2. 32-bit RISC-V Processor (RV32I ISA) — Flagship Silicon
- Single-cycle RV32I processor in synthesizable Verilog HDL supporting all `37` instructions across `R/I/S/B/U/J`-type formats
- Deployed on **PYNQ-Z2 FPGA** @ **125 MHz**
- Resource utilization: `2,415` LUTs (`4.54%`), `1,085` FFs (`1.02%`), `4` BRAMs, `0 DSPs`
- Interactive **clickable SVG datapath inspector** (`PC`, `IMEM`, `Control Unit`, `Reg File`, `ALU`, `DMEM`) with animated instruction/data flow
- Repository: [github.com/enggoharsh/SMVDU-AHO-RISCV-](https://github.com/enggoharsh/SMVDU-AHO-RISCV-)

### 3. FMCW Radar Human Activity Recognition — NIT Patna Research (`May–Jul 2025`)
- End-to-end pipeline: `FMCW Radar → CWT Scalogram → GoogLeNet / AlexNet → SVM / KNN / CNN`
- `1,800` radar samples across `6` activity classes (`70/15/15` split); benchmarked `5` TensorFlow/Keras pipelines
- Peak validation accuracy: **88.28%**
- Tools: TensorFlow, Keras, CWT, OpenCV

### 4. SAP-2 Based 8-bit CPU
- Complete RTL datapath and control unit in synthesizable Verilog HDL (`Fetch → Decode → Execute`)
- Verified via directed simulation testbenches and hardware validation on **PYNQ-Z2 FPGA**
- Repository: [github.com/enggoharsh/cpu_8bit](https://github.com/enggoharsh/cpu_8bit)

### 5. UART Serial Communication System
- FSM-based UART transceiver (`Tx/Rx` + baud-rate generator) at `9,600` baud with `16×` oversampling, parity checking, and configurable stop bits
- Validated across frame configurations via AMD Vivado simulation testbenches
- Includes an **interactive 8E1 UART Frame Visualizer** — type any character (default `'H'`) to inspect start, LSB-first data (`D0–D7`), even parity, and stop bits
- Repository: [github.com/enggoharsh](https://github.com/enggoharsh)

---

## Experience & Credentials

- **Research Intern — NIT Patna** (`May 2025 – Jul 2025`, Mentor: Prof. Vineet Singh): Built the CWT + CNN FMCW radar Human Activity Recognition pipeline (`88.28%` peak validation accuracy).
- **Intern — eChipHub Programme 2026** (`Jun 2026 – Jul 2026`, NIELIT & SoCTeamup Semiconductors): Completed an 8-week MeitY-sponsored semiconductor EdTech internship (`Certificate No.: NIELIT/127/4700`).
- **GATE ECE 2026 Qualified** (IIT Guwahati) & **NPTEL Elite + Silver (88%)** in Signals & Systems.

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Markup | HTML5, semantic sections, inline SVG datapath & polar beam visualizers |
| Styling | CSS3, CSS custom properties, `clamp()`, `clip-path`, responsive grid layout |
| Interaction | Canvas API particle network, SVG `animateMotion`, IntersectionObserver, category filtering, live ULA & UART visualizers |
| Fonts | JetBrains Mono, Syne, Space Grotesk (Google Fonts) |
| Contact Form | Formspree (`https://formspree.io/f/xeewopqw`) |
| Hosting | GitHub Pages |
| Dependencies | **Zero** — no npm, no bundler, no framework |

---

## Getting Started

### Run Locally

```bash
# Clone the repo
git clone https://github.com/enggoharsh/enggoharsh.github.io.git

# Open directly in browser — no server or build step needed
open index.html
# or on Windows:
start index.html
```

### Deploy to GitHub Pages

```bash
# 1. Initialize or update your enggoharsh.github.io repository
git add index.html README.md
git commit -m "feat: update portfolio with 6G mmWave ML research and 2026 milestones"
git branch -M main
git push -u origin main

# 2. GitHub → Settings → Pages → Source: main branch
# 3. Live at https://enggoharsh.github.io in ~2 minutes
```

---

## Contact Form Setup (Formspree)

The contact form in `index.html` is already wired to `https://formspree.io/f/xeewopqw`. If you fork or clone this template for another inbox:

1. Register at [formspree.io](https://formspree.io/register) and click **+ New Form**.
2. Copy your form endpoint ID (for example `xpwzqdkr`).
3. Update the `action` attribute on `#contactForm` in `index.html`:

```html
action="https://formspree.io/f/YOUR_FORM_ID"
```

---

## Customization

All data lives directly inside `index.html`:

| What to change | Where to find it |
|---------------|-----------------|
| Name, headline, tagline & telemetry | `#hero` section |
| Timeline events, KPI cards & education | `#about` → `.timeline`, `.about-stats`, `.edu-strip` |
| Skill categories & tags | `#skills` → `.skill-tags` |
| Project cards & category filters | `#projects` (`data-cat="wireless"` / `data-cat="rtl"`) |
| Live mmWave benchmark data | JS `MMWAVE_DATA` object (`updateMmwaveWidget()`) |
| Experience cards & dual terminal logs | `#experience` cards + JS `TERM_LOGS` (`nitp` / `nielit`) |
| Achievement cards | `#achievements` → `.ach-card` |
| Leadership metrics & workshops | `#leadership` → `.leadership-metrics`, `.workshop-list` |
| Contact links & form endpoint | `#contact` → `.contact-info`, `#contactForm` |
| Color scheme | `:root` CSS variables at top of `<style>` |

### Color Variables

```css
--black:   #020408   /* primary background */
--deep:    #050c14   /* alternate section background */
--surface: #0a1628   /* inset panel background */
--card:    #0d1f35   /* card background */
--blue:    #0ab4ff   /* primary accent */
--cyan:    #00e5ff   /* highlight accent */
--teal:    #00d4aa   /* 6G ML / verified badge accent */
```

---

## Project Structure

```
enggoharsh.github.io/
├── index.html      ← entire single-file portfolio website
└── README.md       ← project documentation
```

---

## Contact

| Platform | Link |
|---------|------|
| Email | [enggoharsh@gmail.com](mailto:enggoharsh@gmail.com) |
| GitHub | [github.com/enggoharsh](https://github.com/enggoharsh) |
| LinkedIn | [linkedin.com/in/harshrajeshmishra](https://linkedin.com/in/harshrajeshmishra) |
| Phone | +91-889-923-4364 |

---

## License

Apache License, Version 2.0 (January 2004).

---

*Built with Verilog, Signal Processing, and 6G ML.*
