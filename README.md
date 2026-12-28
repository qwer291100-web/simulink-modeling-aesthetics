# simulink建模审美 (`simulink-modeling-aesthetics`)

面向控制系统、动力总成与工科毕业论文的 **Simulink 建模审美与脚本化自动生成规范（Agent Skill）**。

本 Skill 提炼自 MathWorks Powertrain Blockset 官方参考架构、MAB（MathWorks Advisory Board）可读性规范，以及 MATLAB R2023b 工程实战经验，用于指导 AI Agent 或工程师构建、重构、审查高质量的 `.slx` 模型。

## 核心内容

- **顶层 4 列标准流向与低饱和度配色**：`01 工况输入 (Scenario)` → `02 分层控制策略 (Controllers)` → `03 物理对象 (Plant)` → `04 数据记录与示波器 (Visualization)`，底部反馈回路右向左归位，接口统一采用 `Simulink.Bus`。
- **分级连线原则（避免“满屏 From/Goto 列表”）**：
  - 宽屏架构层（Controllers / Plant / Visualization）：水平多分区 Area + 主路径直连 + 少量局部 `Goto/From` 汇流；
  - 叶子算法子系统：拓扑左向右顺序直连，状态反馈（`Unit Delay` / `Integrator`）镜像到底部独立回流通道。
- **双语 `中文(英文缩写)` 标注与防截断自适配**：端口与子系统采用紧凑双语标签，内部 Bus 字段与工作区变量保持纯 ASCII，自动计算中英文字宽与微软雅黑字体适配。
- **中文多面板示波器规范**：支持中文图例、物理单位与自动网格，明确 `Mux` 输入线命名而输出线留空的避坑规则（杜绝 `:1 / :2 / :3` 乱码图例）。
- **MATLAB R2023b 兼容性与 5 道验收门禁**：覆盖 R2023b API 避坑（`Variant Subsystem`、`FastRestart`）、静态重叠检测、无代数环编译、`checkcode` 零告警、独立数值求解器交叉核验与 PNG 视觉复检。

## 目录结构

```text
simulink-modeling-aesthetics/
├── README.md
├── SKILL.md
└── references/
    └── r2023b_checklist.md
```

## 安装与使用

### Antigravity / 通用 Agent Skills

将本仓库克隆或下载到全局或项目级 skills 目录即可自动生效：

- **Windows 全局目录**：`%USERPROFILE%\.gemini\config\skills\simulink-modeling-aesthetics\`
- **macOS / Linux 全局目录**：`~/.gemini/config/skills/simulink-modeling-aesthetics/`
- **项目级目录**：`<你的项目>/.agents/skills/simulink-modeling-aesthetics/`
