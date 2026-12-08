# Boundary anticipation and event memory
[中文说明](README_zh-CN.md)

This analysis package accompanies a study of how advance information about an approaching event ending shapes memory organization. The manuscript reports four behavioral experiments (Experiments 1a, 1b, 2 and 3) and one fMRI experiment (Experiment 4), using picture sequences, text narratives and films.

## Find an analysis

### [Experiment 1 · Picture sequences](exp1_image/)

The data contain accuracy for 13 position pairs within an event. Experiment 1A uses a within-participant design, while Experiment 1B uses a between-participant design. Separate tables identify participants who reported using the cue.

Notebooks beginning with 01 compare accuracy across positions. Those beginning with 02 fit quadratic and logarithmic curves. The [picture memorability folder](exp1_image/pic_memoribility/) contains 96 images, ResMem scores and the memorability analysis.

### [Experiment 2 · Text recall](exp2_context/)

Participants read three stories of 16 sentences each and freely recalled one story. Recall fidelity is assessed by comparing sentence embeddings from the story and recall. The numbered notebooks calculate similarity and semantic centrality, compare recall across positions, and examine their relationship.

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
| `02_HMM/` | `02_1` applies individual and group-shared leave-one-out event segmentation to hippocampal time series and evaluates k = 2–48 using WvsA. `02_2` and `02_3` visualize the respective results; `resultsummary` summarizes existing results. WvsA is within-state minus across-state similarity. |
| `03_representationstability&generility/` | `03_01` assesses within-participant similarity across events at corresponding positions and between onsets and offsets. `03_02_pISC.IPYNB` assesses cross-event intersubject pattern correlation within each group. |
| `04_temporalPCA/` | `04_01` prepares PCA inputs and boundary and condition contrast data; `04_02` plots temporal components, and `04_03` analyzes component-score contrasts. For the functional ROI, `04_04` uses an existing table to examine the association between the PC1 boundary effect and temporal order memory. Corresponding analyses are also provided for hippocampus and PMC. |
| `05_ERS/` | In each ROI subdirectory, `05_01` compares retrieval activity with encoding patterns for target and remaining items; `05_02` analyzes and plots the trial-level results. `ERS_Effect` is target similarity minus baseline similarity. |
| `06_geometryrepresentation/` | `06_01` fits representational geometry across the ESA–ESR parameter space; `06_02` performs parameter-recovery simulations; `06_03` compares group fit surfaces using participant-label permutations; `geometrydiagram` draws geometric schematics. |

**ROI data.** The 14 NumPy arrays in `exp4_fmri/fMRI_data/` are extracted ROI signals. Array axes are participant × time point × voxel. Encoding files (`*_series.npy`) have 288 time points (48 items × 6 TRs). Retrieval files (`*_retrieval.npy`) have 270 (45 trials × 6 TRs). TR is 1 s. These analyses start after image preprocessing and ROI extraction.

The fMRI data are deposited separately on Zenodo: [10.5281/zenodo.24938458](https://doi.org/10.5281/zenodo.24938458). This DOI is currently reserved for a draft record and will become available after the record is published.

1. Download `fMRI_data.zip` from the published Zenodo record.
2. Extract it so that the `.npy` files are directly inside `exp4_fmri/fMRI_data/`.
3. Keep the original filenames and follow the analysis instructions above.

| ROI | Encoding / retrieval filename stem | Voxels |
| --- | --- | ---: |
| Task-defined functional ROI | `roi1` / `roi1` | 515 |
| Bilateral hippocampus | `hippocampus` / `hippo` | 1,878 |
| Posterior medial cortex | `pmc` / `pmc` | 3,029 |
| Early visual cortex | `evc` / encoding only | 3,302 |
