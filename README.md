# SimCondCompress

> Simulation-input-conditioned predictive compression for large-scale PALM microscale simulation data.

## 1. 项目名称

**SimCondCompress**

全称建议：

**SimCondCompress: Simulation-Input-Conditioned Compression for Large-Scale Scientific Simulation Data**

项目定位：面向科学数据管理与压缩的计算机研究项目。PALM 是首个验证场景，但项目的算法思想应尽量保持通用：利用数值模拟本来就需要保存的 **simulation input** 作为 side information，减少高分辨率 simulation output 中可预测的冗余，从而提高压缩效率。

在 PALM 场景中：

- 主要被压缩对象：**PALM 高分辨率输出数据**；
- 条件信息：**PALM Dynamic Driver + Static Driver（以及经论证后可能加入的其他输入）**；
- WRF 原始输出不是默认 side information。WRF4PALM 已将 WRF 信息转换为 PALM Dynamic Driver，因此首版方法应优先使用 PALM 真正消费的输入数据。

---

## 2. 项目介绍

高分辨率微气象模拟会产生大量多维浮点科学数据，例如：

\[
X(t,z,y,x)
\]

其中可能包含：

- \(u\), \(v\), \(w\)；
- potential temperature / temperature；
- humidity；
- pressure；
- turbulence-related variables；
- 其他 PALM 输出变量。

传统科学压缩器主要根据待压缩数组本身的空间、时间或数值相关性进行编码。

SimCondCompress 提出另一条路线：

> **数值模拟的输出由其输入驱动，因此输入数据本身包含关于输出的可预测信息。若这些输入本来就会被保存，则可以将其作为 decoder 可获得的 side information，用于条件式预测和残差压缩。**

PALM 的典型流程：

```text
WRF output
    |
 WRF4PALM
    |
    v
Dynamic Driver ----\
                    \
Static Driver -------+--> PALM --> Large PALM Output
                    /
Other PALM inputs --/
```

因此压缩目标不是 WRF，也不是 Driver，而是右侧的大规模 PALM Output。

---

## 3. 项目设计思想

### 3.1 基本方法

传统：

\[
C = Compress(X)
\]

其中 \(X\) 是 PALM 输出。

SimCondCompress：

\[
I=(D,S)
\]

其中：

- \(D\)：Dynamic Driver；
- \(S\)：Static Driver。

首先构建条件预测：

\[
\hat X = F_\theta(D,S)
\]

然后：

\[
R=X-\hat X
\]

最终压缩：

\[
C_R = Compress(R)
\]

解压：

\[
\hat X_{rec}=F_\theta(D,S)+Decompress(C_R)
\]

结构：

```text
Dynamic Driver ----\
                    \
                     > Conditional Predictor --> predicted PALM field
                    /                               |
Static Driver -----/                                |
                                                    v
PALM Output --------------------------------------- (-)
                                                    |
                                                    v
                                                 residual
                                                    |
                                                    v
                                       scientific compressor
                                                    |
                                                    v
                                                bitstream
```

### 3.2 关键假设

本项目必须通过实验验证，而不是预设以下假设成立：

> PALM 输入能够解释一部分 PALM 输出，使条件残差比原始 PALM 输出更容易压缩。

需要验证：

- residual entropy 是否下降；
- residual variance 是否下降；
- spatial/temporal predictability 是否提高；
- 在相同 error bound 下 compression ratio 是否提高；
- predictor 成本是否抵消压缩收益。

如果简单条件残差并没有压缩优势，应尽早停止或重新设计，不要强行堆神经网络。

### 3.3 为什么不是直接用 WRF

PALM 真正使用的中尺度条件通常已经经过 WRF4PALM 转换为 Dynamic Driver。

因此默认链路应为：

```text
Dynamic Driver + Static Driver
             |
             v
        compression side information
```

而不是：

```text
raw WRF output
             |
             v
        side information
```

只有实验表明原始 WRF 中仍存在 Dynamic Driver 丢失且对压缩有价值的信息时，才考虑引入 WRF。

