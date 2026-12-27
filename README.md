<div align="center">

# Kuavo Bimanual Manipulation

**Unified Humanoid Bimanual Manipulation Benchmarks in MuJoCo + ROS Noetic (MPC/WBC · ACT · DP3 · 3D Industrial Sorting)**

[![MuJoCo](https://img.shields.io/badge/MuJoCo-Physics_Sim-0F172A?style=flat-square)](https://mujoco.org/)
[![ROS Noetic](https://img.shields.io/badge/ROS-Noetic-22314E?style=flat-square&logo=ros&logoColor=white)](https://www.ros.org/)
[![Control](https://img.shields.io/badge/Control-MPC_50Hz_%2B_WBC_1kHz-1E3A8A?style=flat-square)](#-multi-frequency-control--perception-pipeline)
[![Policies](https://img.shields.io/badge/Policies-ACT_%C2%B7_DP3_%C2%B7_Visual_Servo-0EA5E9?style=flat-square)](#-verified-benchmarks)
[![Tests](https://img.shields.io/badge/Scene2_Tests-202%2F202_Pass-10B981?style=flat-square)](#-verified-benchmarks)

**English** · [中文](README.zh-CN.md) · [Visual Gallery](#-visual-gallery) · [Modules](#-repository-layout--entry-points) · [Benchmarks](#-verified-benchmarks) · [Releases](#-releases--migrated-artifacts) · [Research Site](https://krist21a.github.io/)

</div>

Unified public repository consolidating the **Kuavo humanoid bimanual manipulation** benchmarks in **MuJoCo + ROS Noetic**: **Scene 1** (long-horizon four-parcel pickup, weighing, bimanual handover & bin sorting with MPC/WBC, ACT, visual servoing & 3D Diffusion Policy) and **Scene 2** (zero-ground-truth 3D perception & industrial parts sorting into semi-transparent bins).

---

## ✨ Visual Gallery

<table>
  <tr>
    <td align="center" width="50%">
      <img src="scene1-mpc-wbc/docs/assets/third_person_manipulation.jpg" alt="Scene 1 third-person four-parcel manipulation" width="100%" />
      <sub><b>Scene 1 · Long-Horizon Parcel Manipulation</b> (third-person view)</sub>
    </td>
    <td align="center" width="50%">
      <img src="scene1-mpc-wbc/docs/assets/bimanual_handover.jpg" alt="Scene 1 bimanual handover" width="100%" />
      <sub><b>Scene 1 · Aerial Bimanual Handover</b> (contact-guarded transfer)</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="scene1-mpc-wbc/docs/assets/first_person_vision.jpg" alt="Scene 1 first-person RGB-D vision" width="100%" />
      <sub><b>Scene 1 · Head RGB-D Perception</b> (stage-conditioned target tracking)</sub>
    </td>
    <td align="center" width="50%">
      <img src="scene2-industrial-sorting/docs/assets/seed0-final.png" alt="Scene 2 seed 0 final sorting state" width="100%" />
      <sub><b>Scene 2 · Industrial Parts Sorting</b> (`seed 0` final state: 6/6 visual, 5/6 auto-verified)</sub>
    </td>
  </tr>
</table>

---

## 🧭 Multi-Frequency Control & Perception Pipeline

```mermaid
flowchart LR
    A["Head &amp; Wrist RGB-D<br/>Point Clouds · 10–20 Hz"] --> B["High-Level Strategy<br/>Visual Servo · ACT · DP3"]
    B --> C["MPC Trajectory Layer<br/>50 Hz · 1 s horizon"]
    C --> D["Null-Space WBC QP<br/>1 kHz · 84 → 51 vars<br/>±0.5 N·m wrist PD"]
    D --> E["MuJoCo Physics<br/>14-DoF Bimanual Execution"]
```

- **Key Scene 1 Root-Cause Fix**: Aligned `observation.state.tail(14)` across the 14 dual-arm joints between upper-level commands, MPC references, and WBC outputs, adding bounded `±0.5 N·m` wrist PD compensation.
- **Optimization & Speedup**: Null-space equality elimination reduced WBC QP variables from **`84 → 51`** with warm start; moving connected-component segmentation to native C eliminated repeated Python overhead.
- **Zero Ground-Truth `qpos` in Scene 2**: Cavity registration (`soft_l1` on 72-direction supports), SLSQP release optimization, and deterministic RANSAC screwdriver separation rely strictly on calibrated RGB-D, public URDFs, and joint/gripper encoders.

<div align="center">
  <img src="scene2-industrial-sorting/docs/assets/architecture-pipeline.svg" alt="Scene 2 perception and planning architecture" width="92%" />
  <br /><sub>Scene 2 zero-ground-truth 3D perception, release optimization, and clearance verification pipeline</sub>
</div>

---

## 📦 Repository Layout & Entry Points

| Module | Focus | Key Entry Points |
| :--- | :--- | :--- |
| [`scene1-mpc-wbc/`](scene1-mpc-wbc/) | MPC/WBC 14-DoF state-slicing fix, wrist PD compensation, null-space QP (`84 → 51` vars), native C speedup & four-parcel visual servoing | `run_scene1.py` · `run.sh` · `docs/` |
| [`scene1-act/`](scene1-act/) | Frozen `v63` ACT + RGB-D four-parcel baseline, verification scripts & demo video | `run_scene1.py` · `verify_backup.py` · `tests/` |
| [`scene1-dp3/`](scene1-dp3/) | Scene 1 **3D Diffusion Policy (DP3)** archive notes & Release artifact index | [`scene1-dp3/README.md`](scene1-dp3/README.md) |
| [`scene2-industrial-sorting/`](scene2-industrial-sorting/) | `v48` semi-transparent bin reconstruction, SLSQP release optimization, deterministic RANSAC & regression suite | `run_scene2.py` · `run.sh` · `tests/` |

> Scene 2 iterative progression (`v38 → v48`) is illustrated in [`scene2-industrial-sorting/docs/assets/challenge-evolution.svg`](scene2-industrial-sorting/docs/assets/challenge-evolution.svg).

---

## 📊 Verified Benchmarks

### Scene 1 · Four-Parcel Long-Horizon Task

| Stage / Policy | Timing / Result | Evaluation Scope |
| :--- | :--- | :--- |
| **ACT Baseline (`v63`)** | **4/5** resets completed (`38.4–46.0 min`); `332` tests recorded | Fixed seed `0` under original `v63` protocol |
| **Fixed MPC/WBC Baseline** | **4/4** seeds completed; avg **`2,070.6 s`** (`12,621–12,727` steps) | Independent seeds `0, 2, 4, 5` |
| **Intermediate Engineering Opt** | **`853.8 / 875.5 / 881.9 s`**; `643` unit tests passing | Seeds `0, 3, 4` |
| **Traditional Candidate Pool** | **`616.1–632.3 s`** | Designated dev seeds & candidate strategies |
| **Visual Servoing Speedup** | **`~348 s`** (~5 min 48 s) | Single complete 4-parcel rollout (combines control + vision + timing changes) |
| **3D Diffusion Policy (DP3)** | **`10/10`** first-parcel seeds + full 4-parcel rollout; val loss **`0.02249 → 0.01004`** (`−55.4%`, epoch 50) | 43,011-step visual-expert dataset; full 4-parcel is a single end-to-end check |

### Scene 2 · Six-Part Industrial Sorting (`v48`)

- **3 Categories × 2 Parts**: white brackets (A), dark blocks (B), and red-handled metallic screwdrivers (C) into semi-transparent colored bins.
- **Safety Sweeps**: `10 cm` table-clearance transport, `≥ 81` samples / `≤ 0.010 rad` step, `321`-point envelope sweep & safe post-release retreat corridor.
- **Result (`seed 0`, `2,848.2 s`)**: **`202/202`** regression tests across 44 files passing; final visual frame confirms **`6/6`** parts boxed (**`5/6`** auto-verified; last screwdriver boundary estimate fluctuated `−0.19` to `3.12 mm`).

> *Honest scope note: Different versions combine controller, perception, and timing changes; single rollouts and multi-seed benchmarks are reported separately under their original protocols.*

---

## 📎 Releases & Migrated Artifacts

| Release Tag | Published Assets |
| :--- | :--- |
| [`scene1-act-v63`](https://github.com/Krist21a/kuavo-bimanual-manipulation/releases/tag/scene1-act-v63) | `v63` four-parcel third-person demo video (`49.6 MB`) |
| [`scene1-mpc-wbc-v1`](https://github.com/Krist21a/kuavo-bimanual-manipulation/releases/tag/scene1-mpc-wbc-v1) | Control runtime bundle (`110.9 MB`), native speed bundle (`8.8 KB`) & SHA-256 checksums |
| [`scene1-dp3-v1`](https://github.com/Krist21a/kuavo-bimanual-manipulation/releases/tag/scene1-dp3-v1) | DP3 core code (`137.8 MB`), trained policies (`73.0 MB`), final report (`30.4 MB`), evidence (`26.3 MB`), RGB-D samples (`5.9 MB`) & SHA-256 checksums |
| [`scene2-v48`](https://github.com/Krist21a/kuavo-bimanual-manipulation/releases/tag/scene2-v48) | Scene 2 `v48` evidence archive (`104.7 MB`) & SHA-256 checksums |

*Oversized raw simulator bundles (`848 MB`), full raw training dumps (`384 MB`), and unpublished draft releases remain safely preserved in private read-only archival backups.*

---

## 🗂️ Consolidation Notice

This monorepo unifies four earlier standalone Scene 1 & Scene 2 repositories, now archived privately for clean navigation. Each subdirectory preserves its original source code, configurations, diagnostics, and checksum manifests.
