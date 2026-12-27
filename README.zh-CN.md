<div align="center">

# Kuavo Bimanual Manipulation

**Kuavo 双臂人形机器人统一基准仓库（MuJoCo + ROS Noetic · MPC/WBC · ACT · DP3 · 3D 工业分拣）**

[![MuJoCo](https://img.shields.io/badge/MuJoCo-Physics_Sim-0F172A?style=flat-square)](https://mujoco.org/)
[![ROS Noetic](https://img.shields.io/badge/ROS-Noetic-22314E?style=flat-square&logo=ros&logoColor=white)](https://www.ros.org/)
[![Control](https://img.shields.io/badge/Control-MPC_50Hz_%2B_WBC_1kHz-1E3A8A?style=flat-square)](#-多频率控制与感知架构)
[![Policies](https://img.shields.io/badge/Policies-ACT_%C2%B7_DP3_%C2%B7_Visual_Servo-0EA5E9?style=flat-square)](#-实测基准汇总)
[![Tests](https://img.shields.io/badge/Scene2_Tests-202%2F202_Pass-10B981?style=flat-square)](#-实测基准汇总)

[English](README.md) · **中文** · [视觉效果](#-视觉效果) · [目录与入口](#-目录结构与入口) · [实测基准](#-实测基准汇总) · [Release 资产](#-release-与迁移资产) · [研究主页](https://krist21a.github.io/?lang=zh)

</div>

本仓库将 **Kuavo 双臂人形机器人** 在 **MuJoCo + ROS Noetic** 环境下的全部公开工作合并为统一入口：**Scene 1**（长程四包裹初抓、称重、空中双臂交接与入箱，涵盖 MPC/WBC、ACT、视觉伺服与 3D 扩散策略 DP3）以及 **Scene 2**（零真值三维感知与半透明料箱工业零件分拣）。

---

## ✨ 视觉效果

<table>
  <tr>
    <td align="center" width="50%">
      <img src="scene1-mpc-wbc/docs/assets/third_person_manipulation.jpg" alt="Scene 1 第三人称四包裹操作" width="100%" />
      <sub><b>Scene 1 · 长程包裹操作</b>（第三人称视角）</sub>
    </td>
    <td align="center" width="50%">
      <img src="scene1-mpc-wbc/docs/assets/bimanual_handover.jpg" alt="Scene 1 双臂空中交接" width="100%" />
      <sub><b>Scene 1 · 双臂空中交接</b>（接触与夹持确认）</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="scene1-mpc-wbc/docs/assets/first_person_vision.jpg" alt="Scene 1 头部 RGB-D 第一人称视角" width="100%" />
      <sub><b>Scene 1 · 头部 RGB-D 感知</b>（阶段条件目标跟踪）</sub>
    </td>
    <td align="center" width="50%">
      <img src="scene2-industrial-sorting/docs/assets/seed0-final.png" alt="Scene 2 seed 0 终态画面" width="100%" />
      <sub><b>Scene 2 · 工业零件分拣终态</b>（`seed 0`：画面确认 6/6，自动判定 5/6）</sub>
    </td>
  </tr>
</table>

---

## 🧭 多频率控制与感知架构

```mermaid
flowchart LR
    A["头部 / 腕部 RGB-D<br/>点云 · 10–20 Hz"] --> B["上层策略层<br/>视觉伺服 · ACT · DP3"]
    B --> C["MPC 轨迹规划<br/>50 Hz · 1 s 时域"]
    C --> D["零空间 WBC QP<br/>1 kHz · 84 → 51 维<br/>±0.5 N·m 腕部 PD"]
    D --> E["MuJoCo 物理仿真<br/>14 自由度双臂执行"]
```

- **Scene 1 关键根因修复**：统一上层目标、MPC 参考与 WBC 输出的 14 关节切片 `observation.state.tail(14)`，并在腕部 6 关节叠加限幅 `±0.5 N·m` 的 PD 力矩补偿。
- **求解降维与原生加速**：用等式约束零空间把 WBC 二次规划决策变量从 **`84 → 51` 维** 并启用热启动；将连通域分割迁移至 C 原生扩展，消除重复 Python 开销。
- **Scene 2 零真值工程原则**：绝不读取仿真器物体真值；采用 `soft_l1` 72 方向支撑线重建半透明箱腔、SLSQP 优化释放位姿、确定性 RANSAC 分离双螺丝刀杆轴，全程仅依赖标定 RGB-D、公开 URDF 与关节/夹爪编码器。

<div align="center">
  <img src="scene2-industrial-sorting/docs/assets/architecture-pipeline.svg" alt="Scene 2 三维感知与释放规划架构" width="92%" />
  <br /><sub>Scene 2 零真值三维感知、腔体拟合、释放优化与碰撞扫掠流程</sub>
</div>

---

## 📦 目录结构与入口

| 子目录 | 职责与核心内容 | 常用入口 |
| :--- | :--- | :--- |
| [`scene1-mpc-wbc/`](scene1-mpc-wbc/) | MPC/WBC 14 关节切片修复、腕部 PD 补偿、零空间 QP 降维（`84 → 51`）、C 原生加速与四包视觉伺服 | `run_scene1.py` · `run.sh` · `docs/` |
| [`scene1-act/`](scene1-act/) | 冻结的 `v63` ACT + RGB-D 四包基线、校验脚本与原速演示视频 | `run_scene1.py` · `verify_backup.py` · `tests/` |
| [`scene1-dp3/`](scene1-dp3/) | Scene 1 **三维扩散策略（DP3）**归档说明与 Release 资产索引 | [`scene1-dp3/README.md`](scene1-dp3/README.md) |
| [`scene2-industrial-sorting/`](scene2-industrial-sorting/) | `v48` 半透明料箱重建、SLSQP 释放规划、确定性 RANSAC 与 202 项回归测试 | `run_scene2.py` · `run.sh` · `tests/` |

> Scene 2 从 `v38` 到 `v48` 的问题演进见 [`scene2-industrial-sorting/docs/assets/challenge-evolution.svg`](scene2-industrial-sorting/docs/assets/challenge-evolution.svg)。

---

## 📊 实测基准汇总

### Scene 1 · 连续四包裹长程操作

| 阶段 / 策略 | 耗时与完成结果 | 评价口径 |
| :--- | :--- | :--- |
| **ACT 基线 (`v63`)** | **4/5** 完整复位成功（`38.4–46.0 min`）；`332` 项测试通过 | 固定 seed `0`，原始 `v63` 协议 |
| **MPC/WBC 修正基线** | **4/4** 随机种子完成；平均 **`2,070.6 s`**（`12,621–12,727` 步） | 独立种子 `0, 2, 4, 5` |
| **工程优化中间版** | **`853.8 / 875.5 / 881.9 s`**；`643` 项单元测试通过 | 种子 `0, 3, 4` |
| **传统策略候选池** | **`616.1–632.3 s`** | 指定开发种子与候选策略 |
| **视觉伺服提速版** | **`~348 s`**（约 5 分 48 秒） | 单次完整四包运行（同时包含控制、视觉与等待时序改动） |
| **三维扩散策略（DP3）** | 首包 **`10/10`** 种子成功 + 完整四包运行；第 50 轮验证损失 **`0.02249 → 0.01004`**（降幅 `55.4%`） | 43,011 步视觉专家示范；完整四包为单次流程验证 |

### Scene 2 · 六件异构工业零件分拣（`v48`）

- **3 类 × 2 件**：白色支架（A）、深色方块（B）、红柄金属杆螺丝刀（C）投入对应半透明彩色料箱。
- **避障与回撤约束**：桌面上方 `10 cm` 运输规划、`≥ 81` 采样点 / `≤ 0.010 rad` 步长、`321` 点包络扫掠及安全回撤走廊。
- **结果（`seed 0`，`2,848.2 s`）**：44 个测试文件共 **`202/202`** 回归测试通过；终态画面确认 **`6/6`** 落箱（自动判定 **`5/6`**；最后一把螺丝刀边界估计在 `−0.19` 至 `3.12 mm` 波动）。

> *诚实边界说明：不同版本同时涉及控制器、视觉策略与等待时序变更，所有成绩均按各自原始实验协议独立列示，不将单次运行与多种子统计混写。*

---

## 📎 Release 与迁移资产

| Release 标签 | 已公开发布资产 |
| :--- | :--- |
| [`scene1-act-v63`](https://github.com/Krist21a/kuavo-bimanual-manipulation/releases/tag/scene1-act-v63) | `v63` 四包第三人称演示视频（`49.6 MB`） |
| [`scene1-mpc-wbc-v1`](https://github.com/Krist21a/kuavo-bimanual-manipulation/releases/tag/scene1-mpc-wbc-v1) | 控制运行包（`110.9 MB`）、原生加速包（`8.8 KB`）与 SHA-256 校验和 |
| [`scene1-dp3-v1`](https://github.com/Krist21a/kuavo-bimanual-manipulation/releases/tag/scene1-dp3-v1) | DP3 核心源码（`137.8 MB`）、策略权重（`73.0 MB`）、终版报告（`30.4 MB`）、证据包（`26.3 MB`）、RGB-D 样本（`5.9 MB`）与 SHA-256 校验和 |
| [`scene2-v48`](https://github.com/Krist21a/kuavo-bimanual-manipulation/releases/tag/scene2-v48) | Scene 2 `v48` 证据包（`104.7 MB`）与 SHA-256 校验和 |

*超大原始仿真包（`848 MB`）、完整原始训练归档（`384 MB`）及未公开草稿 Release 均安全保存在私有只读归档备份中。*

---

## 🗂️ 合并说明

本仓库由先前四个独立的 Scene 1 / Scene 2 仓库统一整合而成，旧仓库已设为私有只读归档以便集中浏览；每个子目录完整保留了原始源码、配置、诊断记录与校验文件。