### 3.4 项目创新的本质

项目不能只写成：

> “用 SZ3/ZFP 压缩 PALM 数据”。

这没有足够方法贡献。

真正的创新应围绕：

**Simulation-Input-Conditioned Predictive Compression**

成熟压缩器可作为后端：

```text
conditional predictor + residual transformation + SZ3/ZFP
```

首篇论文不必从零实现完整 entropy coder；可以重点创新：

- condition encoder；
- cross-scale / multi-source predictor；
- residual representation；
- variable-aware error allocation；
- adaptive predictor；
- lightweight compression framework。

---

## 4. 项目预期目标

### 最低可行目标（MVP）

1. 准备至少一组对应的 Dynamic Driver、Static Driver 和 PALM Output；
2. 建立直接压缩 baseline；
3. 建立最简单的 input-conditioned predictor；
4. 计算 residual；
5. 对比 direct compression、unconditional predictive compression 和 input-conditioned predictive compression；
6. 验证相同误差约束下 compression ratio 是否提升；
7. 测量 encode/decode overhead；
8. 建立完整、可逆的压缩/解压流程。

### 理想目标

- 多个 PALM case 泛化；
- 多种变量；
- 多个 error bounds；
- 一个明确的新型 condition-aware predictor；
- 在相同质量约束下稳定优于现有直接压缩 baseline；
- compression gain 大于额外 predictor 存储与计算开销；
- 方法能抽象为不限于 PALM 的 simulation-aware compression framework。

---

## 5. 项目实现路径

### Phase 0：数据关系确认

Codex 首先需要确认真实数据：

- Dynamic Driver 文件结构；
- Static Driver 文件结构；
- PALM Output 文件结构；
- 三者坐标系；
- 时间对应关系；
- 水平/垂直分辨率；
- 可共同对齐的变量；
- Driver 中哪些变量真正影响目标 PALM 输出；
- PALM Output 哪些变量数据量最大、最值得压缩。

输出文档：`docs/data_relationship.md`

### Phase 1：建立 direct-compression baseline

优先测试成熟方案：

- lossless baseline；
- zstd/gzip（用于参考）；
- ZFP；
- SZ/SZ3；
- 其他可稳定复现的 scientific compressor。

必须统一：

- dtype；
- chunk；
- error bound；
- I/O 范围；
- timing method。

主要指标：

- Compression Ratio (CR)；
- Bits Per Value (BPV)；
- encode throughput；
- decode throughput；
- max absolute error；
- RMSE；
- PSNR（如适用）。

### Phase 2：最小可行性实验

**先不要 DL。**

构造简单 predictor：

- spatial interpolation；
- coarse-field interpolation；
- linear regression；
- previous-state / climatological baseline（若合理）；
- Dynamic Driver only；
- Static Driver only；
- Dynamic + Static。

得到：

\[
R=X-\hat X
\]

直接比较：

```text
Compress(X)
vs
Compress(R)
```

如果 residual compression 没有明显收益，需要先解释原因。

### Phase 3：统计分析

比较原场和 residual：

- variance；
- histogram；
- entropy proxy；
- spatial autocorrelation；
- temporal autocorrelation；
- frequency spectrum（若有必要）。

目标是回答：

> 条件 predictor 到底删除了什么冗余？

### Phase 4：DL/ML 条件预测器

当 Phase 2 证明方向可行后，再开发网络。

推荐从轻到重：

1. linear / tree-based baseline；
2. MLP；
3. CNN；
4. U-Net / residual CNN；
5. 多分支 encoder。

可能的结构：

```text
Dynamic Driver --> Dynamic Encoder ----\
                                        \
                                         > Fusion --> Predictor --> X_hat
                                        /
Static Driver ----> Static Encoder ----/
```

Static branch 可编码 terrain、building、land-use 和 surface-related static fields；Dynamic branch 编码与目标时间对应的驱动信息。

### Phase 5：Compression Backend

优先使用成熟 compressor，不要同时把 predictor 和 entropy coder 都做成全新算法。

