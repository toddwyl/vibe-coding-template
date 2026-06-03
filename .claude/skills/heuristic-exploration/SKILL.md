---
name: heuristic-exploration
description: 启发式探索 / 启发式学习 / heuristic exploration / heuristic search —— 在固定评估口径下迭代搜索更优解：诊断弱点、提出可解释假设、修改单一目标程序、训练+验证两段门禁评估、决定是否接受候选。适用于任何有固定评估器、追求可度量改进的工程问题（性能 / 质量 / 转化 / 错误率 / 算法参数等）。当用户提及"启发式探索"、"启发式学习"、"HL 循环"、"参数搜索"、"调参"、"在固定评估器下找更优解"时激活。
---

# Heuristic Exploration (HL)

固定评估口径下的、假设驱动的迭代搜索。每一轮：诊断弱点 → 提出假设 → 修改目标程序 → 训练集评估 → 验证集评估 → 回放 → 决策 → 压缩。

灵感来源：Jiayi Weng 的「启发式探索」（*Learning Beyond Gradients*）与 Andrej Karpathy 的「auto-research」（固定评估器 + 单一可编辑程序）。

> 本 skill 是**栈无关模板**。带 `<占位>` 处落地时替换成你项目的真实评估命令、目标程序、评分公式与门禁阈值。配套设计说明见仓库 `docs/design/heuristic-exploration-framework.md`。

## 何时使用

- 在固定评估器下改进某个标量指标（score / 性能 / 转化率 / 错误率 / Sharpe……）
- 诊断方案为何表现不佳，并定位是哪一环导致
- 判断一次参数/规则改动是真正的改进还是过拟合
- 跑带 artifact 的评估以做归因分析

## 核心循环

```
Probe → Diagnose → Propose → Patch → Evaluate(train) → Validate(validation) → Replay → Decide → Compress
```

1. **Probe**：在训练集上跑固定评估器（带 artifact），取得基线指标与归因数据
2. **Diagnose**：分析 artifact，找出可解释的失败模式（不是数据挖掘）
3. **Propose**：提出**单一**假设，且必须有领域逻辑支撑
4. **Patch**：只修改唯一的目标程序文件 `<src/target_program.ext>`
5. **Evaluate (train)**：训练集评估，对比基线
6. **Validate (validation)**：验证集评估，检查泛化
7. **Replay**：用 golden case 确认既有约束/能力未被破坏
8. **Decide**：两段门禁（训练门 + 验证门，见下）
9. **Compress**：移除零触发 / 负贡献规则

## 两段验收门禁（强制）

阈值为示例，落地时按项目改写。`<primary>` 为单一主决策指标（如 Sharpe / Sortino / 准确率 / 延迟……）。

### 第一段：训练集门

候选必须**全部**满足：

| 指标 | 要求 |
|------|------|
| score（`<primary>`） | 严格更优 |
| 关键指标 A | >= 基线 - `<容忍>` |
| 关键指标 B | >= 基线 - `<容忍>` |
| 风险/代价指标 | <= 基线 + `<容忍>` |
| 有效样本量 | >= `<下限>` |

`<primary>` 是主决策指标，其余指标设容忍带以允许合理权衡。若 `<primary>` 提升但某指标跌出容忍带 → 拒绝。

### 第二段：验证集门（泛化检查）

通过训练门后，候选还必须在验证集上满足：

| 指标 | 要求 |
|------|------|
| score（`<primary>`） | >= 验证基线（不退化） |
| 关键指标 | >= 基线 - `<容忍>` |
| 风险/代价指标 | <= 基线 + `<容忍>` |
| 有效样本量 | >= `<验证下限>` |

任一验证指标失败 → 拒绝。只在训练集改进、验证集未确认 = 疑似过拟合。

### 泛化健康指标

除通过/失败外，监控训练与验证的背离作为过拟合信号：

| 指标 | 健康 | 警告 | 拒绝 |
|------|------|------|------|
| train score − validation score | 小 | 中 | 大 |
| train / validation 关键指标比值 | ≈1 | 偏离 | 严重偏离 |

落到「拒绝」区即使硬门禁都过也判失败——train/validation 背离即过拟合。处于「警告」区可继续，但必须在 trial 记录中标记。

## 评分公式

```
score = <单一可比标量，如 Sortino / Sharpe / 准确率 / -延迟>
```

优先选用**标准、无量纲、无任意权重系数**的指标，便于排序与跨轮比较。避免自造的多项加权公式（权重本身就是过拟合面，且易重复计入同一信号）。score 从评估器产物（如 `data/<results>.csv`）按固定公式计算，公式一旦固定不得更改。

