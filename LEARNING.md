# LEARNING.md — 学习进度档案

> 本文件与 `learning-artifacts/` 是导师唯一允许写入的学习痕迹；不改动课程文件。

## 学员档案（2026-12-16 摸底）

| 项 | 情况 |
|----|------|
| 编程基础 | 会一点 Python；iOS 资深工程师，可用 OC/Swift 理念做迁移类比 |
| 数学基础 | 学过高数、线代；中等以上概念需要先重讲一遍 |
| 学习目标 | 转向 Agent + 具身智能方向；找工作 + 做自己的产品 |
| 时间投入 | 工作日每天 3 小时，周六日各 5 小时（约 25 小时/周） |
| 优先方向 | LLM 前置知识、LLM 基础原理（能讲通）、Agent |
| 期望产出 | 2–3 个贯穿项目，作为课程设计检验学习成果 |

## 路线

- 状态：已确认（2026-12-16）
- 路线：完整路线（裁剪版）—— Phase 00 → 01 → 02 → 03 → 07 → 10 → 09 → 11 → 13 → 14 → 15 → 16 → 12 → 17 → 19；04/05/06/08/18 降为选学
- 第一课：`phases/00-setup-and-tooling/01-dev-environment/`

### 环境与算力备注（2026-12-16）

- 本机：macOS arm64（Apple Silicon）；`python3` 3.13.12（WorkBuddy 托管）；`uv` 0.13.6、`node` v22.23.4、`cargo` 1.100.0 已装；Julia 未装（可选）
- `verify.py --route ml-foundations --show-later`：必需项 3/3 通过（Python、Git、NumPy）；Matplotlib / Jupyter / PyTorch / Julia 为 LATER，用到再装
- 本机 PyTorch 加速后端用 MPS（Metal），无 CUDA；不要在 Mac 上安装 cuXXX wheel
- 需要 CUDA 的训练（如 Phase 10 从零训练 LLM、Phase 12 部分多模态、Phase 19 重度训练）使用学员在魔塔社区的 GPU 时长作为云算力；凭据只放本地环境变量，不入仓
- 课程 `.venv`（建议 `uv venv --python 3.12 .venv`）：待学员创建

### 贯穿项目

| # | 项目 | 覆盖阶段 | 验收物 |
|---|------|---------|--------|
| 1 | 从零实现 mini-GPT（tokenizer + Transformer + 训练/推理） | 01–03、07、10 | 可训练小模型 + 能口述原理 |
| 2 | 可上线的 Agent 应用（RAG + MCP + 自研 harness + 评测/可观测） | 11、13、14、15/16、17 | 可演示产品 + 评测报告 |
| 3 | 具身智能仿真闭环（RL + 多模态感知 + 决策动作） | 09、12、15 + 课程外补充 | 仿真环境可复现成绩 |

## 进度记录

| 日期 | 课号 / 主题 | 掌握度自评 | 遗留问题 |
|------|------------|-----------|---------|
| 2026-12-16 | 开课：环境克隆、fork/progress 分支建立、摸底完成 | — | 路线待确认 |
| 2026-12-16 | 确认采用推荐路线（裁剪版完整路线） | — | 待开第一课 |
| 2026-12-16 | Phase 00/01 开发环境搭建（第一课，完成） | 高：前测 Q0、检查 Q1–Q3、后测 P2 全对，P1 一次纠偏后改对；三个要点未口述复述 | `.venv` 待创建；下次课抽查三要点 |

## 待反馈（课程内容问题）

- `phases/00-setup-and-tooling/01-dev-environment/quiz.json`：只有 2 道 pre + 3 道 post，缺 3 道 check 题，与 AGENTS.md 的 1+3+2 契约不符；本课 3 道检查题由导师按内容补出。
- `phases/01-math-foundations/01-linear-algebra-intuition/`：无 `docs/zh.md`，只有 `docs/en.md`（中英对照 + 中文解读内嵌）；本课按 `en.md` 教学。该课 `quiz.json` 同样只有 2 道 pre + 3 道 post，缺 3 道 check 题。
