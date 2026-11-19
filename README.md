# Boundary anticipation and event memory: OSF data and analysis code

## Project overview

This repository contains the analysis data, Jupyter Notebooks, statistical results, and visualization outputs for Experiments 1-5 reported in the manuscript. The study examines whether anticipatable event boundaries alter the organization of memory for sequential information and extends this question from picture sequences to text, video, fMRI, and long-context retrieval in large language models.

This README is based on the current contents of the repository and the Methods section of the manuscript. It covers the following directories:

- `exp1_image`: picture sequences and temporal order memory (Experiments 1A and 1B)
- `exp2_context`: free recall of Chinese textual narratives (Experiment 2)
- `exp3_video`: free recall of continuous video narratives (Experiment 3)
- `exp4_fmri`: fMRI behavioral, temporal, and representational analyses (Experiment 4)
- `exp5_llm`: long-context key-value retrieval in large language models (Experiment 5)


## Repository structure

```text
osf/
├── README.md
├── requirements.txt
├── exp1_image/
│   ├── pictures/                 # 96 images used in the main experiment
│   ├── *.csv                     # Behavioral data and memorability scores
│   ├── *.ipynb                   # TOM, curve-fitting, and memorability analyses
│   ├── statisticdata/            # Summary statistical results
│   ├── visualization/            # PNG figures
│   └── visualization_pdf/        # PDF figures
├── exp2_context/
│   ├── Contextdata/              # Free-recall text data
│   ├── *.csv                     # Semantic similarity and centrality data
│   └── *.ipynb                   # Text embedding, behavioral, and regression analyses
├── exp3_video/
│   ├── contextdata/              # Video event annotations and recall-related materials
│   ├── contextcentralitypreprocess/
│   ├── *.csv                     # Recall and centrality data for 10 temporal bins
│   └── *.ipynb                   # Embedding, behavioral, and regression analyses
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
│   └── fMRI_data/                # Extracted ROI time-series data in .npy format
└── exp5_llm/
    ├── Experients/               # Data-generation and model-inference notebooks (original spelling retained)
    ├── *_raw_data.csv            # Aggregated accuracy data
    ├── 01-06_*.ipynb             # Statistical and visualization analyses
    ├── statisticdata/
    ├── visualization/
    └── visualization_pdf/
```

The experiment directories generally follow the same organization: input and intermediate data are located at the top level or in dedicated data subdirectories; statistical tables are stored in `statisticdata`; raster figures are stored in `visualization`; and vector figures are stored in `visualization_pdf`.

## Overview of experimental designs and analyses

### Experiment 1: Picture sequences and temporal order memory

Experiment 1A used a within-subjects design, whereas Experiment 1B used a between-subjects design. The encoding phase consisted of three event blocks, each containing 16 images. Before each item, the signaled condition displayed the number of images remaining in the current event; the unsignaled condition displayed a visually matched cue without countdown information. The retrieval phase comprised 45 temporal order memory (TOM) trials. On each trial, participants viewed a pair of images that had been separated by two intervening items during encoding and judged which image had appeared earlier.

The analysis retained only within-event pairs and aggregated accuracy according to the position of the earlier image within the 16-item event, yielding 13 comparable positions. Experiment 1A used paired-samples tests, and Experiment 1B used independent-samples tests. Serial-position curves were further characterized by comparing quadratic and logarithmic functions, with model selection based on AIC.

Key files:

| File | Description |
| --- | --- |
| `Exp 1a_Accuracy of temporal order memory test.csv` | TOM accuracy at 13 positions for the full Experiment 1A sample |
| `Exp 1a_Used Prompts.csv` | Experiment 1A data filtered according to self-reported cue use |
| `Exp 1b between design.csv` | TOM data from the between-subjects design in Experiment 1B |
| `Exp 1b useprompt.csv` | Cue-use-related subsample from Experiment 1B |
| `resmem_scores_all.csv` | Image category and ResMem memorability score for 96 images |
| `resmem_scores_summary.csv` | Memorability summary for the six experimental image categories |
| `01_memorability.ipynb` | Image memorability homogeneity and between-category ANOVA |
| `01_Exp1a_AccofTomtest.ipynb` | Position-wise statistics and visualization for Experiment 1A |
| `01_Exp1b_AccofTomtest.ipynb` | Position-wise statistics and visualization for Experiment 1B |
| `02_Exp1a_curvefit.ipynb` | Quadratic and logarithmic curve fitting for Experiment 1A |
| `02_Exp1b_curvefit.ipynb` | Quadratic and logarithmic curve fitting for Experiment 1B |