## 反过拟合规则（强制）

### 1. 禁止在连续变量上挖窄坑

**禁止**：在连续信号变量（阈值、比率、分数）上挖 1~2 点宽的离散死区。

```
# ❌ 过拟合：为什么是 57~58 而不是 56~57？无任何解释
DEAD_ZONE_MIN = 57.0
DEAD_ZONE_MAX = 58.0

# ✅ 可接受：有明确含义的连续区间
DEAD_ZONE_MIN = 60.0   # "60~66 = <可解释的语义区间>"
DEAD_ZONE_MAX = 66.0
```

**规则**：过滤必须是 (a) 有领域含义的连续区间，或 (b) 规则级别的开关；不得出现精确到个位数的碎片化过滤。

### 2. 每个改动都要有领域逻辑

| 改动 | 领域逻辑 | 结论 |
|------|---------|------|
| 移除某条规则 | 该信号实际是强确认信号，不应被排除 | ✅ |
| 阈值 2.2→2.15 | 该档信号被不必要地排除了 | ✅ |
| 某 1 点宽死区 | 说不出为什么偏偏是这一点 | ❌ |

### 3. 禁止降级数据源 / 评估口径

- 必须使用固定数据源与环境；指定数据源不可用时 → 失败并报告，**不得静默回退**到次级数据
- 本地 mock / 占位数据不得用于得出正式结论

### 4. 禁止使用未来信息

- 任何决策只能使用决策时点已可得的信息
- 时序问题尤其注意：不要用同期未完成/未来的观测来过滤当前决策

## 训练 / 验证切分

评估器应支持确定性的数据切分，做 train/validation 评估。

### 切分参数（示例）

```json
{
  "validation_fraction": 0.3333333333333333,
  "split_seed": "<固定整数 seed>"
}
```

样本按 seed 洗牌后切分为 2/3 训练 + 1/3 验证。切分必须**确定性**——同一 seed 永远得到同一划分。

### 各切分的角色

| 切分 | 角色 | 何时用 |
|------|------|--------|
| **训练（2/3）** | 主优化目标 | 每个 trial |
| **验证（1/3）** | 泛化检查 | 每个通过训练门的 trial |
| **内验证** | patience/min_delta 早停控制 | 可选，多轮搜索时 |
| **最终 holdout** | 部署前确认 | 仅一次，候选冻结后 |

### 切分纪律（强制）

1. **训练集**：搜索期自由使用，patience/min_delta 可跟踪训练进度
2. **验证集**：每个 trial 都评估，但**绝不用于指导搜索方向**——可以观察它退化并据此拒绝过拟合候选，但不得调参去最大化验证 score（那等于把它变成第二个训练集）
3. **内验证集**：若用 patience/min_delta 早停，run 开始前声明一个**独立**的内验证 seed，不要复用主验证 seed
4. **最终 holdout**：候选冻结后仅跑一次；若 holdout 输给生产基线，无论 train/validation score 如何都不得部署

### Patience 与 Min Delta（训练控制）

多轮搜索中，patience 控制何时停止某个探索方向：

```json
{ "validation_patience": 5, "validation_min_delta": 0.02, "validation_metric": "score" }
```

每个 trial 的状态机：

| 条件 | 状态 | 动作 |
|------|------|------|
| `score >= best + min_delta` | `improved` | 更新 best，停滞计数清零 |
| `best - min_delta <= score < best + min_delta` | `within_tolerance` | 停滞 +1 |
| `score < best - min_delta` | `degraded` | 停滞 +1 |

停滞达到 patience → 停止该方向，保留 best 候选。这些参数**必须在 run 开始前写入 `run_config.json`**，看到结果后再改是禁止的。

## 评估环境（示例）

```bash
# 固定环境变量（按项目填实；勿把真实路径/密钥写进仓库）
export <DATA_ROOT>=<path>

# Step 1: Probe 基线 —— 训练集，带 artifact
<your evaluator command> --artifacts --hl-run-id <run_id> --split train

# Step 2: Probe 基线 —— 验证集
<your evaluator command> --hl-run-id <run_id> --split validation

# Step 3: Patch 后 —— 训练 + 验证一起评估
<your evaluator command> --artifacts --hl-run-id <run_id> --split both

# Step 4: Review run（确认两个切分上可复现）
<your evaluator command> --hl-run-id <run_id>-review --split both
```

## 归因分析

带 `--artifacts` 跑完后，分析产物（示例为 CSV，按项目而定）做可解释归因：

| 产物 | 用于 |
|------|------|
| `<events>.csv` | 按失败原因/阶段拆分贡献 |
| `<windows>.csv` | 定位最差的窗口/分段 |
| `<attribution>.csv` | 按类别聚合的统计 |

