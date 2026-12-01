
# Mohammad H. Abbasi

**Research Software Engineer & Senior Data Scientist · Stanford Translational AI Lab (STAI)**
*Biomedical Imaging · Neuroinformatics · Reproducible Research Software*

I develop and maintain open-source research software infrastructure for large-scale biomedical imaging and neuroscience research at Stanford University. My work focuses on standards-aware preprocessing pipelines, automated quality control, and reproducible deployment for NIH-funded studies in Alzheimer's disease (AD/ADRD), Parkinson's disease, and related neurodegenerative disorders.

I work as the engineering counterpart to research projects spanning neuroimaging and large-scale biomedical data integration.

---

## 🧠 Open-Source Biomedical Imaging Pipelines

### [sMRI Processing Pipeline](https://github.com/mhabbasiit/sMRI) — `v1.0.0`

End-to-end structural MRI preprocessing framework:

* SynthStrip-based brain extraction
* MNI152 registration
* N4 bias-field correction
* Intensity normalization
* Automated overlay-based QC reporting
* Cluster-ready execution

https://github.com/user-attachments/assets/a3bdbede-60ce-48dc-a8a7-bae53bd3f019

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.17503175.svg)](https://doi.org/10.5281/zenodo.17503175)

---

### [DTI Processing Pipeline](https://github.com/mhabbasiit/DTI) — `v1.0.0`

Lightweight, reproducible diffusion MRI preprocessing and QC framework:

* Eddy-current and motion correction
* Tensor fitting and diffusion feature extraction
* Automated quality-control visualization
* BIDS-compatible organization

https://github.com/user-attachments/assets/ba1ad08d-713d-4405-b3bc-e73d8633d50b

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.17503170.svg)](https://doi.org/10.5281/zenodo.17503170)

---

### [fMRI Processing Pipeline](https://github.com/mhabbasiit/fmri) — `v1.0.0`

BIDS-compatible functional MRI preprocessing pipeline:

* Motion correction
* Registration and normalization
* Automated QC reporting
* BIDS-compatible workflow structure
* Cluster-ready execution

https://github.com/user-attachments/assets/17044e5d-eb10-493c-95bf-a67950b0aaa3

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.17503176.svg)](https://doi.org/10.5281/zenodo.17503176)

The same pipelines are mirrored in the lab organization: [github.com/stanfordtailab](https://github.com/stanfordtailab).

---

## 🤖 Brain MRI Question Answering

### [NeuroQA](https://github.com/mhabbasiit/neuroqa) — `v1.1`


### [Website](https://neuroqa.stanford.edu) — `v1.1`



Visual question answering benchmark on 3D brain MRI:

* 56,948 question–answer pairs over 12 neuroimaging datasets and 11 question categories
* Yes/No, multiple-choice and open-ended questions
* Reference answers from FreeSurfer volumetry, clinical and demographic metadata, image headers and radiology reports
* Ready-to-use questions for six public datasets; generators for the data-use-agreement datasets
* Scoring code used for all reported results

---

### [EVA-Reason](https://github.com/mhabbasiit/eva-reason)

https://github.com/user-attachments/assets/25ba5d68-2278-437b-81e7-57d989b58ee4

Adaptive evidence acquisition for neuroimaging reasoning:

* Vision-language model (Qwen2.5-VL-3B with LoRA) that answers brain MRI questions by calling measurement tools
* Tools for regional volumes, left–right comparisons, ratios and normative z-scores
* Full pipeline from raw MRI to training data, training and evaluation
* Recomputation of the reported accuracies and paired tests from aggregate counts

---

## ⚙️ Engineering Principles

The pipelines follow these practices:

* **Tagged, versioned releases** (v1.0.0)
* **Automated quality-control reports** with overlay visualizations
* **BIDS-compatible** input/output organization
* **Cluster-ready** Slurm execution workflows
* **MIT License** for permissive academic reuse
* **Zenodo DOI archiving** for citable releases

In progress: pinned dependency files, container images, and automated tests.

---

## 🧬 Focus Areas

* Reproducible neuroimaging preprocessing pipelines
* Automated MRI quality control
* Normative modeling of brain MRI across the lifespan
* Standards-aware biomedical data engineering

---

## 🏫 Research Affiliation

**[Stanford Translational AI Lab (STAI)](https://stai.stanford.edu/)**
School of Medicine · Department of Psychiatry & Behavioral Sciences
PI: Ehsan Adeli, PhD

The pipelines and infrastructure developed here support ongoing AD/ADRD and Parkinson's disease imaging analyses across NIH-funded studies in the Adeli lab.

---

## 📚 Selected Contributions

* Open-source MRI preprocessing and QC frameworks: sMRI, DTI, and fMRI
* Scalable neuroimaging workflows on HPC clusters
* Standards-aligned biomedical data pipelines
* Automated quality-control reporting
* NeuroQA: brain MRI reasoning benchmark under review (https://neuroqa.stanford.edu)
* EVA-Reason: tool-using vision-language model for brain MRI question answering

---

## 📫 Contact

* 📧 [mabbasi@stanford.edu](mailto:mabbasi@stanford.edu)
* 🌐 https://stanford.edu/~mabbasi/
* 🔗 [ORCID](https://orcid.org/0009-0006-1810-4387)
