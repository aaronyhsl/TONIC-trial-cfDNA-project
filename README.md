# TONIC-trial-cfDNA-project
[![DOI](https://zenodo.org/badge/1036167979.svg)](https://doi.org/10.5281/zenodo.16798719)

This is the repository linked to our publication.

# Data
- Data assession number on EGA will be provided later (currently working on it).
- Data types
    - tumor WES
    - cfDNA sWGS (bam files; n: numbers of samples; N: numbers of individuals)
        - Healthy donor (n=28 including bam.bai files; N=14)
        - Pilot cohort (n=120 including bam.bai files; N=30)
        - Expansion cohort (n=336 including bam.bai files; N=87)
        - Simuilation sWGS for in silico spike-in experiment (n=5908 including bam.bai files; N=14)
            - We selected 14 patients with tumor percentage > 90 from the MATADOR cohort (ISRCTN61893718).
        - Replicates for technical assessment experiment (n=15; 5 patients each with 3 replicates)
            - Five cell-free plasma samples from patients with mTNBC were used following the same protocols for cfDNA isolation, library preparation, and sequencing (NOVAseq SP, single-read mode, 100 bp read length). 
        - Note: In total, we have 229 cfDNA samples, however, we only included 226 samples in the analysis. 
            - pt 43 has a sample at 12 weeks, but sequencing failed. 
            - pt 101 & 118 at 12 weeks data were excluded, because the actual biobank was collected at 18 weeks.

# Analyses
### Copy number calling
- We followed the pipeline of [Deger et al. 2022](https://pubmed.ncbi.nlm.nih.gov/34964258/) to generate copy number profiles: QDNAseq -> NoWaves -> CGHcall
- Script: `/src/cna_calling/cna_calling.qmd`

### Calculate CPA scores
- The CPA score calculation is demonstrated by [Raman et al., 2020](https://pmc.ncbi.nlm.nih.gov/articles/PMC7175544/).
    - Note that the calculation of Z-score in our analysis used default mean calculation instead of the weighted mean calculation described by Raman et al.32 due to the use of different tools for copy number calling.
- Script: `/src/calculate_cpa_score/get_cpa_scores.ipynb`

### Downstream analyses
- The downstream analyses were analyzed separately for week 6 data and week 12 data for simplicity (you can also analyze them altogether). 
- Here we demonstrate the code analyzing week 6 data
    - Script: 
        1) CPA scores vs. clinical features: `/src/cpa_score_downstream_analyses/cpascores_week6_vs_clinicalfeatures_all_cohorts.ipynb`
        2) Plots for analysis (1) : `/src/cpa_score_downstream_analyses/cpascores_week6_plotting_all_cohorts.ipynb`
        3) Response labels vs. clinical features: `/src/cpa_score_downstream_analyses/cpascores_week6_response_labels_vs_clinicalfeatures_all_cohorts.ipynb`
        4) Survival analysis: `/src/cpa_score_downstream_analyses/cpascores_week6_survival_analysis_all_cohorts.ipynb`
        5) Cox regression analysis (there are three separate scripts):
            - To prepare the table for Cox regresssion analysis: `/src/cpa_score_downstream_analyses/cpascores_week6_for_cox_regression_all_cohorts.ipynb`
            - Cox regression for OS: `/src/cpa_score_downstream_analyses/coxmodel_os_week6_all_cohorts.qmd`
            - Cox regression for PFS: `/src/cpa_score_downstream_analyses/coxmodel_pfs_week6_all_cohorts.qmd`

