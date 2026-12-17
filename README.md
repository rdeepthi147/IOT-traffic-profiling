# IoT Device Profiling from Traffic Patterns

Can you tell what kind of IoT device is on a network by looking only at the **size and timing** of its packets? No IP addresses, ports, MQTT topics or message contents are used.

**Result: 0.70 macro F1 across four device types, on devices the model never saw. Always guessing the most common type gives 0.15.**

![Confusion matrix](confusion_matrix.png)

## Three problems found in the data

1. **Protocol prediction is too easy.** A three-line header rule with no learning gets 88.5% on TCP vs RTP vs MQTT. This project predicts device type instead.
2. **The same packet is captured many times.** Of 690,780 rows, 493,378 are TCP traffic with the MQTT broker. After removing capture copies, 77,218 real packets remain.
3. **A random split gives a false score.** Nearby windows from one device look alike. A random split scores 0.99, but unseen devices score 0.70. All main results here use unseen devices.

## Task 1: device type

2,271 windows of 10 seconds from 39 simulated devices: air quality (11), water (6), weather (5), other (17). Scores are 5-fold, split by device, averaged over 5 seeds.

| Model | Macro F1 | Accuracy |
|---|---|---|
| Most common class | 0.15 | 44% |
| Random forest | 0.65 | 73% |
| Logistic regression | 0.70 | 75% |
| **Extra trees** | **0.70** | **78%** |

Extra trees and logistic regression are effectively tied on F1.

**Weak spot:** in the run charted above, air quality, water and other devices are recognised 87-100% of the time, but weather devices only 20%. Their traffic looks like other sensors, and there are only 5 of them to learn from.

## Task 2: bytes sent in the next 10 seconds

| Method | R² (log scale) | Average error |
|---|---|---|
| Random forest | 0.89 | 1.6 KB |
| Ridge regression | 0.86 | 5.4 KB |
| **Same as last window** | **0.93** | **0.8 KB** |

The simple rule wins. These devices send data so regularly that machine learning does not help here, so the simple rule is the right choice.

## Run it

Download IoT-Zoo from [Zenodo](https://zenodo.org/records/19489364) and put the CSV next to the Python file. That page hosts an 8-hour capture. The results here use a 10-minute capture with the same 17 columns and 690,780 rows, so a different file will give different numbers.

```bash
pip install -r requirements.txt
python iot_traffic_profiling.py IoT-Zoo-Dataset.csv    # takes about 2 minutes
```

It prints the score tables and saves `metrics.json` and `confusion_matrix.png` in `results/`.

## Limits

- 39 devices and 10 minutes is a small sample. Weather and water have only 5 and 6 devices.
- The devices are simulated in containers, so real devices may behave differently.
- "Other" mixes many device kinds, such as elevators, hospital sensors and greenhouses.

## Reference

Quincozes, Kreutz and Quincozes, [IoT-Zoo: A Container-Based Framework for Heterogeneous IoT Device Profiles and Reproducible Traffic Capture](https://arxiv.org/pdf/2606.15653), 2026.
