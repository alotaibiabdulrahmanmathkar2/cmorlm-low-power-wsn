# CMORLM-WSN: Multi-Objective Motivated Reinforcement Learning for Joint Routing, MAC, and Duty Cycling in Low-Power Wireless Sensor Networks

This repository provides a preliminary implementation of the research framework presented in the paper:

**Multi-Objective Motivated Reinforcement Learning for Joint Routing, Medium Access Control, and Duty Cycling in Low-Power Wireless Sensor Networks**

## Overview

Low-power Wireless Sensor Networks (WSNs) operate under strict energy, latency, and reliability constraints. Traditional approaches usually optimize routing, medium access control (MAC), and duty cycling independently, which limits adaptability under dynamic network conditions. This repository presents a preliminary implementation of a **Constrained Multi-Objective Reinforcement Learning Model (CMORLM)** for joint cross-layer optimization in WSNs.

The proposed framework formulates the control problem as a constrained Markov Decision Process (CMDP) and jointly optimizes the following objectives:

- maximize **Packet Delivery Ratio (PDR)**
- minimize **End-to-End Latency (EEL)**
- minimize **Energy Consumption (EC)**

subject to hard constraints such as:

- residual energy thresholds
- buffer capacity limits
- Quality of Service (QoS) requirements

The model integrates multi-objective policy optimization, Lagrangian-based constraint handling, shared feature encoding, and factorized decision heads for routing, MAC control, and duty cycling. The framework is intended as a simple and extensible research baseline for future large-scale WSN experimentation.

---

## Key Features

- Joint optimization of routing, MAC scheduling, and duty cycling
- Multi-objective reinforcement learning formulation
- Constrained learning using Lagrangian optimization
- Shared encoder with separate policy heads
- Extensible design for dynamic traffic, node failures, and mobile sinks
- Lightweight and simple repository structure for academic reproducibility

---

## Repository Structure

```text
cmorlm-wsn/
├── README.md
├── LICENSE
├── requirements.txt
├── .gitignore
├── configs/
│   └── default.yaml
├── src/
│   ├── env.py
│   ├── model.py
│   ├── train.py
│   ├── evaluate.py
│   └── utils.py
├── data/
│   └── README.md
├── results/
│   └── .gitkeep
└── docs/
    └── architecture.png
