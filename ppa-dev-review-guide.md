---
name: ppa-dev-review-guide
description: "Unified PPA guide for RTL development AND code review — merges qualitative coding rules (P0 timing > P1 power > P2 area, clock gating, reset/CDC, FSM, datapath) with quantitative gates (WNS 20ps reject, logic level 12, gating 80→90%, weights 0.7/0.2/0.1). Use when writing or reviewing RTL."
type: reference
---

# RTL PPA 统一指南（开发 + 审查）

> 合并自 `feedback_ppa_rules.md`（定性编码规范 + 审查清单）与
> `ppa-optimizer-dc-policy`（量化门限 + timing-first 启发式）。
> 一份文档同时服务于**写 RTL**（按维度约束自己）和**审 RTL**（按门限判定他人）。
> 每条规则标注 `[写]`（开发期遵守）或 `[审]`（审查期检查）或 `[门限]`（可量化判定）。

---

## 0. 总原则

1. **功能正确性优先于一切 PPA** — `assert`/`lint`/`sim` 必须全通过，禁止为 PPA 牺牲正确性。`[审]`
2. **优先级 P0 时序 > P1 功耗 > P2 面积** — 不可妥协项见下表。`[写][审]`

| 维度 | 优先级 | 不可妥协 |
|------|--------|---------|
| 功能正确性 | 必须满足 | `assert`/`lint`/`sim` 全通过 |
| 时序 Performance | **P0** | setup/hold 在约束内；时序不收敛 = 芯片不工作 |
| 功耗 Power | **P1** | 移动/AI/边缘/IoT 优先；有线/服务器可适当降低 |
| 面积 Area | **P2** | 满足 P0/P1 后再优化，不追求极限密度 |

3. **Timing-first** — EDA 工具（DC `compile_ultra -retime -gate_clock`）已做穷举搜索；人工/LLM RTL 改动只在工具触达不到处增值：漏掉的 clock gating、可流水线化的关键路径、空闲算术块的 operand isolation。`[写]`
4. **默认权重**（用于加权 Δ 与优化决策）：`timing 0.7 / power 0.2 / area 0.1`，归一化到 1.0。`[门限]`

---

## 1. 时序 Performance（P0）

### 1.1 关键路径
- 组合逻辑深度超过 **15~20 级门延迟**（~1ns @ 先进工艺）必须拆分。`[写][门限]`
- 长 `if-else`/`case` 链超过 **8 级** 优先编码为优先级编码器或平衡 MUX 树。`[写][门限]`
- `case` 默认加 `default`（避免隐式锁存 + 不定态传播）。`[写][审]`
- **[门限·DC]** logic levels > 12 @ 100 MHz → 寄存器重平衡（retiming）。`[审]`
- **[门限·DC]** 任何 patch 使 WNS 恶化超过 **20 ps**（Δ_wns < −0.02 ns）→ 拒绝/回滚。`[审]`

### 1.2 流水线
- 乘法器/加法器/移位器之间插至少 **1 级寄存器**（紧耦合算术链除外）。`[写]`
- 流水线级数在模块头注释标注 `// Pipeline: N stages`。`[写][审]`
- 不同数据路径流水线深度必须**平衡**（balanced），防数据错位。`[写][审]`

### 1.3 时钟约束
- 每个模块声明目标频率 `// Target: clk @ F MHz`。`[写][审]`
- 多时钟域每条 CDC 路径标注 `// CDC: src_clk → dst_clk, sync_depth=N`。`[写][审]`

---

## 2. 功耗 Power（P1）

### 2.1 时钟门控（强制）
- 所有**可空闲**模块必须实现 clock gating，不可仅用寄存器使能替代。`[写][审]`
- 门控时钟由 CRM 统一管理，禁止模块内部自建门控单元。`[写][审]`
- 使能信号命名 `*_clken`（如 `phy_clken`）。`[写][审]`
- **[门限·DC]** clock gating efficiency 目标 **80% → 90%+**；识别无 enable 的 `always_ff` 寄存器组，补 DC 无法自动推断的使能条件。`[审]`

