# RTL PPA 统一指南

本仓库包含一份 RTL 设计/审查阶段的 PPA（Performance / Power / Area）统一参考指南。

## 文件说明

| 文件 | 说明 |
|------|------|
| `ppa-dev-review-guide.md` | Markdown 源文件，可直接阅读或用于后续文档生成。 |
| `ppa-dev-review-guide.html` | HTML 渲染版本，便于浏览器查看。 |

## 文档定位

- **面向对象**：RTL 设计人员与代码审查人员。
- **核心目标**：在功能正确性优先的前提下，统一时序（P0）、功耗（P1）、面积（P2）的优化优先级与可量化门限。
- **主要内容**：
  - 总原则与 PPA 优先级
  - 时序性能、功耗、面积的编码规范
  - 复位、CDC、FSM、数据路径规范
  - 代码审查清单
  - 量化门限速查表与拒绝集（Reject Set）

## 使用方式

- 开发 RTL 时按 `[写]` 规则约束自身实现。
- 审查代码时按 `[审]` 与 `[门限]` 条目逐项检查。
- 结合 DC 综合报告（`ppa-report.json`）判断改动是否触碰门限。

## 来源

本指南合并自：

- `feedback_ppa_rules.md`：定性编码规范与审查清单
- `ppa-optimizer-dc-policy/SKILL.md`：量化门限、timing-first 启发式与收敛策略
