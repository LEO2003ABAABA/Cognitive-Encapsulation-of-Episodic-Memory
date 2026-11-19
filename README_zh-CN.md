# Boundary anticipation and event memory: OSF data and analysis code

## 项目简介

本仓库包含论文中实验 1-5 的分析数据、Jupyter Notebook、统计结果与可视化输出。研究考察“可预期的事件边界”是否改变序列信息的记忆组织，并将该问题从图片序列推广到文本、视频、fMRI 和大语言模型的上下文检索。

本 README 根据当前文件夹内容以及论文方法部分整理，覆盖以下目录：

- `exp1_image`：图片序列与时间顺序记忆（Experiment 1A/1B）
- `exp2_context`：中文文本叙事自由回忆（Experiment 2）
- `exp3_video`：连续视频叙事自由回忆（Experiment 3）
- `exp4_fmri`：fMRI 行为、时序与表征分析（Experiment 4）
- `exp5_llm`：大语言模型长上下文键值检索（Experiment 5）


## 仓库结构

```text
osf/
├── README.md
├── requirements.txt
├── exp1_image/
│   ├── pictures/                 # 96 张正式实验图片
│   ├── *.csv                     # 行为数据与可记忆性分数
│   ├── *.ipynb                   # TOM、曲线拟合与可记忆性分析
│   ├── statisticdata/            # 汇总统计结果
│   ├── visualization/            # PNG 图
│   └── visualization_pdf/        # PDF 图
├── exp2_context/
│   ├── Contextdata/              # 自由回忆文本数据
│   ├── *.csv                     # 语义相似度与语义中心性数据
│   └── *.ipynb                   # 文本嵌入、行为和回归分析
├── exp3_video/
│   ├── contextdata/              # 视频事件标注/回忆相关材料
│   ├── contextcentralitypreprocess/
│   ├── *.csv                     # 10 个时间 bin 的回忆与中心性数据
│   └── *.ipynb                   # 嵌入、行为和回归分析
├── exp4_fmri/
│   ├── 01_behavior/
│   ├── 02_HMM/
│   ├── 03_representationstability&generility/
│   ├── 04_temporalPCA/
│   │   ├── 04_1_temporalPCA_roi1/
│   │   ├── 04_2_hippo/
│   │   └── 04_3_pmc/
│   ├── 05_ERS/
│   │   ├── 05_ERS_hippo/
│   │   ├── 05_pmc/
│   │   └── 05_roi1/
│   ├── 06_geometryrepresentation/
│   └── fMRI_data/                # 已提取的 ROI 时序 .npy 数据
└── exp5_llm/
    ├── Experients/               # 数据生成与模型调用 notebook（保留原拼写）
    ├── *_raw_data.csv            # 已汇总的准确率数据
    ├── 01-06_*.ipynb             # 统计与绘图分析
    ├── statisticdata/
    ├── visualization/
    └── visualization_pdf/
```

各实验目录通常遵循同一组织方式：输入/中间数据位于目录顶层或专门的数据子目录，统计表位于 `statisticdata`，位图位于 `visualization`，矢量图位于 `visualization_pdf`。

## 实验设计与分析概览

### Experiment 1：图片序列和时间顺序记忆

Experiment 1A 为被试内设计，Experiment 1B 为被试间设计。编码阶段包含 3 个事件块，每块 16 张图片。提示条件在每个项目之前显示当前事件中剩余图片数量；无提示条件显示视觉形式匹配但不含倒计时信息的提示。检索阶段共 45 个时间顺序记忆（temporal order memory, TOM）试次，每个试次呈现编码时相隔两个项目的一对图片，参与者判断哪张图片出现得更早。

分析仅保留事件内配对，并按较早图片在 16 项事件中的位置聚合准确率；因此共有 13 个可比较位置。Experiment 1A 使用配对样本检验，Experiment 1B 使用独立样本检验。序列位置曲线进一步比较二次函数和对数函数，并以 AIC 选择模型。

主要文件：