### 2.2 操作数隔离（推荐）
- 乘法器/DSP 空闲时输入操作数强制置零（阻无用翻转传播）。`[写]`
- 大位宽加法器（>32-bit）空闲时隔离输入。`[写][门限]`
- **[门限·DC]** operand isolation 只在 timing slack 不变时接受；目标：idle cycles > 50% 的乘除器。`[审]`

### 2.3 毛刺抑制
- 禁止组合逻辑反馈环（综合报 `combinational loop`）。`[写][审]`
- 跨域信号必须同步后再用，防亚稳态毛刺传入数据路径。`[写][审]`
- FSM 未用状态必须安全跳转（default → IDLE），禁止悬空。`[写][审]`

---

## 3. 面积 Area（P2）

### 3.1 资源共享
- 多路相同运算（乘/加）不同时刻使用 → 优先**时分复用**而非多实例。`[写]`
- 例外：时序关键路径上的运算允许独立实例化换性能。`[写]`
- **[门限·DC]** resource sharing 只在 timing slack 不变时接受；目标：重复算子实例。`[审]`

### 3.2 位宽约束
- 所有 `wire`/`reg` 声明**精确位宽**，禁止过宽通用位宽。`[写][审]`
- 常量用 `localparam` 而非 `define`。`[写][审]`
- 多级运算中间结果位宽逐步截断（Round/Sat），禁止无意义高位扩展。`[写][审]`

### 3.3 存储资源
- FIFO 深度 > **64** → SRAM 宏而非寄存器阵列。`[写][门限]`
- 寄存器阵列 > **256-bit** 总量 → 评估 SRAM 替代。`[写][门限]`
- 延迟线：深度 ≤16 用寄存器链，>16 用 SRAM + 地址管理。`[写][门限]`

---

## 4. 复位与时钟规范

### 4.1 复位
- 默认**异步复位、同步释放**（`always @(posedge clk or negedge rst_n)`）。`[写]`
- 低有效 `rst_n`/`nPhyRst`；高有效须注释 `// active high`。`[写][审]`
- 每个时钟域**独立**复位信号，禁止跨域共享。`[写][审]`

### 4.2 CDC
- 单 bit 控制信号 → 两级同步器（`ClkSyncSimple` / `reg [1:0] sync_ff`）。`[写][门限]`
- 多 bit 数据总线 → 异步 FIFO 或握手（`ClkSyncPulse`）。`[写]`
- CDC 路径注释说明同步方案与深度。`[写][审]`
- CDC 信号必须在下游第一级寄存器采样，**禁止**在组合逻辑中直接使用。`[写][审]`

---

## 5. FSM 编码

| 状态数 | 推荐编码 | 原因 |
|--------|---------|------|
| 2~4 | 二进制 | 面积最小 |
| 5~8 | 二进制 / one-hot | 按团队习惯 |
| 9+ | one-hot | 次态逻辑简单，时序优 |

- `default` 必须安全跳转到 IDLE。`[写][审]`

---

## 6. 数据路径规范

### 6.1 注释
- `// Latency: N cycles` — 本模块引入延迟。`[写][审]`
- `// Width: M-bit, Q format: QX.Y` — 定点格式。`[写][审]`
- `// Throughput: 1 sample/cycle` 或 `1 sample/N cycles`。`[写][审]`

### 6.2 饱合与舍入
- 位宽缩减必须用 `SatSigned`/`SatSymSigned` + `Round`（项目 DSP 库标准组件）。`[写][审]`
- 禁止直接截位 `data[N-1:M]` 而不加注释说明理由。`[写][审]`
- Round 默认四舍五入；截断须注释原因。`[写][审]`

---

## 7. 代码审查清单（逐项打勾）

