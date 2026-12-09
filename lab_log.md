# ML IDS Project — Lab Log

## Nov 17 — Data + baseline model
- Dataset: CIC-IDS2017 MachineLearningCSV, all 8 days
- Cleaning: dropped inf/NaN rows and duplicates (~12% of Wednesday was duplicates; DoS Hulk lost 25%) -> 2,497,980 flows
- Grouped labels: Benign, DoS, PortScan, BruteForce, WebAttack, Bot. Dropped Infiltration (36) and Heartbleed (11), too few to learn -> 2,497,933 flows
- Split 80/20 stratified. Downsampled Benign to 300k in TRAINING only; test kept real 83% benign mix
- Dropped Destination Port (shortcut risk: "port 80 = DoS")
- Random Forest, 100 trees, class_weight=balanced. Trained in 17s
- Results: accuracy 99.8% (inflated by imbalance), macro precision 0.916 / recall 0.986
  - Detection rate 99.86% (123 of 85,136 attacks missed)
  - False positive rate 0.21% (877 of 414,451 benign flagged)
  - Weak spot: Bot precision 0.595, all 253 false Bots were really Benign
- Top features: Init_Win_bytes_backward, packet length stats. Concern: window size may fingerprint attacker machines

## Nov 17 — Lab networking
- Kali (Apple Virtualization) + Metasploitable (QEMU) landed on different subnets, couldn't reach each other
- Replaced Metasploitable with Ubuntu Server ARM on Apple Virtualization
- Moved VMs from bridged (home network) to Shared Network (isolated)
- Apple's virtual network isolates VMs from each other -> fixed with host routes through the Mac gateway
- Note: subnet/IPs shift on reboot, re-check `ip a` + re-add routes every session

## Nov 30 — Targets + first lab test
- Ubuntu targets: vsftpd (21), OpenSSH (22), Apache (80); weak test account testuser
- Capture on the target (enp0s1), not the Mac bridge, because routed traffic crosses the bridge twice (double counting)
- Python CICFlowMeter 0.5.0: single-file mode (-f) crashes from an argument-order bug -> used directory mode (-d)
- Mismatches fixed: column names renamed; timing in seconds vs dataset microseconds (x1,000,000)
- Test: nmap -sS -> 2,011 packets -> 1,002 flows -> model labeled 100% Benign (missed entire scan)
- Cause (median comparison, dataset scan vs lab scan):
  - Init_Win_bytes_forward 29,200 vs 1,024 -> model learned attacker tool/OS fingerprint
  - Packet Length Mean 2.4 vs 56.7 -> Java tool measures payload, Python tool includes headers
- Plan: capture labeled lab traffic and retrain (dataset + lab)

## Nov 30 — Lab captures + retrain
- 6 captures: benign (123 flows), nmap -sS (1002), nmap -sT (1002), hydra SSH brute (61 after 301-pw list), hping3 SYN flood (10363), slowloris (508)
- Notes: tcpdump must run DURING attack; OpenSSH dropped hydra at -t 4, used -t 1; hydra 9-pw list made only 3 flows, 301-pw list gave 61
- BEFORE (dataset-only model on all 13,059 lab flows): caught 0 attacks — everything labeled Benign. Confirms dataset shift / fingerprint failure
- Fix: split lab 60/40, retrain on dataset + 60% lab (replicated 20x for weight), test on held-out 40%
- AFTER retrain, held-out lab: accuracy 0.9% -> 99.9%; macro F1 0.005 -> 0.989. All attack types detected
- Caveat: lab train/test from same capture sessions; fair test = attacks captured on a separate day (future work)
- Saved rf_model_v2.joblib
- rf2 on 200k dataset sample: accuracy 99.8%, macro F1 0.956 (vs 0.916 before) -> no regression, strictly better

## Nov 30 — Evasion
- Slow scan (nmap -T1 --scan-delay 1s): 100/100 still caught. Detection uses per-flow structure, not timing
- Padded scan (nmap --data-length 1200): PortScan recall 100% -> 69%; 25% misclassified as DoS, 7% evaded as Benign
- Cause: model over-relies on packet-size features (matches feature-importance chart)
- Future work: retrain with padded samples / add size-independent features

## Dec 1 — Live detector working
- detector.py: micro-batches (4s tcpdump on Ubuntu via SSH) -> CICFlowMeter -> rf2 -> live alerts
- Gotchas fixed: sudo needs `timeout sudo tcpdump` not `sudo timeout tcpdump` (NOPASSWD matches tcpdump); must run in venv (sklearn 1.9.1 + cicflowmeter), not conda base
- Live nmap scan detected in real time, mostly PortScan (some DoS misclassification, consistent with evasion finding)