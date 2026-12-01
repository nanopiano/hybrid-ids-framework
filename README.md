# AUTH_IDS

**Reproducible multi-model intrusion detection for IoMT authentication traffic — Ensemble + G-KDE + LSTM.**

> **Scope:** This repository implements and evaluates the Tier 2 detection layer of a two-tier IoMT authentication architecture. Tier 1 and quantum key-exchange components are not implemented here.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nanopiano/AUTH_IDS/blob/main/auth_ids.ipynb)

## Overview

AUTH_IDS compares three complementary detection approaches:

- **Hard-voting ensemble:** Random Forest, AdaBoost, and bagged decision trees for known attack classes.
- **G-KDE detector:** Gaussian Kernel Density Estimation fitted only on benign training traffic.
- **LSTM detector:** Temporal sequence modeling on the MQTT benign/attack subset.

The experimental fusion uses OR-logic: a flow is classified as an attack if any component predicts an attack. This favors attack detection at the cost of additional false positives.

## Repository Structure

```text
AUTH_IDS/
├── auth_ids.ipynb
├── README.md
├── LICENSE
└── Results/
    ├── model_comparison.csv
    ├── shap_summary.png
    └── final_comparison - final_comparison.pdf
```

## Reproduce the Experiment

### 1. Download the dataset

Use the public [CICIoMT2024 dataset](https://www.unb.ca/cic/datasets/iomt-dataset-2024.html).

Download the train/test `.pcap.csv` files for:

| Label | Source files |
|---|---|
| Benign | `Benign_train.pcap.csv`, `Benign_test.pcap.csv` |
| ARP spoofing | `ARP_Spoofing_train.pcap.csv`, `ARP_Spoofing_test.pcap.csv` |
| MQTT attack | `MQTT-DDoS-Connect_Flood_*`, `MQTT-DoS-Connect_Flood_*` |
| Reconnaissance | `Recon-Port_Scan_*`, `Recon-OS_Scan_*`, `Recon-VulScan_*` |
| SYN attack | `TCP_IP-DDoS-SYN1_train.pcap.csv`, `TCP_IP-DDoS-SYN_test.pcap.csv`, `TCP_IP-DoS-SYN1_train.pcap.csv`, `TCP_IP-DoS-SYN_test.pcap.csv` |

### 2. Run in Colab

1. Open the [notebook](https://colab.research.google.com/github/nanopiano/AUTH_IDS/blob/main/auth_ids.ipynb).
2. Upload or mount the dataset in Google Drive.
3. Set `base_path` to the directory containing the downloaded files.
4. Run all cells from top to bottom.

### 3. Run locally

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install numpy pandas matplotlib seaborn scikit-learn tensorflow shap jupyter
jupyter notebook auth_ids.ipynb
```

Change `base_path` in the notebook from the Colab Google Drive path to your local dataset directory.

Dataset files are not committed because the dataset is distributed separately and is too large for the repository.

## Methodology

### Data Preparation

- Preserves the original dataset train/test split.
- Assigns source files to `benign`, `spoofing`, `mqtt_auth_attack`, `recon`, or `syn_attack`.
- Converts numeric features to numeric values and replaces invalid values with zero.
- Fits `StandardScaler` only on training data.
- Excludes `label` and `source_file` from model inputs.

### Ensemble

Random Forest, AdaBoost, and bagged decision trees produce multiclass predictions. A majority vote produces the final class; AdaBoost acts as the tie-breaker.

### G-KDE

- Uses only benign training samples.
- Uses the ten features with the highest Random Forest importance.
- Selects the threshold from benign training data rather than the test set.
- Uses the 5th percentile of benign validation scores as the threshold.
- Flags records with KDE scores below the threshold as anomalies.

### LSTM

- Uses a ten-record sliding window over adjacent rows.
- Trains and evaluates on the MQTT benign/attack subset.

> The sequence order is based on adjacent filtered rows. The notebook does not use a verified flow or session timestamp, so the resulting sequences should not be assumed to represent true chronological sessions.

## Results

The committed comparison artifacts are:

- [`Results/model_comparison.csv`](Results/model_comparison.csv)
- [`Results/shap_summary.png`](Results/shap_summary.png)
- [`Results/final_comparison - final_comparison.pdf`](Results/final_comparison%20-%20final_comparison.pdf)

![SHAP feature summary](Results/shap_summary.png)

| Component | Evaluation Scope | Binary FPR | Binary FNR |
|---|---|---:|---:|
| Ensemble | Full test set | See `model_comparison.csv` | See `model_comparison.csv` |
| G-KDE | Full test set | ~0.0811 | ~0.7135 |
| LSTM | MQTT subset | ~0.0000 | ~0.0001 |
| OR-fusion | Full test set | See `model_comparison.csv` | See `model_comparison.csv` |

The G-KDE result is not a “zero-day” guarantee. It establishes detection against this dataset’s benign distribution only.

## Limitations

- The notebook reports 808,395 training records and 382,880 test records.
- LSTM metrics cover only the MQTT/benign subset.
- The current sequence construction may not represent real protocol sessions.
- ARP spoofing remains difficult for the current feature set.
- Strong aggregate metrics may reflect dataset structure and require additional leakage analysis.
- Cross-validation, confidence intervals, and repeated training runs are not yet reported.
- This is a research prototype, not a production intrusion-prevention system.

## Roadmap

- [ ] Prevent flow leakage between training and test data.
- [ ] Add verified session identifiers and timestamps.
- [ ] Improve ARP spoofing detection with packet-header features.
- [ ] Add dataset checksum verification and setup automation.
- [ ] Add unit tests for preprocessing and fusion.
- [ ] Benchmark inference on gateway-class hardware.
- [ ] Add adversarial robustness testing.

## Citation

```text
N. Ahmad, M. Ansari, A. AlYammahi, J. AlMekha, M. Fahmi,
“Two-Tier Authentication Security Architecture for IoMT-Based
Remote Patient Monitoring (RPM) Systems Using Machine Learning and
Quantum Key Distribution,”
Rochester Institute of Technology, Dubai, 2026.
```

Verify author names and publication details against the final accepted manuscript.

## License

Released under the [MIT License](LICENSE).shminarayana and Thilagam (2026)
