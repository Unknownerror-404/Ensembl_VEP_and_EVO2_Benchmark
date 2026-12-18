# Variant Effect Prediction Benchmarking across Agentic and Conventional Missense Predictors (PolyPhen)

In this benchmark we studied and evaluated both the Evo-2 model and the PolyPhen model results against the expert-provided ClinVar dataset.

This study can be subdivided into two individual studies:

1. Studying and evaluating alternative and reference genomes for damaging probabilities using PolyPhen scores.
2. Studying and evaluating Evo-2's generative probabilities as an indicator for damaging probabilities.

---

## Introduction

### 1. PolyPhen Scores

Polymorphism Phenotyping, or PolyPhen-2, is an effective algorithmic method for understanding the effect of amino acid substitutions on the structure and function of a protein. For our study, rather than the underlying algorithm, we consider the accuracy of the results produced. We briefly explain the working of the algorithm and score here.

**Scores**

PolyPhen-2 scores range from 0 to 1, where 1 indicates a high probability of the alternative allele being damaging and 0 indicates a higher probability of it being benign.

**Overview**

Large-scale human genetic variation is represented by Single Nucleotide Polymorphisms (SNPs), caused by phenotypic differences between humans. It has been shown previously that the impact of amino acid allelic variations can be reliably predicted by analysing multiple sequence alignments and 3D structures.

**Predictions**

PolyPhen-2 uses a Naïve Bayes classifier, trained with supervised machine learning, for its predictions. The predictions were trained and tested on:

- **HumDiv**: a dataset containing all damaging alleles causing Mendelian diseases, along with the differences between human proteins and their mammalian homologs.
- **HumVar**: a dataset holding human disease-causing variations and common human nsSNPs.

For mutations, the model calculates the posterior Naïve Bayes probability and reports both the FPR (False Positive Rate) and the TPR (True Positive Rate). It also reports a qualitative classification of *Probably Damaging*, *Possibly Damaging* or *Benign*, based on FPR thresholds.

The effective thresholds are commonly model dependent. In our study we use the following translation of the predicted scores:

| Class | Predicted score | Representative class |
|:-----:|:---------------:|:---------------------|
| 1 | 0.00 – 0.15 | Possibly Benign |
| 2 | 0.15 – 0.85 | Possibly Damaging |
| 3 | 0.85 – 1.00 | Probably Damaging |

For in-depth reading on the base working and its algorithmic details, please refer to:

- [Predicting Functional Effect of Human Missense Mutations Using PolyPhen-2 (Base Paper)](https://genetics.bwh.harvard.edu/wiki/!pph2/_media/hg0720.pdf)
- [PolyPhen-2 Website and research link](https://genetics.bwh.harvard.edu/wiki/!pph2/start)
- [Ensembl archives for research](https://useast.ensembl.org/info/website/archives/index.html)

### 2. Arc Evo-2 Model

Evo-2 is a deep learning architecture with the ability to model at single-nucleotide resolution, perform VEP-level analysis, and generate genomic sequence causally, continuing from preceding sequence.

**Overview**

Evo-2 was trained on 2.4 trillion tokens and 9.3 trillion tokens to produce a 7 billion parameter model and a 40 billion parameter model respectively. Given the scope of our project and the complexity of the model, we encourage readers to visit [Genome modelling and design across all domains of life with Evo 2](https://www.nature.com/articles/s41586-026-10176-5) to better understand its working and usability within the field.

**Experimentation Background**

One may use the 7-billion parameter model, the 40-billion parameter model, or the newer 1-billion parameter model. Depending on the choice, one may face varying difficulties in using the model. We emphasize this because a large portion of this study revolved around finding workarounds to use the most suitable model among those available.

Accessing the 1b or 40b models required specialised access to an H100 or A100 GPU, and depending on the model, more than one GPU may be needed to load it properly. As we did not have access to either of those GPUs, we used the 7b model for our task.

However, when working with the 7b model, we faced consistent issues loading it fully on the T4 GPU provided by Colab. We therefore resorted to the hosted model provided by NVIDIA. As a result, rather than a clean score for pathogenicity, we obtained a more complex score reflecting the relative favourability of the alt and ref alleles.

---

## Implementation

Briefly, we discuss how the code was implemented and the general steps taken to process the data and obtain the necessary outputs.

### 1. Ensembl VEP

For PolyPhen predictions we use Ensembl VEP, via REST calls to `https://rest.ensembl.org/vep/human/region`. This allowed better automation but limited each call to 200 samples.

In our benchmarks we use the VCF representation of GRCh38.p14 as provided by ClinVar. The following preprocessing steps were applied:

1. Subdivide the total samples from GRCh38 into 9 chunks of varying lengths.
2. Batch those chunks into groups of 200 samples and process them accordingly.
3. Pass these sample batches to the REST endpoint along with the appropriate headers.
4. Save the results in a CSV file.

After normalising the results, we extracted the PolyPhen scores. The following scatter plot shows the distribution of the first 1000 samples as provided by VEP.

![Architecture for dataflow of working](https://github.com/Unknownerror-404/Ensembl_VEP_and_EVO2_Benchmark/blob/main/assets/VEP_Calls.png)

### 2. Evo-2 Model

As with the API calls used for VEP above, we used zero-shot scoring to obtain the Evo-2 results. The preprocessing steps were:

1. Download the GRCh38 dataset containing the complete sequences, unlike the PolyPhen step where only location and allele annotations were used.
2. Based on those sequences, create an 8000 bp window, with the last element, i.e. the element being generated, being the position considered for VEP.
3. Compute the difference between the log-likelihoods of the alt and ref sequences to produce a delta score (`log P(alt) − log P(ref)`).
4. This delta score is indicative of the disruptiveness of the substitution: values near 0 are less disruptive, and more negative values are more disruptive.

![Architecture detailing the processing](https://github.com/Unknownerror-404/Ensembl_VEP_and_EVO2_Benchmark/blob/main/assets/EVO-2_Calls.png)

---

## Scatter Plot Representation

From the initial readings of roughly 1000–2000 data points we obtained the following scatter plots:

![Scatter plot for Evo-2](https://github.com/Unknownerror-404/Ensembl_VEP_and_EVO2_Benchmark/blob/main/assets/Distribution_of_EVO-2_results.png)

![Scatter plot for VEP](https://github.com/Unknownerror-404/Ensembl_VEP_and_EVO2_Benchmark/blob/main/assets/PolyPhen_Score_Distribution.png)

---

## Benchmark Results

### 1. Ensembl PolyPhen

Benchmarking for PolyPhen VEP was conducted by comparing the results produced against those provided by the ClinVar dataset. The following results were obtained:

| Evaluation Criteria | Obtained Value     |
|:-------------------:|:-------------------|
| Precision           | 0.6278             |
| Recall              | 0.8694             |
| Accuracy            | 0.8038             |
| Specificity         | 0.7752             |
| F1-Score            | 0.7291             |

With confusion matrix as follows:
![Confusion Matrix for VEP](https://github.com/Unknownerror-404/Ensembl_VEP_and_EVO2_Benchmark/blob/main/assets/cm_VEP.png)

### 2. Evo-2

Benchmarking for Evo-2 was conducted by comparing the results produced against those provided by the ClinVar dataset. The following results were obtained:

| Evaluation Criteria | Obtained Value |
|:-------------------:|:---------------|
| Precision           | 0.8182         |
| Recall              | 0.8340         |
| Accuracy            | 0.9046         |
| Specificity         | 0.9309         |
| F1-Score            | 0.8260         |

With confusion matrix as follows:
![Confusion Matrix for Evo-2](https://github.com/Unknownerror-404/Ensembl_VEP_and_EVO2_Benchmark/blob/main/assets/cm_Evo-2.png)