The first two rows of the original wide-format tables jointly encode condition and participant information. `withprompt` and `withoutprompt` denote the signaled and unsignaled conditions, respectively. The files should be loaded using the parameters implemented in the notebooks rather than by allowing software to infer a conventional single-row header automatically.

### Experiment 2: Free recall of textual narratives

Ninety-six participants were randomly assigned to the signaled or unsignaled group (48 per group). The materials comprised one practice story and three experimental Chinese stories, with 16 sentences in each experimental story. During sentence-by-sentence reading, the signaled group viewed a progress bar indicating the relative progress through the story, whereas the unsignaled group received no progress information. After reading, participants freely recalled one randomly selected story.

Each source sentence and recalled sentence was converted into a 768-dimensional vector using `shibing624/text2vec-base-chinese`. For each source sentence, its Spearman correlations with all recalled sentences were calculated, and the maximum correlation was taken as recall fidelity at that position. Semantic centrality was defined as the mean similarity of a sentence to all other sentences in the same story.

Key files and recommended order:

1. `01_Exp2_semanticsimilarity_with.ipynb`: calculate semantic similarity for the signaled group.
2. `01_Exp2_semanticsimilarity_without.ipynb`: calculate semantic similarity for the unsignaled group.
3. `02_Exp2_freerecallperformance.ipynb`: compare the groups across the 16 positions and generate figures.
4. `03_Exp2_contextcentrality.ipynb`: run the linear regression predicting recall fidelity from semantic centrality.

Data notes:

- `Contextdata/Exp2_Freerecall_withprompt.csv` and `...withoutprompt.csv` contain the fields `subjectID`, `number`, `practice`, and `test`.
- `Exp2_semanticsimilarity.csv` is a wide-format table containing 16 sentence positions × participants.
- `Exp2_semanticcentrality.csv` contains sentence centrality values for the three experimental stories.
- `Exp2_similarity&centrality_with.csv` and `...without.csv` contain `Semantic Centraility` (spelling retained from the original files) and `Semantic similarity` for the regression analyses.

The semantic-embedding notebooks require an internet connection to download the Hugging Face model on first use. Model files are not included in this repository.

### Experiment 3: Free recall of continuous video narratives

One hundred and fourteen participants were randomly assigned to the signaled or unsignaled group (57 per group). Participants watched a 421-s continuous video created by concatenating *A Single Life*, *The Black Hole*, and *Post It Love*. The signaled group viewed a separate real-time progress bar below each short film. After viewing, participants freely recalled one randomly selected film.

The three films contained 30, 33, and 25 reference event segments, respectively. Each segment was assigned to one of 10 equal-duration bins according to the midpoint of its start and end times. Recall fidelity was quantified using the text-embedding procedure from Experiment 2 and averaged within each bin. Semantic centrality was likewise calculated for individual segments and then aggregated into the 10 bins.

Key files and recommended order:

1. `01_Exp3_video_with.ipynb`: semantic similarity of video recall for the signaled group.
2. `01_Exp3_video_without.ipynb`: semantic similarity of video recall for the unsignaled group.
3. `contextcentralitypreprocess/contextcentrality_tobins.ipynb`: aggregate centrality tables for the three films into 10 bins.
4. `02_Exp3_freerecallperformance.ipynb`: compare the groups across the 10 bins.
5. `03_Exp3_semanticcentrality.ipynb`: regress recall fidelity on semantic centrality at the bin level.

The three `.xlsx` files in `contextcentralitypreprocess` are inputs to Step 3, and `Exp3_contextcentrality_bins.csv` is its output. `Exp3 semanticsimilarity_bin.csv` is a wide-format table containing 10 bins × participants.

### Experiment 4: fMRI experiment

Experiment 4 included 60 participants, with 30 participants in each of the signaled and unsignaled groups. The in-scanner TOM task followed the structure of Experiment 1: the encoding phase contained 3 × 16 items, and the retrieval phase contained 45 paired trials. During encoding, each item corresponded to a 6-s trial structure, and the functional imaging TR was 1 s.

Preprocessing described in the manuscript was performed in MATLAB/SPM12 and included slice-timing correction, realignment/unwarping, T1 coregistration and segmentation, normalization to MNI space at 2-mm isotropic resolution, and spatial smoothing with an 8-mm FWHM kernel. Subsequent ROI time-series extraction and analyses were performed in Python. Because the repository provides the extracted ROI arrays, reproducing the main analyses included here does not require rerunning SPM12.