| 文件 | 作用 |
| --- | --- |
| `Exp 1a_Accuracy of temporal order memory test.csv` | Experiment 1A 全样本、13 个位置的 TOM 准确率 |
| `Exp 1a_Used Prompts.csv` | Experiment 1A 按是否报告使用提示筛选的数据 |
| `Exp 1b between design.csv` | Experiment 1B 被试间设计的 TOM 数据 |
| `Exp 1b useprompt.csv` | Experiment 1B 提示使用相关子样本 |
| `resmem_scores_all.csv` | 96 张图片的类别与 ResMem 可记忆性分数 |
| `resmem_scores_summary.csv` | 六类正式图片的可记忆性汇总 |
| `01_memorability.ipynb` | 图片可记忆性同质性与组间 ANOVA |
| `01_Exp1a_AccofTomtest.ipynb` | Experiment 1A 逐位置统计与绘图 |
| `01_Exp1b_AccofTomtest.ipynb` | Experiment 1B 逐位置统计与绘图 |
| `02_Exp1a_curvefit.ipynb` | Experiment 1A 二次/对数曲线拟合 |
| `02_Exp1b_curvefit.ipynb` | Experiment 1B 二次/对数曲线拟合 |

原始宽表的前两行共同构成分组/被试信息，`withprompt` 和 `withoutprompt` 分别表示提示和无提示条件。读取方式以 notebook 中的参数为准，不建议直接让数据软件自动推断单行表头。

### Experiment 2：文本叙事自由回忆

96 名参与者随机进入提示组或无提示组（每组 48 人）。材料包括 1 篇练习故事和 3 篇正式中文故事；每篇正式故事包含 16 个句子。提示组在逐句阅读时看到反映故事相对进度的进度条，无提示组不显示进度信息。阅读后，参与者自由回忆随机指定的一篇故事。

每个原始句子和回忆句子使用 `shibing624/text2vec-base-chinese` 转换为 768 维向量。对每个原始句子，计算其与全部回忆句子的 Spearman 相关，并以最大相关作为该位置的回忆保真度。语义中心性定义为一个句子与同一故事其他句子的平均相似度。

主要文件与建议顺序：

1. `01_Exp2_semanticsimilarity_with.ipynb`：计算提示组语义相似度。
2. `01_Exp2_semanticsimilarity_without.ipynb`：计算无提示组语义相似度。
3. `02_Exp2_freerecallperformance.ipynb`：16 个位置的组间比较与绘图。
4. `03_Exp2_contextcentrality.ipynb`：语义中心性预测回忆保真度的线性回归。

数据说明：

- `Contextdata/Exp2_Freerecall_withprompt.csv` 与 `...withoutprompt.csv` 的字段为 `subjectID`、`number`、`practice`、`test`。
- `Exp2_semanticsimilarity.csv` 为 16 个句子位置 × 被试的宽表。
- `Exp2_semanticcentrality.csv` 保存三篇正式故事的句子中心性。
- `Exp2_similarity&centrality_with.csv` 和 `...without.csv` 保存用于回归的 `Semantic Centraility`（原文件拼写）与 `Semantic similarity`。

首次运行语义嵌入 notebook 时需要联网下载 Hugging Face 模型；模型文件不包含在仓库中。

### Experiment 3：连续视频叙事自由回忆

114 名参与者随机进入提示组或无提示组（每组 57 人）。参与者观看由 *A Single Life*、*The Black Hole* 和 *Post It Love* 拼接而成的 421 秒连续视频。提示组在每个短片下方看到独立的实时进度条。观看后，参与者自由回忆随机指定的一部短片。

三部短片分别包含 30、33 和 25 个参考事件片段。每个片段根据起止时间的中点分配到 10 个等时长 bin；回忆保真度采用 Experiment 2 的文本嵌入流程，并在 bin 内平均。语义中心性也先按片段计算，再聚合到 10 个 bin。

主要文件与建议顺序：

1. `01_Exp3_video_with.ipynb`：提示组视频回忆语义相似度。
2. `01_Exp3_video_without.ipynb`：无提示组视频回忆语义相似度。
3. `contextcentralitypreprocess/contextcentrality_tobins.ipynb`：将三部短片的中心性表聚合到 10 个 bin。
4. `02_Exp3_freerecallperformance.ipynb`：10 个 bin 的组间比较。
5. `03_Exp3_semanticcentrality.ipynb`：bin 水平的语义中心性回归。

`contextcentralitypreprocess` 中的三个 `.xlsx` 文件是第 3 步的输入；`Exp3_contextcentrality_bins.csv` 是其输出。`Exp3 semanticsimilarity_bin.csv` 是 10 个 bin × 被试的宽表。

### Experiment 4：fMRI 实验

Experiment 4 共 60 名参与者，提示组与无提示组各 30 人。扫描内 TOM 任务沿用 Experiment 1 的结构：编码阶段为 3 × 16 个项目，检索阶段为 45 个配对试次。编码时每个项目对应 6 秒的试次结构，功能像 TR 为 1 秒。