通用分析模式：按「失败原因 / 分桶」分组，看 count、均值、总贡献、胜率，从中提炼**可解释**的失败模式，再据此提出下一条假设。

## 可编辑边界（仅限目标程序）

只允许修改唯一目标程序 `<src/target_program.ext>` 中显式声明的可调项（常量 / 规则开关 / 阈值）。

**不可修改**：评估器、引擎、数据源、评分公式、基线加载逻辑、固定配置。改动若发生在评估口径上，分数即不可比。

## Run 目录结构

```
data/hl_runs/<run_id>/
  run_config.json      # 评估配置（必须含 split seed、patience、min_delta、基线 score）
  hypotheses.jsonl     # 假设账本
  trials.jsonl         # trial 记录：训练 + 验证指标 + 决策
  summary.csv          # trial 汇总表（含泛化健康）
  artifacts/           # 归因产物（若 --artifacts）
```

`run_config.json` 必含字段（示例）：

```json
{
  "start": "<范围起>",
  "end": "<范围止>",
  "validation_fraction": 0.3333333333333333,
  "validation_split_seed": "<seed>",
  "inner_validation_seed": null,
  "validation_patience": 5,
  "validation_min_delta": 0.02,
  "validation_metric": "score",
  "baseline_train_score": null,
  "baseline_validation_score": null
}
```

`trials.jsonl` 每条 trial 必含（示例）：

```json
{
  "trial_id": "T001",
  "train_metrics":      { "score": 0.0, "...": 0.0, "sample_count": 0 },
  "validation_metrics": { "score": 0.0, "...": 0.0, "sample_count": 0 },
  "generalization_health": { "score_gap": 0.0, "status": "healthy" },
  "train_gate": "pass",
  "validation_gate": "pass",
  "decision": "accept_for_review"
}
```

## 常见错误

| 错误 | 纠正 |
|------|------|
| 只在全量上评估（无切分） | HL trial 始终用 train/validation 切分 |
| 仅凭训练 score 接受 | 必须同时过训练门 + 验证门 |
| 调参去最大化验证 score | 验证集只用于检查，不用于优化——否则即数据泄漏 |
| 在 worktree 改但评估器读的是主工程文件 | 把改动落到评估器实际读取的目标程序文件 |
| 忘记 `--hl-run-id` | 始终设置以便溯源 |
| 候选只提升 score 就接受 | 训练集所有门禁指标都要严格满足，验证门也要过 |
| 加窄死区过滤 | 只用有领域含义的连续区间 |
| 用次级/mock 数据下正式结论 | 必须用固定的正式数据源与环境 |
| 改了评估器或引擎 | 只改目标程序的可调项 |
| 不跑 review run | 始终用独立 review run 在两个切分上确认复现 |
| 复用主验证 seed 做 patience | patience 跟踪用独立的内验证 seed |
| 看到结果后改 patience/min_delta | 这些必须在 run 开始前固定在 run_config.json |
| train/validation 背离大 | 这就是过拟合——即使两个门单独都过也要拒绝 |

## 过拟合失败案例（模式，非真实数值）

一个典型的被拒候选：在连续信号变量上加了几个 1 点宽的窄死区，训练 score 大幅跳升、训练胜率/回撤都好看。拒绝理由：

1. 说不出那几个特定 1 点区间为何是坏的——无领域解释
2. 1 点带宽意味着任何环境微小变化都会使其失效
3. 碎片化过滤摧毁了原有连续区间的可解释性
4. score 跳升来自排除极小噪声 → 样本外不稳定
5. **泛化失败**：这类窄过滤几乎必然过不了验证门——被排除的点正是训练集的噪声假象

对照：用 2 处有充分领域理由的最小改动、且训练集全部指标严格改善的候选才是健康的。两段门禁的价值，就是在浪费时间争论前，于验证门（或泛化健康检查）就拦下这类候选。

## 完整工作流示例

```
1. 建 run 目录，写 run_config.json（含 split seed、patience、min_delta）
2. Probe 基线（train，带 artifact），记录 baseline_train_score
3. Probe 基线（validation），记录 baseline_validation_score
4. Diagnose：分析 artifacts 归因
5. Propose：提出带领域逻辑的单一假设
6. Patch：改目标程序的可调项
7. Evaluate：train + validation 一起评估
8. 检查：训练门全过？验证门全过？泛化健康在健康区？
9. 全过 → 跑独立 review run 确认复现
10. review 通过 → accept_for_review
11. 部署前跑一次最终 holdout（仅一次）
```
