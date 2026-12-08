# Hi, I'm Hong-Zhou Tseng (曾弘舟)

M.S. student in Computer Science at **National Chengchi University (NCCU)**, graduating June 2027.
I work in the Applied Cryptography Lab, and I like turning AI models into tools people actually use.

- **Research:** Public-key Authenticated Encryption with Keyword Search (PAEKS): searching encrypted data while resisting inside keyword guessing attacks
- **Interests:** applied AI, computer vision, ML engineering, post-quantum cryptography
- **Looking for:** R&D Substitute Service (RDSS) 2027 roles in AI / software engineering

## Projects

### NCCU ACVP Server: ML-KEM (FIPS 203) validation
[William901105/NCCU-ACVP-Server](https://github.com/William901105/NCCU-ACVP-Server) · Python, FastAPI, NIST ACVP, kyber-py · Jul–Aug 2026

A NIST ACVP cryptographic algorithm validation system. **My part:** FIPS 203 (ML-KEM) support.
- Built the ML-KEM implementation-under-test harness for keyGen and encapDecap: **240/240** outputs match the NIST FIPS 203 expected values
- Added FIPS203-tr1 revision support (seed and expanded private-key formats) across schemas, validators and the frontend
- Traced a two-layer defect in NIST's own `decapsulationKeyCheck`; with it excluded, NIST GenVal end-to-end runs pass **55/55**
- Wrote the ML-KEM IUT end-to-end testing runbook

### Protest Forecasting with GDELT
[1142-NCCU-DataScience/finalproject-group-2](https://github.com/1142-NCCU-DataScience/finalproject-group-2) · Python, XGBoost, scikit-learn, pandas · Apr–Jun 2026

6-person Data Science course project: can GDELT news tone and conflict intensity predict protests in 5 countries? **My part:** model tuning and the ML pipeline.
- Time-based train/test split and hyperparameter search to avoid leakage: XGBoost directional accuracy **37.2% → 42.5%**
- Added autoregressive features and winsorization; scripted the full pipeline across 4 target configurations
- Co-authored the ML report (the team's Tweedie model reached the lowest RMSE, 17% below a naive baseline)

### Smart Posture Assistant
[hhhylaiii/HCI_Final_Project](https://github.com/hhhylaiii/HCI_Final_Project) · Python, OpenCV, MediaPipe, pyttsx3, matplotlib · Oct–Dec 2025

3-person Human-Computer Interaction project: real-time webcam posture scoring with voice alerts and a Pomodoro timer. **My part:**
- Privacy mode that blurs the background with MediaPipe segmentation masks
- Non-blocking voice reminders with pyttsx3
- A matplotlib report of posture scores over time

## Skills

- **Languages:** Python, C, Java
- **AI / Data:** OpenCV, MediaPipe, XGBoost, scikit-learn, pandas
- **Tools:** Git, Docker, Linux, FastAPI
- **Cryptography:** searchable encryption (PEKS, PAEKS), ML-KEM (FIPS 203)

## Contact

jasontseng0921@gmail.com