### Spike-in analysis 
- Simulation
    - Pre-check
        - Alignment reference 
            - Both tumor sWGS from MATADOR cohort and the healthy donor sWGS were aligned to GRCH38.
        - Read length
            - Both tumor sWGS from MATADOR cohort and the healthy donor sWGS had most reads with a read length of 65 bp.
        - Read depth
            - Both tumor sWGS from MATADOR cohort and the healthy donor sWGS had read coverage ranged from 0.1-0.3.
    - Convert CRAM files to BAM files
        - CRAM files were converted to BAM files for QDNAseq analysis before running ACE to estimate tumor purity. 
            - The [reference genome release 77](https://www.gencodegenes.org/human/releases.html) was used
    - Use ACE to estimate tumor cellularity ([ACE vignettee](https://bioconductor.org/packages/devel/bioc/vignettes/ACE/inst/doc/ACE_vignette.html))
        - Script: 
            - Use sqmodel to identify ploidy and cellularity
                - Ploidy with corresponding cellularity was selected based on lowest relative error.		
    - Sequencing reads simulation for each tumor fraction 
        - simulated tumor fraction {0.01, 0.02, ... 0.1} + {0.005, 0.006, ...0.009}
        - simulated (downsample) healthy donors to 0.1x
        - Reference: ichorCNA paper
        - Note that our sequencing data were single-end and ~65 bp, thus, the targeted number of reads were 4.62 million.
            - 3e09 (human genome is ~ 3 billion bp) x 0.1 (expected coverage) / 65 bp per single-end read --> ~4.62 million
        - Each tumor sample was simulated with 15 tumor fractions by adding the downsampled tumor sample and a selected healthy donor. This step was iterated for all 14 healthy donors.
            - | Healthy donor | Tumor |   TF   |
              | ------------- | ----- | ------ |
              |     HD1       |  T1   |  0.005 |
              |     HD1       |  T1   |  0.006 |
              |     ...       |  ...  |  ...   |
              |     HD1       |  T1   |  0.1   |
              |     HD2       |  T2   |  0.005 |
              |     ...       |  ...  |  ...   |
              |     HD2       |  T2   |  0.1   |
              |     ...       |  ...  |  ...   |
              |     HD14      |  T14  |  0.1   |
        - Simulation was run using the snakefile: `/src/spike_in_analysis/spikein_simulate_loo_all_controls/Snakefile`
        - The outputs are simulated_*.bam, tumor_*.bam, healthy_*.bam and corresponding *.bam.bai files.
            - Example names: `simulated_tf000_Control{number}.bam`
        - Output:
            - total 2954 `simulated*.bam` files (14hd*(10+5,tf)*14tumor+14downsampled_hd) were used for CNA calling.
- CNA calling for simulation data
    - The CNA calling for simulation data was done by running the following steps separately (it was impossible to run all simulation data in one go due to memory limitation).
        - Steps and estimated time
            - `qdnaseq`: 6.6 hr
                - script: `/src/spike_in_analysis/qdnaseq.qmd`
                    - script description: 
                        - Since we have too much data that will overload the rhpc if we run this step in one go, thus, we divide all samples into chunks, with chunk_size=100, then we combined them into one txt file as output.
            -  `nowaves`: 41 minutes
                - script: `/src/spike_in_analysis/nowave.qmd`
                    - script description:
                        - During `nowaves` calculation, we applied LOO:
                            - We first separate `qdnaseq` outputs into simulation groups based on which control they were used for simulation.
            - `cghcall`: 25 min per simulation group (based on which Control was used) x 14 groups ~= 4.2hr
                - script: `/src/spike_in_analysis/cghcall.qmd`
                    - script description:
                        - Each `nowave`-processed simulation groups will be used for `cghcall` and generate `csv` files needed for CPA score calculation: `copynumber.csv`, `segmented.csv`, `calls.csv`. All the healthy reference will also processed by `cghcall` and generate `healthy_copynumber.csv` for CPA score calculation.
- Calculating CPA scores for simulated samples 
    - script: `/src/spike_in_analysis/get_cpa_scores_loo_all_controls_for_all_samples.ipynb`
        - The CPA scores for each of the simulation group will be calculated using a reference set that excludes the reference used in that group's simulation. (LOO)
        - Run time ~= 21 minutes

### ichorCNA analysis
ichorCNA ([Adalsteinsson et al., 2017](https://www.nature.com/articles/s41467-017-00965-y); GitHub:[broadinstitute/ichorCNA](https://github.com/broadinstitute/ichorCNA)) is another way to infer tumor content from copy number profiles. Therefore, we also run ichorCNA pipeline with simulated samples to compare the results with CPA scores. 

- The pipeline is run using the following files:
    - config: `/src/ichorcna/snakemake_ichorCNA_simulation_loo_all_controls/config/config_hg38_simulation_loo_all_controls.yaml`
    - samples: `/src/ichorcna/snakemake_ichorCNA_simulation_loo_all_controls/config/samples_simulation_loo_all_controls.yaml`
    - snakefile: `/src/ichorcna/snakemake_ichorCNA_simulation_loo_all_controls/Snakefile`
    - IT TOOK A LONG TIME (~ 5 days to finish snakemake run); the process stop during the run multiple time due to memory issues. 
- The ichorCNA output was analyzed using: `/src/ichorcna/ichorcna_analysis.ipynb`
- The correlation analysis for ichorCNA and CPA scores were added to `/src/spike_in_analysis/simulation_analysis_cpa_scores.ipynb`

### Technical assessment analysis
- Five samples with three replicates each resulting 15 cfDNA sWGS samples.
- These 15 samples followed the same aformentioned pipeline to obtain CPA scores.
- The technical assessment was done using two scripts:
    - Analysis only on replicates data: `/src/technical_assessment_analysis/technical_assessment.ipynb`
    - Investigate whether the CPA scores of the replicates fall into the same group based on median CPA scores: `/src/technical_assessment_analysis/evaluate_CPA_scores_when_adding_replicates_to_all.ipynb`