候选：

```text
residual -> SZ3
residual -> ZFP
residual -> custom quantization + entropy coding
```

只有在论文需要更高创新度时，再考虑自定义 coding backend。

### Phase 6：Variable-Aware Compression

针对不同变量设计不同误差预算：

\[
\epsilon_u,\epsilon_v,\epsilon_w,\epsilon_T...
\]

研究：

\[
\min Storage
\]

subject to：

\[
Quality_i \ge Q_i
\]

这是一个很适合作为第二创新点的方向。

### Phase 7：完整 codec

最终必须有真正的：

```text
encode(...)
decode(...)
```

并明确 decoder 需要哪些 side information。

需要计入：

- predictor model size；
- side metadata；
- residual bitstream；
- decoding overhead。

---

## 6. 项目论文方向

### 6.1 建议论文标题

首选 working title：

**SimCondCompress: Simulation-Input-Conditioned Predictive Compression for Large-Scale Microscale Simulation Data**

备选：

- **Simulation-Aware Predictive Compression for High-Resolution Scientific Data**
- **Exploiting Simulation Inputs for Conditional Compression of Microscale Atmospheric Data**
- **Input-Conditioned Residual Compression for Large-Scale Scientific Simulations**

若最终方法具有跨领域验证，标题中可弱化 PALM；若只做 PALM，则标题应明确 microscale/PALM 场景。

### 6.2 论文痛点

论文应从科学数据管理角度提出问题：

1. 高分辨率数值模拟产生大量多维浮点输出；
2. 存储、传输、后处理和 I/O 成为计算流程中的重要成本；
3. 通用/传统 scientific compressors 主要利用输出本身的统计相关性；
4. 对确定性/受控数值模拟而言，simulation input 本身包含关于 output 的先验信息；
5. 这些输入往往本来就需要保存，因此可以作为低额外存储成本的 decoder side information；
6. 现有直接压缩没有充分利用 simulation input–output redundancy。

### 6.3 预期贡献

建议控制为三个贡献：

1. **Problem formulation**  
   提出 simulation-input-conditioned scientific compression，将数值模拟输入作为 side information 辅助输出压缩。

2. **Conditional predictive compression method**  
   设计面向 Dynamic + Static 多源条件的轻量预测器，将 output 转换为更易压缩的 residual representation。

3. **Comprehensive PALM evaluation**  
   在高分辨率微气象数据上，从 compression ratio、error、throughput、model overhead 和泛化能力等方面系统验证。

如果最终还做 variable-aware error allocation，可将其纳入第二贡献，而不是堆成四五个零散贡献。

### 6.4 必做实验

#### Experiment 1：Direct Compression Baselines

至少：lossless baseline、ZFP、SZ/SZ3 和其他确定可复现 baseline。对多个 \(\epsilon\) 测试 compression-quality curve。

#### Experiment 2：核心对比

```text
Direct compression
Unconditional predictor + compression
Dynamic-only conditional predictor + compression
Static-only conditional predictor + compression
Dynamic + Static conditional predictor + compression
Proposed
```

这是论文最关键的一组。

#### Experiment 3：Compression Ratio vs Error Bound

画 \(CR(\epsilon)\) 与 \(BPV(\epsilon)\)，保证所有方法处在可比较误差约束下。

#### Experiment 4：Predictor Ablation

根据模型设计：

- no static branch；
- no dynamic branch；
- no fusion block；
- no residual learning；
- lightweight vs full model。

#### Experiment 5：Variable Generalization

至少测试若干高价值变量：

- \(u\)；
- \(v\)；
- \(w\)；
- potential temperature / temperature。

不要默认所有变量都能获得同等收益。

#### Experiment 6：Case Generalization

训练/调参 case 与测试 case 分开，至少考虑 different time period、different meteorological forcing、different urban morphology。

#### Experiment 7：Overhead

报告：

- predictor inference time；
- compressor encode time；
- decode time；
- total encode throughput；
- total decode throughput；
- model file size；
- metadata size；
- peak memory。

