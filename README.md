# Urja Kohli

MS&E student at Stanford. Motion capture, robotics and applied AI: I build the system, then measure what it actually does.

**Currently:** upper-body motion tracking in the [CHARM Lab](https://charm.stanford.edu) (Stanford Robotics Center) for robot-assisted dressing.

[Projects page](https://urja14kohli.github.io/repo/) · [urjakohli.com](https://urjakohli.com) · [LinkedIn](https://linkedin.com/in/urja-kohli04) · urja@stanford.edu

---

## Research

**[Zipperbot](https://github.com/urja14kohli/zipperbot)** · CHARM Lab, Stanford, 2026

Python pipeline for upper-body kinematics during donning and doffing: 25-marker OptiTrack skeleton at 100 Hz, OpenCap comparison (arm angles 23–32° off), and 4 Movella DOT IMUs synced by cross-correlation and mounted via Kabsch. Tulle garments raised wrist-marker visibility from 55% to 85%; IMU-anchored gap filling cut error ~40% vs interpolation.

`Python` `OptiTrack` `OpenCap` `Movella DOT IMUs` `OpenSim`

**[Bionic Hand](https://arxiv.org/abs/2608.25222)** · Undergrad Thesis Project, 2025

3D-printed PLA hand with 5 MG996R servos driving nylon tendons over PWM. Voice commands go over HC-05 Bluetooth to an Arduino gesture map; a TF-IDF + linear SVM classifier (94% on 1,000 commands, 0.55 confidence gate) maps loose phrasing to gestures.

`Arduino` `Embedded C` `Python` `scikit-learn`

**[LLM Comparison](https://arxiv.org/abs/2510.22729)** · arXiv, 2025

Gemini, DeepSeek, Claude, GPT and LLaMA scored on performance, ethics and bias mitigation, and usability through a literature review and a prompt-based case study.

## Projects

**[Pawnzi Scheme](https://urja14kohli.github.io/repo/projects/pawnzi-scheme)** · Cal Hacks 13.0

Two-arm chess robot: 14 Python/Rust/TypeScript services on a ZeroMQ bus, a Rust engine (>90% wins vs Stockfish up to 2100 Elo), RealSense + MediaPipe hand watchers gating the arms, and a MuJoCo digital twin. Voice mode turns speech into exactly one legal move. [Demo](https://youtu.be/0GeE9_3yfYk)

**[Doppelgänger](https://github.com/lmcfall13/doppelganger)** · Stanford CS 329M, 2026

A typed code graph a developer and a coding agent both read and edit through MCP. Fixed 12/12 multi-location bugs vs 7/12 for Claude Code alone.

**[Meshery adapter](https://github.com/urja14kohli/meshery-demo-adapter)** and **[WasmEdge sentiment agent](https://github.com/urja14kohli/wasmedge-agent)**

A Go and React adapter for the Meshery cloud-native manager, and a Rust sentiment engine compiled to WebAssembly.

**[PostWeekly](https://postweekly.app)**

React + Hono app that turns a product catalogue into a week of Instagram posts: LLM captions with a Gemini → Azure OpenAI → Grok fallback chain, AI product photography, and Graph API publishing. Used by 28 small businesses.

## Publications

| Paper | Venue |
|---|---|
| **Development of a Voice-Controlled Tendon-Driven Bionic Hand**<br/><sub>**Urja Kohli**, Shagata Chanda, Kritika Gandhi, Charu Nigam, Aditi Surya Kamal, Pooja Bhati · 2025</sub> | ACME-2026 · [arXiv](https://doi.org/10.48550/arXiv.2608.25222) |
| **Systematic Review of Anthropomorphic 3D-Printed Bionic Hands**<br/><sub>**Urja Kohli**, Shagata Chanda, Charu Nigam, Kritika Gandhi, Aditi Surya Kamal, Pooja Bhati · 2026</sub> | ICAMDM 2025 · *Key Engineering Materials* · [Paper](https://www.scientific.net/KEM.1058.127) |
| **Critical Insights into Leading Conversational AI Models**<br/><sub>**Urja Kohli**, Aditi Singh, Arun Sharma · 2025</sub> | [arXiv:2510.22729](https://doi.org/10.48550/arXiv.2510.22729) |
| **Evaluation of Paddy-Pisciculture Hybrid Farming (PPHF) in the Yamuna Plains of India**<br/><sub>**Urja Kohli**, Pooja Bhati · 2025</sub> | [agriRxiv](https://doi.org/10.31220/agriRxiv.2025.00379) |
| **Student-Led Sustainability and Social Entrepreneurship in Higher Education: The Case of The Khajoor Co.**<br/><sub>**Urja Kohli**, Vanshika Kaushik · 2025</sub> | [EGRN Compendium 2025](https://www.enactusaustralia.org.au/impact/enactus-global-research-network/) |
| **Pattern Recognition: An Overview to Text, Image and Sound Processing**<br/><sub>**Urja Kohli**, Arun Sharma · 2024</sub> | International Conference on Advancing Software and Computing Technologies |

## Tools

**Research:** OptiTrack and Motive, OpenCap, OpenSim, IMUs, MuJoCo, signal processing

**Code:** Python, TypeScript, Rust, Go, C, SQL · NumPy, SciPy, pandas, scikit-learn · Next.js, React

**Workflow:** Git, Cursor, Claude Code