ROIs:

- `roi1`: task-defined 10-mm spherical functional ROI, 515 voxels.
- `hippocampus` / `hippo`: bilateral hippocampus from the AAL atlas, 1,878 voxels.
- `pmc`: bilateral posterior medial cortex defined using the Schaefer-400 atlas, 3,029 voxels.
- `evc`: bilateral early visual cortex defined using the Schaefer-400 atlas, 3,302 voxels.

All arrays in `fMRI_data` use the `float64` data type:

| File pattern | Array shape | Description |
| --- | --- | --- |
| `{with,without}_roi1_series.npy` | `(30, 288, 515)` | 30 participants × 48 items × 6 TRs × ROI1 voxels |
| `{with,without}_hippocampus_series.npy` | `(30, 288, 1878)` | Hippocampal time series during encoding |
| `{with,without}_pmc_series.npy` | `(30, 288, 3029)` | PMC time series during encoding |
| `{with,without}_evc_series.npy` | `(30, 288, 3302)` | EVC time series during encoding |
| `{with,without}_roi1_retrieval.npy` | `(30, 270, 515)` | 30 participants × 45 retrieval trials × 6 TRs × ROI1 voxels |
| `{with,without}_hippo_retrieval.npy` | `(30, 270, 1878)` | Hippocampal time series during retrieval |
| `{with,without}_pmc_retrieval.npy` | `(30, 270, 3029)` | PMC time series during retrieval |

Here, `with` = End_signaled and `without` = End_unsignaled.

Analysis modules:

| Directory | Analysis | Recommended entry point |
| --- | --- | --- |
| `01_behavior` | TOM position effects and curve fitting in the fMRI sample | `01_1_...` → `01_2_...` |
| `02_HMM` | Hippocampal event segmentation, searching `k = 2...48` and evaluating WvsA; includes group-shared LOOCV | `02_1_...` → the two visualization notebooks |
| `03_representationstability&generility` | Within-participant stability and pISC for 16 same-position configurations and the onset-offset configuration | `03_01_...`, `03_02_pISC.IPYNB` |
| `04_temporalPCA/04_1_temporalPCA_roi1` | 6-TR tPCA, boundary effects, and behavioral regression in the functional ROI | `04_01` → `04_04` |
| `04_temporalPCA/04_2_hippo` | Corresponding tPCA analyses in the hippocampus | `04_01` → `04_04` |
| `04_temporalPCA/04_3_pmc` | Corresponding tPCA analyses in the PMC | `04_01` → `04_04` |
| `05_ERS/05_ERS_hippo` | Hippocampal encoding-retrieval similarity and 6 × 6 temporal matrix | `05_01` → `05_02` |
| `05_ERS/05_pmc` | PMC encoding-retrieval similarity and 6 × 6 temporal matrix | `05_01` → `05_02` |
| `05_ERS/05_roi1` | Functional-ROI encoding-retrieval similarity and 6 × 6 temporal matrix | `05_01` → `05_02` |
| `06_geometryrepresentation` | Parametric ESA/ESR representational geometry, parameter recovery, permutation tests, and geometry schematics | `06_01`; `06_02` / `06_03`; `geometryvisualization.ipynb` |

The tPCA analyses use a 6-TR window beginning 4 s after the onset of each encoding item. Boundary items are Items 1, 16, 17, 32, 33, and 48; all remaining items are treated as non-boundary items.

The representational geometry analysis describes the two-dimensional organization of local item position and global event order using two parameters: event-separation angle (ESA; 0°-180° in 1° increments) and event-separation ratio (ESR; 0-2 in 0.01 increments), resulting in 36,381 candidate RDMs. `06_02_Exp4_recovery.ipynb` performs parameter recovery at different noise levels.

### Experiment 5: Long-context retrieval in large language models

Experiment 5 uses a synthetic multi-query key-value retrieval task. Each context contains 300 UUIDv4 key-value pairs: one target pair and 299 distractor pairs. The 300 items are divided into two consecutive 150-item events. Given a key, the model returns the corresponding value; a response is scored as correct when it contains the exact target UUID.