```
□ 时钟域:  所有时钟来自 CRM？是否有门控时钟？是否有自建门控单元？
□ 复位域:  每个模块复位信号是否与其时钟域匹配？是否跨域共享复位？
□ CDC:     跨域信号是否同步？同步深度 ≥2？是否在组合逻辑中误用 CDC 信号？
□ 时序:    关键路径组合深度 ≤20 级门？logic levels ≤12 @100MHz？
           if-else/case 链 ≤8 级？case 有 default？
□ 流水线:  数据路径延迟是否平衡？关键路径是否拆分？流水线级数是否注释？
□ 位宽:    所有信号位宽精确？中间结果有溢出风险？是否有无意义高位扩展？
□ 锁存器:  所有条件分支完整赋值？（避免 latch 推断）
□ 空闲态:  模块空闲时是否 clock gating？(*_clken 信号)
           gating efficiency 是否 ≥80%（目标 90%+）？
□ 算术:    空闲乘法器/DSP 是否 operand isolation？重复算子是否可共享？
           大位宽加法器(>32b)空闲是否隔离？
□ 存储:    FIFO>64 / 寄存器阵>256b 是否用 SRAM？延迟线深度选择是否正确？
□ FSM:     default 是否安全跳转 IDLE？编码与状态数是否匹配？
□ 数据路径: Latency/Width/Throughput 是否注释？位宽缩减是否用 Sat+Round？
□ 门限回归: 本次改动是否使 WNS 恶化 >20ps？是否触碰 frozen_scope？
            （如可量化，对照 ppa-report.json 的 Δ_wns / gating_efficiency_pct）
□ 实例化:  是否有多余运算单元可共享？
```

---

## 8. 量化门限速查（审查/优化判定用）

| 指标 | 门限 | 动作 |
|------|------|------|
| 关键路径组合深度 | > 15~20 级门 | 拆分/流水线 `[写]` |
| logic levels @100MHz | > 12 | retiming `[审]` |
| if-else/case 链 | > 8 级 | 优先编码器/平衡 MUX `[写]` |
| WNS 恶化 | > 20 ps (Δ_wns < −0.02 ns) | 拒绝/回滚 `[审]` |
| clock gating efficiency | < 80% (目标 90%+) | 补 enable 条件 `[审]` |
| 乘除器 idle cycles | > 50% | operand isolation `[审]` |
| FIFO 深度 | > 64 | 用 SRAM `[写]` |
| 寄存器阵列 | > 256-bit | 评估 SRAM `[写]` |
| 延迟线深度 | > 16 | SRAM + 地址管理 `[写]` |
| 大位宽加法器隔离阈值 | > 32-bit | 空闲隔离输入 `[写]` |
| 加权 Δ 收敛带 | < 2.0% (连续 3 次) | 视为收敛 `[审]` |
| 早平台带 | < 1.0% (iter 1-2) | 升级用户 `[审]` |
| 默认权重 | timing 0.7 / power 0.2 / area 0.1 | 加权决策 `[门限]` |

---

## 9. 拒绝集（Reject Set，审查与优化共用）

以下任一触发 → 拒绝该改动 / 要求返工：
- 使 WNS 恶化超过 20 ps
- 产生推断锁存器（inferred latch）
- 触碰 `frozen_scope`（`rtl/common/**`、`rtl/pkg/**`、`rtl/intf/**`）
- 等价性检查 FAIL / smoke 回归 FAIL / timing 回归 > 20 ps

---

## 10. 输出与告知规范

- 关键信号旁注释位宽与用途。`[写]`
- 数据路径注释延迟 `// N-cycle latency`。`[写]`
- CDC 路径注释同步方案 `// CDC: clk_a → clk_b, 2-FF sync`。`[写]`
- 发现 PPA 可优化点时主动告知（如"此乘法器与 XX 模块功能相同，可共享"）。`[审]`

---

## 来源映射

| 本指南章节 | 来源 |
|-----------|------|
| §0 总原则 1-3、§1-6、§7、§10 | `feedback_ppa_rules.md`（定性规范 + 审查清单） |
| §0 总原则 3-4、§1.1 门限、§2.1 门限、§2.2 门限、§3.1 门限、§8 量化门限、§9 拒绝集 | `ppa-optimizer-dc-policy/SKILL.md`（timing-first 启发式 + 权重 + 收敛 + Reject Set） |