论文方法中的预处理使用 MATLAB/SPM12：时间层校正、realign/unwarp、T1 配准与分割、MNI 标准化至 2 mm 各向同性体素、8 mm FWHM 平滑。后续 ROI 时序提取和分析使用 Python；仓库提供的是已提取的 ROI 数组，因此复现仓库内主要分析不要求重新运行 SPM12。

ROI：

- `roi1`：任务定义的 10 mm 球形功能 ROI，515 voxels。
- `hippocampus` / `hippo`：AAL 双侧海马，1,878 voxels。
- `pmc`：Schaefer-400 图谱定义的双侧后内侧皮层，3,029 voxels。
- `evc`：Schaefer-400 图谱定义的双侧早期视觉皮层，3,302 voxels。

`fMRI_data` 中数组均为 `float64`：

| 文件模式 | 数组形状 | 含义 |
| --- | --- | --- |
| `{with,without}_roi1_series.npy` | `(30, 288, 515)` | 30 人 × 48 项 × 6 TR × ROI1 voxels |
| `{with,without}_hippocampus_series.npy` | `(30, 288, 1878)` | 编码期海马时序 |
| `{with,without}_pmc_series.npy` | `(30, 288, 3029)` | 编码期 PMC 时序 |
| `{with,without}_evc_series.npy` | `(30, 288, 3302)` | 编码期 EVC 时序 |
| `{with,without}_roi1_retrieval.npy` | `(30, 270, 515)` | 30 人 × 45 检索试次 × 6 TR × ROI1 voxels |
| `{with,without}_hippo_retrieval.npy` | `(30, 270, 1878)` | 检索期海马时序 |
| `{with,without}_pmc_retrieval.npy` | `(30, 270, 3029)` | 检索期 PMC 时序 |

其中 `with` = End_signaled，`without` = End_unsignaled。

分析模块：

| 目录 | 分析内容 | 建议入口 |
| --- | --- | --- |
| `01_behavior` | fMRI 样本的 TOM 位置效应与曲线拟合 | `01_1_...` → `01_2_...` |
| `02_HMM` | 海马事件分段，搜索 `k = 2...48`，以 WvsA 评价；含组共享 LOOCV | `02_1_...` → 两个 visualization notebook |
| `03_representationstability&generility` | 16 个同位置配置与 onset-offset 配置的被试内稳定性和 pISC | `03_01_...`、`03_02_pISC.IPYNB` |
| `04_temporalPCA/04_1_temporalPCA_roi1` | 功能 ROI 的 6-TR tPCA、边界效应和行为回归 | 按 `04_01` → `04_04` |
| `04_temporalPCA/04_2_hippo` | 海马的同类 tPCA 分析 | 按 `04_01` → `04_04` |
| `04_temporalPCA/04_3_pmc` | PMC 的同类 tPCA 分析 | 按 `04_01` → `04_04` |
| `05_ERS/05_ERS_hippo` | 海马编码-检索相似性及 6 × 6 时间矩阵 | `05_01` → `05_02` |
| `05_ERS/05_pmc` | PMC 编码-检索相似性及 6 × 6 时间矩阵 | `05_01` → `05_02` |
| `05_ERS/05_roi1` | 功能 ROI 编码-检索相似性及 6 × 6 时间矩阵 | `05_01` → `05_02` |
| `06_geometryrepresentation` | ESA/ESR 参数化表征几何、参数恢复、置换检验和几何示意图 | `06_01`；`06_02` / `06_03`；`geometryvisualization.ipynb` |

tPCA 将每个编码项目刺激开始后 4 秒起的 6 TR 窗口作为分析单位。边界项目为 1、16、17、32、33 和 48，其余为非边界项目。

表征几何分析用两个参数描述局部项目位置与全局事件顺序的二维结构：event-separation angle（ESA，0°-180°，步长 1°）和 event-separation ratio（ESR，0-2，步长 0.01），共 36,381 个候选 RDM。`06_02_Exp4_recovery.ipynb` 在不同噪声水平下进行参数恢复。

### Experiment 5：大语言模型长上下文检索

Experiment 5 使用合成多查询键值检索任务。每个上下文含 300 个 UUIDv4 键值对，其中 1 个为目标、299 个为干扰项；300 项被划分为两个连续的 150 项事件。模型根据给定 key 返回对应 value，输出包含准确的目标 UUID 时记为正确。

