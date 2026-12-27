# Kuavo Bimanual Manipulation

Unified public repository consolidating the **Kuavo humanoid bimanual manipulation** benchmarks in **MuJoCo + ROS Noetic**: **Scene 1** (four-parcel pickup, weighing, bimanual handover & sorting with MPC/WBC, ACT, visual servoing & DP3) and **Scene 2** (3D perception & industrial parts sorting).

> **Research homepage & related work**: [krist21a.github.io](https://krist21a.github.io/) · [中文页](https://krist21a.github.io/?lang=zh) · [Profile (`Krist21a`)](https://github.com/Krist21a)

---

## Repository Layout

| Module | Origin | Focus |
| :--- | :--- | :--- |
| [`scene1-mpc-wbc/`](scene1-mpc-wbc/) | `scene1-ac-v1` | MPC/WBC 14-DOF state-slicing fix, wrist PD compensation, null-space QP (`84 → 51` vars), native C acceleration & four-parcel visual servoing |
| [`scene1-act/`](scene1-act/) | `scene1-act-v63` | Frozen `v63` ACT + RGB-D four-parcel baseline, verification scripts & complete original-speed demo |
| [`scene1-dp3/`](scene1-dp3/) | `scene1-dp3-backup` | Scene 1 **3D Diffusion Policy (DP3)** archive documentation & Release artifact index |
| [`scene2-industrial-sorting/`](scene2-industrial-sorting/) | `scene2-visual` | `v48` semi-transparent bin cavity reconstruction (`soft_l1`), SLSQP release optimization, deterministic RANSAC & regression suite |

---

## Verified Benchmark Summary

| Module | Environment | Core Result | Experimental Scope |
| :--- | :--- | :--- | :--- |
| **Scene 1 · ACT Baseline (`v63`)** | MuJoCo · ROS Noetic | 4/5 resets completed all four parcels (~`38.4–46.0 min`); 332/332 checks recorded | Fixed seed `0` under original `v63` protocol |
| **Scene 1 · MPC/WBC & Speedup** | MuJoCo · ROS Noetic | Fixed controller completed 4/4 seeds (~`2,070.6s` avg); visual servoing optimized rollout ~**`348s`** (~5m 48s) | Multi-seed fixed baseline vs single optimized visual-servoing rollout |
| **Scene 1 · DP3 Policy** | MuJoCo · Point Clouds | **`10/10`** first-parcel seeds + full 4-parcel rollout; offline loss dropped `55.4%` (`0.02249 → 0.01004` at epoch 50) | 43,011-step visual-expert dataset; full 4-parcel run is a single end-to-end check |
| **Scene 2 · Industrial Sorting (`v48`)** | MuJoCo · 3D Geometry | **`202/202`** regression tests passing; final visual check **`6/6`** parts boxed (**`5/6`** auto-verified) | Seed `0` (`2,848.2s`); boundary estimator fluctuation under refinement |

> *Notes: Different versions combine controller, perception, and timing changes; metrics are reported under their original experimental protocols without conflating single rollouts and multi-seed averages.*

---

## Releases & Migrated Artifacts

Core demonstration videos, evaluation reports, policies, evidence archives, and checksums are hosted under this repository's Releases:

| Release Tag | Contents |
| :--- | :--- |
| [`scene1-act-v63`](https://github.com/Krist21a/kuavo-bimanual-manipulation/releases/tag/scene1-act-v63) | `v63` four-parcel third-person demo video (`49.6 MB`) |
| [`scene1-mpc-wbc-v1`](https://github.com/Krist21a/kuavo-bimanual-manipulation/releases/tag/scene1-mpc-wbc-v1) | Real-time four-parcel demo (`195.3 MB`), reports archive (`57.2 MB`), recording index CSV, native speed bundle & SHA-256 checksums |
| [`scene1-dp3-v1`](https://github.com/Krist21a/kuavo-bimanual-manipulation/releases/tag/scene1-dp3-v1) | DP3 core code (`137.8 MB`), trained policies (`73 MB`), final report (`30.4 MB`), evidence (`26.3 MB`), RGB-D samples (`5.9 MB`) & SHA-256 checksums |
| [`scene2-v48`](https://github.com/Krist21a/kuavo-bimanual-manipulation/releases/tag/scene2-v48) | Scene 2 `v48` evidence archive (`104.7 MB`), early development notes & SHA-256 checksums |

*Oversized raw simulator Docker/tarball bundles (`848 MB`) and full raw training dumps (`384 MB`) remain safely preserved in private read-only archival backups.*

---

## Consolidation Notice

This repository unifies four earlier standalone repositories (`scene1-ac-v1`, `scene1-act-v63`, `scene1-dp3-backup`, and `scene2-visual`), which are now archived privately for clean navigation. Each subdirectory preserves its original documentation, configuration, source code, and checksum files.
