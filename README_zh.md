# Holosoma

[**English**](README.md)

Holosoma（希腊语："全身"）是一个综合性的人形机器人框架，用于训练和部署人形机器人的强化学习策略，以及动作重定向。支持在多个仿真器（IsaacGym、IsaacSim、MJWarp、MuJoCo）中执行运动（速度跟踪）和全身跟踪任务，提供 PPO 和 FastSAC 等算法。

## 功能特性

- **多仿真器支持**：IsaacGym、IsaacSim、MuJoCo Warp（MJWarp）以及 MuJoCo（仅推理）
- **多种强化学习算法**：PPO 和 FastSAC
- **机器人支持**：Unitree G1 和 Booster T1 人形机器人
- **任务类型**：运动（速度跟踪）和全身跟踪
- **仿真到仿真 & 仿真到真实的部署**：仿真与真实机器人控制共享推理流水线
- **动作重定向**：将人类动作捕捉数据转换为机器人动作，同时保留与物体和地形的交互
- **Wandb 集成**：视频日志记录、自动 ONNX 检查点上传，以及直接从 Wandb 加载检查点

## 仓库结构

```
src/
├── holosoma/              # 核心训练框架（运动 & 全身跟踪）
├── holosoma_inference/    # 推理与部署流水线
└── holosoma_retargeting/  # 从人类动作数据到机器人的动作重定向
```

## 文档

- **[训练指南](src/holosoma/README.md)**：在 IsaacGym/IsaacSim 中训练运动和全身跟踪策略
- **[推理 & 部署指南](src/holosoma_inference/README.md)**：将策略部署到真实机器人或在 MuJoCo 仿真中评估
- **[重定向指南](src/holosoma_retargeting/README.md)**：将人类动作捕捉数据转换为机器人动作

## 快速开始

### 环境配置

根据使用场景选择对应的配置脚本：

```bash
# IsaacGym 训练
bash scripts/setup_isaacgym.sh

# IsaacSim 训练（需要 Ubuntu 22.04 或更高版本）
bash scripts/setup_isaacsim.sh

# MJWarp 训练和 MuJoCo 仿真（推理）
bash scripts/setup_mujoco.sh

# 推理 / 部署
bash scripts/setup_inference.sh

# 动作重定向
bash scripts/setup_retargeting.sh
```

### 训练

使用 FastSAC 在 IsaacGym 上训练 G1 机器人：

```bash
source scripts/source_isaacgym_setup.sh
python src/holosoma/holosoma/train_agent.py \
    exp:g1-29dof-fast-sac \
    simulator:isaacgym \
    logger:wandb \
    --training.seed 1
```

> **注意**：无显示服务器环境下的视频录制配置，请参阅[训练指南](src/holosoma/README.md#video-recording)。

更多示例和配置选项请参阅[训练指南](src/holosoma/README.md)。

### 快速演示

我们提供脚本来运行完整流水线（LAFAN 的数据下载与处理）：重定向、数据转换和全身跟踪策略训练。

```bash
# 使用 OMOMO 数据运行重定向和全身跟踪策略训练
bash demo_scripts/demo_omomo_wb_tracking.sh

# 使用 LAFAN 数据运行重定向和全身跟踪策略训练
bash demo_scripts/demo_lafan_wb_tracking.sh
```

### 部署 & 评估

训练完成后，部署您的策略：

- **真实机器人**：参阅[真实机器人运动](src/holosoma_inference/docs/workflows/real-robot-locomotion.md)或[真实机器人全身跟踪](src/holosoma_inference/docs/workflows/real-robot-wbt.md)
- **MuJoCo 仿真**：参阅[仿真到仿真运动](src/holosoma_inference/docs/workflows/sim-to-sim-locomotion.md)或[仿真到仿真全身跟踪](src/holosoma_inference/docs/workflows/sim-to-sim-wbt.md)

或在[推理 & 部署指南](src/holosoma_inference/README.md)中浏览所有部署选项。

### 演示视频

观看 Holosoma 策略的真实部署视频 *（点击缩略图播放）*

<table>
  <tr>
    <th>G1 运动</th>
    <th>T1 运动</th>
    <th>G1 舞蹈</th>
  </tr>
  <tr>
    <td width="33%">
      <a href="https://youtu.be/YYMgj5BDIMI">
        <img src="https://img.youtube.com/vi/YYMgj5BDIMI/hqdefault.jpg" width="100%" alt="▶ G1 运动">
      </a>
    </td>
    <td width="33%">
      <a href="https://youtu.be/Q6rNHJZ2a6Y">
        <img src="https://img.youtube.com/vi/Q6rNHJZ2a6Y/hqdefault.jpg" width="100%" alt="▶ T1 运动">
      </a>
    </td>
    <td width="33%">
      <a href="https://youtu.be/ouPk69_eFfE">
        <img src="https://img.youtube.com/vi/ouPk69_eFfE/hqdefault.jpg" width="100%" alt="▶ G1 舞蹈">
      </a>
    </td>
  </tr>
</table>

## 问题反馈

欢迎提交反馈和问题报告，帮助我们改进 Holosoma。请通过 Issues 来：

- 报告 Bug 和技术问题
- 请求新功能

## 支持

如需帮助，欢迎加入我们的 [Discord 服务器](https://discord.gg/TPupMvpqHc)。

可在 Discord 中讨论更大的规划和其他复杂问题。

## 安全

更多信息请参阅 [CONTRIBUTING](CONTRIBUTING.md#security-issue-notifications)。

## 引用

如果您在研究中使用了 Holosoma，请通过 Github 仓库右侧边栏的"引用此仓库"面板进行引用。

## 许可证

本项目基于 Apache-2.0 许可证授权。
