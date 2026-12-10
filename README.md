# A Human-in-the-Loop Ultrasound Guidance System for Needle Puncture via Adaptive Motion Stabilization

**IEEE ROBIO 2026** · Tengchong, China

[Yanhong Wu](mailto:yanhongwu@cuhk.edu.hk)<sup>1</sup>, Ruoyu Xu<sup>2</sup>, Wenhao Yang<sup>1</sup>, Zihan Men<sup>3</sup>, Zixing Jiang<sup>1</sup>, [Zheng Li](mailto:lizheng@cuhk.edu.hk)<sup>1,2,\*</sup>

<sup>1</sup> Department of Surgery, The Chinese University of Hong Kong
<sup>2</sup> Multi-Scale Medical Robotics Center, The Chinese University of Hong Kong
<sup>3</sup> Li Ka Shing Faculty of Medicine, The University of Hong Kong
<sup>\*</sup> Corresponding author

**Project page:** https://medicalwu.github.io/2026-ROBIO-Needle-Guidance/

---

## Overview

Freehand in-plane ultrasound-guided puncture asks the operator to hold the probe and the needle
independently while reading a 2-D image. Magnetic tracking jitter and involuntary hand motion make
the on-screen alignment cue wobble, which provokes unnecessary corrective movements and hides the
needle from the imaging plane.

This work builds a magnetic-tracking guidance system that:

1. **Tracks** the probe and the needle with two electromagnetic sensors (2000 Hz) and computes their
   relative 6-DoF pose from a one-time sensor-to-tool calibration.
2. **Reduces** the pose to two actionable variables — the signed out-of-plane distance
   `d_⊥` and the needle-to-plane angle `θ_plane` — so every displayed number maps to a correction the
   operator can physically make.
3. **Stabilizes** those cues with a motion-aware adaptive Kalman filter that interpolates between a
   stable and a responsive noise profile according to motion and innovation magnitude, instead of
   switching between discrete modes.

The system stays fully freehand: no mechanical guide, no arm, no hardware damping.

## Highlights

| Metric | Result |
| --- | --- |
| Static fluctuation (RMSE) | 0.20 mm → **0.07 mm** |
| Motion response delay | **20.1 ms** vs. 503.5 ms for a fixed-gain KF (−96%) |
| Novice task completion time | 58.3 s → **36.9 s** |
| Puncture success rate | 80% → **100%** (24/30 → 30/30 trials) |
| Hand path length | 234.2 mm → **153.8 mm** |
| Needle visibility loss | 4.4 → **1.6** events per trial |
| NASA-TLX workload | 77.0 → **51.3** |

Filtering results were obtained with a sensor mounted on a robot executing stationary, 100 mm
straight-line, and 35 mm-radius circular motion. The user study enrolled six novices performing five
trials per condition on a static abdominal phantom.

Note on the trade-off: the adaptive filter keeps linear-trajectory RMSE close to the raw signal
(0.94 mm vs. 0.43 mm for a fixed-gain filter). That is intentional — a small loss of smoothing buys a
96% reduction in display latency, and latency is what the operator actually feels during insertion.

## Demo

`demo.mp4` (~6 MB, H.264) shows a freehand puncture with the guidance interface in the loop.

## Repository contents

```
index.html      project page (Bootstrap 5, served by GitHub Pages)
assets/         figures and video poster
demo.mp4        demo video
```

## Local preview

```bash
git clone https://github.com/MedicalWU/2026-ROBIO-Needle-Guidance.git
cd 2026-ROBIO-Needle-Guidance
# open index.html in a browser
open index.html          # macOS
start index.html         # Windows
```

## Citation

```bibtex
@inproceedings{wu2026needle,
  author    = {Wu, Yanhong and Xu, Ruoyu and Yang, Wenhao and Men, Zihan and Jiang, Zixing and Li, Zheng},
  title     = {A Human-in-the-Loop Ultrasound Guidance System for Needle Puncture via Adaptive Motion Stabilization},
  booktitle = {2026 IEEE International Conference on Robotics and Biomimetics (ROBIO)},
  address   = {Tengchong, China},
  year      = {2026},
  publisher = {IEEE}
}
```

## Contact

Yanhong Wu — yanhongwu@cuhk.edu.hk
Zheng Li — lizheng@cuhk.edu.hk

Department of Surgery & Multi-Scale Medical Robotics Center, The Chinese University of Hong Kong.