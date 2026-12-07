# Boundary anticipation and event memory
[中文说明](README_zh-CN.md)

This OSF analysis package accompanies five experiments on how cues to an approaching event boundary affect memory for sequential information. Experiments 1–4 cover picture order, narrative recall and human fMRI. Experiment 5 tests retrieval from ordered key–value sequences in language models.

## Find an analysis

### [Experiment 1 · Picture sequences](exp1_image/)

The data contain accuracy for 13 position pairs within an event. Experiment 1A uses a within-participant design, while Experiment 1B uses a between-participant design. Separate tables identify participants who reported using the cue.

Notebooks beginning with 01 compare accuracy across positions. Those beginning with 02 fit quadratic and logarithmic curves. The [picture memorability folder](exp1_image/pic_memoribility/) contains 96 images, ResMem scores and the memorability analysis.

### [Experiment 2 · Text recall](exp2_context/)

Chinese source stories and recall sentences are scored across 16 sentence positions. Run the numbered notebooks in order to calculate semantic similarity and centrality, compare recall across positions, and examine the relationship between recall and centrality.

### [Experiment 3 · Video recall](exp3_video/)

Recall sentences, film annotation workbooks and sentence-to-bin labels support an analysis of 10 temporal bins. The first notebook prepares similarity and centrality data. The second compares recall across bins, and the third analyzes semantic centrality.

### [Experiment 4 · fMRI](exp4_fmri/)

This folder contains in-scanner temporal order judgments and extracted ROI time series for encoding and retrieval. Each condition includes 30 participants. The analysis modules are described below.

## Running the notebooks

1. Download the complete experiment folder, including its data and subdirectories.
2. Create and activate a Python 3.9 environment. From the repository root, install the versions in [requirements.txt](requirements.txt) and start JupyterLab:

   ```sh
   python -m pip install -r requirements.txt
   python -m jupyter lab
   ```

3. Open the analysis notebook with that environment as its kernel. Use the notebook’s own directory as the kernel working directory unless an exception is listed below. Run cells in order. Relative CSV inputs and output paths depend on that directory.
4. To inspect results, open the existing CSV tables and figures directly. Running a notebook may overwrite its outputs. Where present, `statisticdata/` holds statistical tables, `visualization/` PNG figures and `visualization_pdf/` PDF figures.

## Experiment 4 modules

| Directory within `exp4_fmri/` | Analysis and order |
| --- | --- |
| `01_behavior/` | `01_1` analyzes temporal order accuracy. `01_2` compares quadratic and logarithmic fits. Lower AICc selects the highlighted curve; the figure separately compares R². In the results CSV, `N` counts fitted position means. |
| `02_HMM/` | `02_1` fits event-segmentation models. `02_2` and `02_3` visualize individual and group-shared results, respectively. WvsA is within-event minus across-event similarity. |
| `03_representationstability&generility/` | `03_01` estimates within-participant representational stability. `03_02_pISC.IPYNB` estimates intersubject pattern correlation. |
| `04_temporalPCA/` | In each ROI subdirectory, follow `04_01` (cross-boundary correlation), `04_02` (temporal PCA) and `04_03` (loading contrast). The functional ROI also includes `04_04` for PC1 interpretation. |
| `05_ERS/` | In each ROI subdirectory, `05_01` computes encoding–retrieval similarity and `05_02` plots it. `ERS_Effect` is target similarity minus baseline similarity. |
| `06_geometryrepresentation/` | `06_01` fits event-separation angle (ESA) and ratio (ESR). `06_02` assesses parameter recovery and `06_03` performs permutation testing. |

**ROI data.** The 14 NumPy arrays in [fMRI_data](exp4_fmri/fMRI_data/) are extracted ROI signals. Array axes are participant × time point × voxel. Encoding files (`*_series.npy`) have 288 time points (48 items × 6 TRs). Retrieval files (`*_retrieval.npy`) have 270 (45 trials × 6 TRs). TR is 1 s. These analyses start after image preprocessing and ROI extraction.

| ROI | Encoding / retrieval filename stem | Voxels |
| --- | --- | ---: |
| Task-defined functional ROI | `roi1` / `roi1` | 515 |
| Bilateral hippocampus | `hippocampus` / `hippo` | 1,878 |
| Posterior medial cortex | `pmc` / `pmc` | 3,029 |
| Early visual cortex | `evc` / encoding only | 3,302 |
