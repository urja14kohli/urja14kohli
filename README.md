# Urja Kohli

MS&E student at Stanford. I study how people move, build robots, and use applied AI where it helps.

**Currently:** motion tracking research in the [CHARM Lab](https://charm.stanford.edu) (Stanford Robotics Center), measuring upper-body motion while people put on and take off clothing, toward robot-assisted dressing.

[Projects page](https://urja14kohli.github.io/repo/) · [urjakohli.com](https://urjakohli.com) · [LinkedIn](https://linkedin.com/in/urja-kohli04) · urja@stanford.edu

---

## Research

**[Tracking the body while it gets dressed](https://github.com/urja14kohli/zipperbot)** · CHARM Lab, Stanford, 2026

Clothing hides the joints you want to track. I compared marker-based (OptiTrack) and video-based (OpenCap) capture, iterated on see-through garments, and used IMUs to fill the gaps the cameras miss. Wrist markers went from about 55% to 85% visible, and IMU-assisted gap filling had about 40% less error than interpolation.

`Python` `OptiTrack` `OpenCap` `Movella DOT IMUs` `OpenSim`

**[Voice-controlled, tendon-driven bionic hand](https://arxiv.org/abs/2608.25222)** · IGDTUW, 2025

Servo-driven tendons move each finger; spoken commands, classified with TF-IDF and a linear SVM (94% accuracy on 1,000+ commands), trigger open hand, fist, pinch and half flexion over Bluetooth.

`Arduino` `Embedded C` `Python` `scikit-learn`

**[Critical insights into leading conversational AI models](https://arxiv.org/abs/2510.22729)** · IGDTUW, 2025

A comparison of Gemini, DeepSeek, Claude, GPT and LLaMA on performance, ethics and bias mitigation, and usability.

## Projects

**[Pawnzi Scheme](https://devpost.com/software/pawnzi-scheme-starring-pawn-malone)** · Cal Hacks 13.0

A two-arm chess robot with a voice mode, so people who can no longer move pieces can play a real board. Two independent hand watchers and a foot pedal freeze the arms; tested in a MuJoCo digital twin. [Demo](https://youtu.be/0GeE9_3yfYk)

**[Doppelgänger](https://github.com/lmcfall13/doppelganger)** · Stanford CS 329M, 2026

A shared, typed graph of a codebase that a developer and a coding agent both read and edit; the agent proposes changes on the graph, through MCP tools, before a person approves them.

**[Meshery adapter](https://github.com/urja14kohli/meshery-demo-adapter)** and **[WasmEdge sentiment agent](https://github.com/urja14kohli/wasmedge-agent)**

Open-source learning projects: a Go and React adapter for the Meshery cloud-native manager, and a Rust sentiment engine running in WebAssembly.

**[PostWeekly](https://postweekly.app)**

A content planning tool that helps small brands decide what to post, used by 28 small businesses.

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
