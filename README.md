# A Human-in-the-Loop Ultrasound Guidance System for Needle Puncture via Adaptive Motion Stabilization

**IEEE ROBIO 2026** · Tengchong, China

Yanhong Wu<sup>1</sup>, Ruoyu Xu<sup>2</sup>, Wenhao Yang<sup>1</sup>, Zihan Men<sup>3</sup>, Zixing Jiang<sup>1</sup>, Zheng Li<sup>1,2,\*</sup>

<sup>1</sup> Department of Surgery, The Chinese University of Hong Kong
<sup>2</sup> Multi-Scale Medical Robotics Center, The Chinese University of Hong Kong
<sup>3</sup> Li Ka Shing Faculty of Medicine, The University of Hong Kong
<sup>\*</sup> Corresponding author

**Project page:** https://medicalwu.github.io/2026-ROBIO-Needle-Guidance/

---

## Overview

Freehand in-plane ultrasound-guided puncture asks the operator to hold the probe and the needle
independently while reading a 2-D image. Magnetic tracking jitter and involuntary hand motion make the
on-screen alignment cue wobble, which provokes unnecessary corrective movements.

Two magnetic sensors track the probe and the needle (2000 Hz); their relative 6-DoF pose is reduced to
just two actionable variables — the signed out-of-plane distance `d_⊥` and the needle-to-plane angle
`θ_plane` — and stabilized by a motion-aware adaptive Kalman filter that interpolates between a stable
and a responsive noise profile instead of switching between discrete modes. The system stays fully
freehand: no mechanical guide, no arm, no hardware damping.

## Results

| Metric | Result |
| --- | --- |
| Static fluctuation (RMSE) | 0.20 mm → **0.07 mm** |
| Motion response delay | 503.5 ms → **20.1 ms** |
| Novice task time | 58.3 s → **36.9 s** |
| Puncture success | 80% → **100%** |
| Hand path length | 234.2 mm → **153.8 mm** |
| Needle visibility loss | 4.4 → **1.6** events / trial |
| NASA-TLX | 77.0 → **51.3** |

The adaptive filter intentionally keeps linear-trajectory RMSE close to the raw signal (0.94 mm vs.
0.43 mm for a fixed-gain filter): a small loss of smoothing buys a 96% reduction in display latency,
and latency is what the operator actually feels.

## Demo

`demo.mp4` (~6 MB, H.264) — freehand puncture with the guidance interface in the loop.

## Local preview

```bash
git clone https://github.com/MedicalWU/2026-ROBIO-Needle-Guidance.git
cd 2026-ROBIO-Needle-Guidance
# then open index.html in a browser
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

Yanhong Wu — yanhongwu@cuhk.edu.hk · Zheng Li — lizheng@cuhk.edu.hk
Department of Surgery & Multi-Scale Medical Robotics Center, The Chinese University of Hong Kong.