必须证明“压得更多”不是靠极高计算开销换来的。

#### Experiment 8：Residual Analysis

展示 original PALM field、conditional prediction、residual 和 reconstructed field，并量化 variance change、entropy proxy change、spectrum/correlation change（按需要）。

#### Experiment 9：Downstream Scientific Quality

至少选择一个简单下游分析，验证压缩重建数据不会严重改变主要统计结论，例如 mean、variance、percentile、spatial pattern、derived wind-speed quantity。

目的不是写气象论文，而是证明压缩后的数据仍具有科学可用性。

### 6.5 必须避免的问题

- 只比较文件大小，不统一误差条件；
- 忽略 predictor model size；
- decoder 使用 encoder 才有、实际无法获得的信息；
- 把 raw WRF 当 side information，却没有解释为何不用 PALM Dynamic Driver；
- DL predictor 比直接压缩慢几个数量级；
- 训练测试时间/空间严重泄漏；
- 只做一个变量和一个 case；
- 直接把现有 compressor 套在 residual 上却没有方法贡献和机制分析。

---

## 7. 推荐项目架构

```text
SimCondCompress/
├── README.md
├── AGENTS.md
├── configs/
├── docs/
│   ├── data_relationship.md
│   ├── compression_baselines.md
│   └── experiment_plan.md
├── data/
│   ├── README.md
│   ├── drivers/
│   ├── palm_outputs/
│   ├── aligned/
│   └── splits/
├── src/
│   ├── io/
│   ├── alignment/
│   ├── predictors/
│   ├── compressors/
│   ├── codec/
│   ├── metrics/
│   └── evaluation/
├── scripts/
│   ├── inspect_data/
│   ├── build_dataset/
│   ├── benchmark_baselines/
│   ├── train_predictor/
│   └── evaluate_codec/
├── tests/
└── results/
```

大型 NetCDF 和模型 checkpoint 默认不得提交 Git。

---

## 8. Codex 开发约定

1. 先确认真实 PALM Driver / Output 数据结构，再写 predictor。
2. 默认压缩对象是 PALM Output。
3. 默认 side information 是 PALM Dynamic + Static Driver。
4. Raw WRF 只有在实验证明有额外价值时才加入。
5. Phase 2 前禁止先做复杂 DL。
6. 所有 baseline 必须在统一 dtype、chunk、error bound 下测试。
7. compression ratio 必须计入必要 metadata。
8. 如果 decoder 需要 neural model，model size 必须计入系统成本讨论。
9. 所有实验输出保存配置、commit、环境和随机种子。
10. dataset split 按 case/time/scene 设计，避免泄漏。
11. 不要为了提高 CR 牺牲 error-bound 公平性。
12. 算法最终必须能形成真实 encode/decode 闭环。

---

## 9. Go / No-Go 判断

### Go / No-Go 1：简单 residual 是否有效

比较：

\[
Compress(X)
\]

与：

\[
Compress(X-\hat X_{simple})
\]

若后者在公平误差条件下完全没有优势，应先分析而不是直接上 DL。

### Go / No-Go 2：条件信息是否真的有增益

必须证明：

\[
Dynamic+Static
\]

优于：

\[
Output-only\ predictor
\]

否则论文的 input-conditioned 核心假设不成立。

### Go / No-Go 3：系统总成本

如果 saved storage / I/O benefit 明显小于 prediction + encoding + model overhead，则当前方案不适合作为 practical compressor。

---

## 10. 当前第一批任务

1. 获取一组完整 PALM case 数据；
2. 列出 Dynamic Driver、Static Driver、Output 的变量与 shape；
3. 建立时空对齐脚本；
4. 选择第一批目标变量；
5. 跑 direct compression baseline；
6. 实现一个无 DL 的简单 conditional predictor；
7. 比较 original 与 residual 的压缩性；
8. 只有验证有正向结果后，再进入神经网络设计。

> **当前最重要的实验不是训练网络，而是验证“PALM simulation inputs 能否作为有效 side information 提高 output compression”。**