The primary analysis reported in the manuscript uses `GLM-4-Flash-240414`, a temperature of `T = 0`, and a maximum output length of 4,096 tokens. Targets occur at Positions 1, 50, 100, 150, 200, 250, and 300, with 500 independent environments evaluated at each position. The four conditions are defined by the presence or absence of grouping labels and countdown cues. Position-wise differences are tested using two-sided Pearson chi-square tests.

The generation and inference notebooks are located in `Experients` (original spelling retained):

1. `basedata_keyvaluepair_generate/data_generate.ipynb`: generate the base dataset containing 300 keys × 500 environments.
2. `01_kv_exp_formal_condition.ipynb`: run Zhipu API inference for the main conditions.
3. `02_memorylimit.ipynb`: explore different context/memory limits.
4. `03_kv_exp_temperature.ipynb`: manipulate sampling temperature.
5. `04_kv_exp_gpu_qwen.ipynb`: run `qwen2.5:1.5b` locally through Ollama.
6. `exp5.1_reproduce/kv_exp.ipynb`: reproduction copy of the main experiment and existing JSON results.

The top-level `01`-`06` notebooks perform chi-square tests and generate figures from results that have already been aggregated into CSV files. These analyses cover the four-condition comparison, different event segmentations, primacy/recency around the boundary, temperature, other models, and the full memory curve across all 300 positions.

Before running a cloud model, set the environment variable below. Do not write an API key into a notebook or upload it to OSF:

```powershell
$env:ZHIPU_API_KEY = "YOUR_API_KEY"
```

The local Qwen analysis additionally requires Ollama to be installed and running. Then execute:

```powershell
ollama pull qwen2.5:1.5b
```

API calls may incur charges, and model checkpoints, server-side defaults, and endpoint availability may change over time. To reproduce the statistical figures in the manuscript, use the aggregated `*_raw_data.csv` files in the repository whenever possible; rerunning model inference is not required.

## Environment setup

Notebook metadata indicate that the original analyses primarily used Python 3.9.23/3.9.24. Python 3.9 is recommended to minimize compatibility differences in the scientific computing packages and BrainIAK.

Windows PowerShell example:

```powershell
py -3.9 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m ipykernel install --user --name boundary-memory --display-name "Python (boundary-memory)"
python -m jupyter lab
```

Linux/macOS example:

```bash
python3.9 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m jupyter lab
```

`requirements.txt` covers the third-party Python packages imported by the notebooks in this repository. SPM12, MATLAB, Ollama, pretrained language-model weights, and Zhipu API credentials are not pip dependencies and must be prepared separately for the relevant analyses. A GPU is not required to read or statistically analyze the existing CSV/NPY files, but it can substantially accelerate text embedding and local LLM inference.


## Data fields and naming conventions

- `withprompt` / `with` / `Cued`: condition with a predictive boundary cue or progress cue.
- `withoutprompt` / `without` / `Uncued`: condition without a valid predictive cue.
- `Position` / `pos_*`: serial position within an event or context.
- `Semantic similarity`: semantic match between the source and recalled content, used as a measure of recall fidelity.
- `Semantic Centraility`: semantic centrality; this spelling appears in the existing file and column names and must be retained when loading the data.
- `WvsA`: within-event minus across-event similarity in the HMM segmentation analysis.
- `PC1_boundaryeffect`: the PC1 score for boundary items minus the PC1 score for non-boundary items.
- `Target_ERS`: mean similarity between a retrieval trial and its two target encoding items.
- `Baseline_ERS`: mean similarity between the same retrieval trial and non-target encoding items.
- `ERS_Effect`: `Target_ERS - Baseline_ERS`.
- `ESA`: event-separation angle.
- `ESR`: event-separation ratio.


## Data ethics and sharing

The `subjectID`/`Subject_ID` values in this repository should be treated as research identifiers. Users must not attempt to re-identify participants when using, redistributing, or combining the data. Before making the OSF project public, ensure that the shared content, scope of informed consent, ethics approval, data-use permissions, and de-identification procedures are consistent.

## Citation, license, and contact information

The following information should be added before public release:

- Manuscript title, authors, and journal or preprint DOI.
- OSF project DOI or permanent URL.
- Explicit licenses for the code and data, which may be licensed separately.
- Corresponding-author email address or another channel for reporting issues.
- Complete citations for ResMem, text2vec, BrainIAK, AAL, the Schaefer atlas, SPM12, PsychoPy/Psychtoolbox, and the video event-annotation dataset.

Until this information has been specified, the repository contents should not be assumed to permit unrestricted reuse.
