# δ-ATP Dataset: Towards Fast and Reliable Aerial Traffic Patrol

This dataset accompanies the paper: **δ-ATP: Towards Fast and Reliable Aerial Traffic Patrol**  

---

## Overview

The δ-ATP dataset is designed for research in **aerial vehicle speed estimation** and **traffic patrol automation** using drones. It contains:

- High-resolution aerial videos (30 FPS, 4K)
- Ground truth speed captured by radar gun

This dataset enables benchmarking for tasks such as:

- Vehicle detection and tracking
- Speed estimation from overhead views
- Road scene understanding and surveillance

---

## Dataset Access

**Download the dataset here**: https://airlab.cs.purdue.edu/datasets

Also available at: [OneDrive](https://purdue0-my.sharepoint.com/:f:/g/personal/du286_purdue_edu/EnKtk8190XlPkiLPGf4IXroBb-qHDdYHapdgMZdQDdgk6g)

---

## Dataset Structure
```
delta-atp-radargun/
├── patrol_001/
│   ├── DJI_001.mp4
│   ├── radar_001.mp4
│   ├── fightstats_001.mp4
│   └── ...
├── patrol_002/
│   ├── DJI_002.mp4
│   ├── radar_002.mp4
│   ├── fightstats_001.mp4
│   └── ...
```

---
Note: some of videos does not have ground truth.

## Citation

If you use this dataset in your research, please cite:

```bibtex
@inproceedings{du2025ATP,
  title={𝛿-ATP: Towards Fast and Reliable Aerial Traffic Patrol},
  author={Du, Jiaxin and Peng, Chunyi},
  booktitle={Proceedings of the 11th Workshop on Micro Aerial Vehicle Networks, Systems, and Applications},
  year={2025}
}
```
