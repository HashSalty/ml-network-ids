# ML Network Intrusion Detection System

A machine-learning intrusion detection system trained on CIC-IDS2017, tested against **live attack traffic** generated in a home lab, and hardened after it failed in the real world.

The interesting part of this project isn't the accuracy number. It's what happened when a model that scored **99.86% on the benchmark dataset caught 0% of real attacks** on a different network, why that happened, and how I fixed it.

---

## TL;DR

| Stage | Result |
|---|---|
| Baseline on CIC-IDS2017 (held-out test) | 99.86% attack detection, 0.21% false-positive rate |
| Same model on my own lab traffic (~13k attack flows) | **0% of attacks detected** — every flow labeled benign |
| After retraining with lab traffic (held-out lab test) | **99.9% detection**, still 99.8% on the original dataset |
| Evasion — slow scan | 100% still caught (timing doesn't fool it) |
| Evasion — padded packets | ~7% slipped through (exploits reliance on packet size) |

---

## The story

1. **Built a detector.** Trained Random Forest / XGBoost classifiers on CIC-IDS2017 (~2.5M network flows, 6 attack categories). Cleaned the data, removed leakage-prone features (IP, timestamp, port), corrected the 83% benign class imbalance. Baseline looked excellent: 99.86% detection, 0.21% false positives.

2. **Tested it on real traffic.** Built an isolated lab (Kali Linux attacker → Ubuntu Server target running FTP/SSH/HTTP), generated real attacks (nmap, hydra, hping3), captured them with tcpdump, and converted them to flows with CICFlowMeter. The dataset-trained model caught **none** of them.

3. **Diagnosed why.** The model had learned artifacts of the dataset's capture environment, not attack behavior — a textbook case of **dataset shift**. Example: the TCP window size on a port scan was 29,200 in the dataset but 1,024 from my scanner, so the model had effectively memorized the attacker's machine rather than the attack. Packet-length features also differed because the two flow tools measure length differently.

4. **Fixed it.** Retrained on the dataset plus a slice of lab traffic, holding out the rest to test on. Detection on held-out lab traffic went from ~0% to 99.9%, with no regression on the original dataset (still 99.8%).

5. **Attacked my own model.** A slow scan failed to evade it (detection keys on per-flow structure, not timing). Padding attack packets partially worked — ~7% slipped through — exploiting the model's reliance on packet size.

6. **Deployed it live.** `detector.py` captures traffic in short batches, converts it to flows, and classifies them in real time, printing alerts as attacks happen.

---

## Repo layout

```
.
├── notebooks/
│   ├── 01_explore.ipynb     # load, clean, and label CIC-IDS2017
│   ├── 02_model.ipynb       # train + evaluate the baseline model
│   └── 03_lab.ipynb         # test on lab traffic, diagnose, retrain, evasion
├── detector.py              # real-time detector (capture → flows → classify → alert)
├── lab_log.md               # chronological build log / methodology notes
├── requirements.txt
└── README.md
```

> **Not included** (see `.gitignore`): the CIC-IDS2017 dataset, trained model files, raw `.pcap` captures, and the virtualenv — all too large for git and/or reproducible from the steps below.

---

## How to reproduce

**1. Environment**
```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

**2. Data**
Download the **MachineLearningCSV** version of CIC-IDS2017 from the Canadian Institute for Cybersecurity:
<https://www.unb.ca/cic/datasets/ids-2017.html>
Unzip it into `Data/`.

**3. Model**
Run `notebooks/01_explore.ipynb` then `02_model.ipynb` to clean the data and train the baseline.

**4. Lab (optional, to reproduce the failure + fix)**
Set up a Kali attacker and an Ubuntu target on an isolated virtual network, generate traffic, and capture it with `tcpdump`, then convert with `cicflowmeter`. `03_lab.ipynb` walks through testing, diagnosis, and retraining. `lab_log.md` has the full setup.

**5. Live detection**
With a trained model saved, run:
```bash
python detector.py
```
It captures traffic in ~4-second batches and prints alerts like:
```
[20:02:21] ⚠ ALERT  PortScan x896, DoS x12  from 192.168.64.2  (908 flows)
```

---

## Tools & techniques

**ML:** Python, scikit-learn (Random Forest), XGBoost, pandas, NumPy
**Data:** CIC-IDS2017, CICFlowMeter (flow feature extraction)
**Lab:** Kali Linux, Ubuntu Server, UTM virtualization, tcpdump
**Attacks:** nmap (port/version scans), hydra (brute force), hping3 (SYN flood), slowhttptest
**Concepts:** flow-based detection, class imbalance handling, data leakage, dataset shift, adversarial evasion

---

## Limitations & next steps

- **Same-session test data.** Lab train and test traffic came from the same capture sessions; a fully fair test would use attacks captured on a different day and setup.
- **Packet-size reliance.** The model leans on packet-size features, which the padding evasion exploited. Future work: features that are harder to manipulate.
- **Bot precision.** Bot traffic is designed to blend in, so it is still over-flagged.

This started as a course project (COSC 472, Network Security) and I'm continuing it as a personal project.

---

## Author

Hamid El Karim — B.S. Computer Science (Cybersecurity), Salisbury University
