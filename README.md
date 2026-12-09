# 基于强化学习的路径规划器

RL-based Path Planner —— 用深度强化学习训练移动机器人 / AGV 的自主路径规划策略。

项目当前处于起步阶段：仓库先确立问题定义、技术选型与目录约定，代码按路线图逐步落地。

## 目标

在已知或部分已知的环境中，让智能体仅依赖局部观测与目标相对位姿，学习一条
"安全、短、平滑"的可行路径，替代传统规划器对手工代价地图与规则参数的依赖。

对比基线：A\*、Dijkstra、RRT\*、DWA（局部避障）。

## 技术路线

| 层次 | 选型 | 说明 |
| --- | --- | --- |
| 仿真环境 | Gymnasium 接口自建环境 | 栅格世界 + 连续二维空间，可扩展三维 |
| 观测 | 局部占据栅格 + 激光射线 + 目标相对位姿（距离、方位角） | 与真实激光雷达 / 深度相机对齐 |
| 动作 | 离散（8 方向）/ 连续（线速度、角速度） | 按算法分别提供 |
| 算法 | DQN、Double DQN、PPO、SAC | 统一 Trainer 抽象，配置文件切换 |
| 奖励 | 势函数塑形 + 碰撞惩罚 + 步长 / 转向惩罚 + 到达奖励 | 抑制稀疏奖励导致的探索失败 |
| 评估 | 成功率、路径长度比、到达时间、碰撞率、曲率平滑度 | 与 A\* 最优解对比 |

## 目录约定

```
rl-path-planner/
├── envs/        # 环境实现（栅格世界、连续空间、动态障碍）
├── algos/       # 算法实现（DQN 系列、PPO、SAC）
├── models/      # 策略 / 价值网络结构
├── configs/     # 超参数与实验配置
├── scripts/     # 训练、评估、可视化入口
├── tests/       # 单元测试（环境合法性、奖励边界、收敛冒烟测试）
└── docs/        # 设计说明与实验结果
```

## 环境要求

- Python 3.10+
- PyTorch 2.x（CPU 可训练栅格基线，GPU 用于连续动作）
- NumPy、Gymnasium、Matplotlib、TensorBoard

## 快速开始

```bash
git clone https://github.com/ShuiYinMaster/rl-path-planner.git
cd rl-path-planner
python -m venv .venv && .venv\Scripts\activate
pip install -r requirements.txt
python scripts/train.py --config configs/grid_dqn.yaml
```

训练曲线：`tensorboard --logdir runs`

## 路线图

- [ ] 栅格环境 + DQN 基线（含随机地图生成）
- [ ] 评估脚本与 A\* 基线对比
- [ ] PPO：连续动作空间与激光观测
- [ ] SAC：样本效率对比
- [ ] 动态障碍与局部重规划
- [ ] 域随机化与 sim-to-real 接口

## 许可证

MIT，见 [LICENSE](LICENSE)。