论文主方法使用 `GLM-4-Flash-240414`，温度 `T = 0`，最大输出长度 4,096 tokens。目标位置为第 1、50、100、150、200、250 和 300 项，每个位置基于 500 个独立环境。四种条件由是否提供分组标签和倒计时提示组合而成。逐位置差异使用双侧 Pearson 卡方检验。

生成与推理 notebook 位于保留原拼写的 `Experients`：

1. `basedata_keyvaluepair_generate/data_generate.ipynb`：生成 300 keys × 500 environments 的基础数据。
2. `01_kv_exp_formal_condition.ipynb`：正式条件的 Zhipu API 推理。
3. `02_memorylimit.ipynb`：不同上下文/记忆限制探索。
4. `03_kv_exp_temperature.ipynb`：温度操纵。
5. `04_kv_exp_gpu_qwen.ipynb`：通过本地 Ollama 运行 `qwen2.5:1.5b`。
6. `exp5.1_reproduce/kv_exp.ipynb`：主实验复现副本及已有 JSON 结果。

目录顶层 `01`-`06` notebook 对已经汇总为 CSV 的结果进行卡方检验和绘图：四条件对比、不同事件分段、边界附近的首因/近因、温度、其他模型，以及 300 个位置的完整记忆曲线。

运行云端模型前应设置环境变量，不要把密钥写入 notebook 或上传到 OSF：

```powershell
$env:ZHIPU_API_KEY = "YOUR_API_KEY"
```

本地 Qwen 分析还要求单独安装并启动 Ollama，然后执行：

```powershell
ollama pull qwen2.5:1.5b
```

API 调用可能产生费用；模型 checkpoint、服务端默认值和接口可用性也可能随时间变化。若目标是复现论文统计图，优先直接使用仓库内已汇总的 `*_raw_data.csv`，无需重新调用模型。

## 环境配置

notebook 元数据显示原分析主要使用 Python 3.9.23/3.9.24。建议使用 Python 3.9，以降低科学计算包和 BrainIAK 的兼容性差异。

Windows PowerShell 示例：

```powershell
py -3.9 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m ipykernel install --user --name boundary-memory --display-name "Python (boundary-memory)"
python -m jupyter lab
```

Linux/macOS 示例：

```bash
python3.9 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m jupyter lab
```

`requirements.txt` 覆盖仓库 notebook 中实际导入的第三方 Python 包。SPM12、MATLAB、Ollama、预训练语言模型权重和 Zhipu API 凭据不是 pip 依赖，需按相应分析另行准备。GPU 不是读取和统计已有 CSV/NPY 的必要条件，但会显著加速文本嵌入和本地 LLM 推理。


## 数据字段与命名约定

- `withprompt` / `with` / `Cued`：有边界预测提示或进度提示。
- `withoutprompt` / `without` / `Uncued`：无有效预测提示。
- `Position` / `pos_*`：事件或上下文中的序列位置。
- `Semantic similarity`：原始内容与回忆内容的语义匹配/回忆保真度。
- `Semantic Centraility`：语义中心性；该拼写来自现有文件名和列名，读取时需保留。
- `WvsA`：HMM 分段的 within-event minus across-event similarity。
- `PC1_boundaryeffect`：PC1 的边界项目分数减非边界项目分数。
- `Target_ERS`：检索试次与两个目标编码项目的平均相似性。
- `Baseline_ERS`：同一检索试次与非目标编码项目的平均相似性。
- `ERS_Effect`：`Target_ERS - Baseline_ERS`。
- `ESA`：event-separation angle。
- `ESR`：event-separation ratio。


## 数据伦理与共享

仓库中的 `subjectID`/`Subject_ID` 应被视为研究编号。使用、再分发或合并数据时，不应尝试重新识别参与者。若 OSF 项目公开发布，请确保公开内容、知情同意范围、伦理审批、数据使用许可和去标识化方式一致。

## 引用、许可与联系信息

正式公开前建议补充以下信息：

- 论文题目、作者、期刊/预印本 DOI。
- OSF 项目的 DOI 或永久链接。
- 代码与数据的明确许可证（例如代码和数据可分别授权）。
- 通讯作者邮箱或问题反馈渠道。
- ResMem、text2vec、BrainIAK、AAL、Schaefer atlas、SPM12、PsychoPy/Psychtoolbox 及视频事件标注数据的正式引用。

在上述信息确定前，请不要将仓库内容默认视为已获得任意再使用授权。
