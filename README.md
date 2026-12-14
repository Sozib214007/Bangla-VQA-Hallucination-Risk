Evidence-Guided Hallucination Risk Estimation and Selective Answering for Bangla VQA

Overview

This repository contains the research implementation and reproducibility materials for the thesis titled:

Evidence-Guided Hallucination Risk Estimation and Selective Answering for Bangla Visual Question Answering.

The study investigates a post-generation heuristic risk-estimation framework for Bangla Visual Question Answering (VQA) using the pretrained Qwen2.5-VL-3B-Instruct model.

The framework combines three evidence signals:

1. Question-side subword density.
2. Visual-token attention mass.
3. Blank-image answer similarity.

The resulting risk score is used by a selective-answering policy to either return the original generated answer or abstain. The framework does not fine-tune the model or regenerate/correct its answers.

Model and Dataset

- Model: Qwen/Qwen2.5-VL-3B-Instruct
- Dataset: [BangladeshiVQA](https://huggingface.co/datasets/tanim494/BangladeshiVQA)
- Dataset revision: `cdb2c569f6d18554d9d20ddb9b4321089d54a649`
- Main test split: 718 QA pairs
- Validation calibration subset: 60 QA pairs
- Human-evaluated subset: 120 QA pairs across 77 images

The BangladeshiVQA dataset is not redistributed in this repository. Users should obtain it from its original source and follow its license and image-use conditions.

Repository Contents

The repository provides the research notebook, experiment configuration, selected result files, and reproducibility materials used in the study.

These materials cover baseline evaluation, evidence extraction, validation-based calibration, human evaluation, selective-policy predictions, component ablation, and image-level bootstrap analysis.

Experimental Setup

The experiments use a pretrained Qwen2.5-VL-3B-Instruct model without additional fine-tuning.

The methodology uses manually fixed evidence weights and a validation-derived threshold. The implementation and recorded experiment configuration are provided in this repository.

Reproducibility

To reproduce the experiments, users need:

- The specified BangladeshiVQA dataset revision.
- The recorded model and generation settings.
- The experiment manifest and random seeds.
- The required Python dependencies.
- The relevant prediction, annotation, calibration, ablation, and bootstrap result files.

See the notebook and experiment documentation for implementation details.

Dataset Attribution

Tanim, A. K., and Saha, D. (2026). BangladeshiVQA. Hugging Face Datasets. DOI: https://doi.org/10.57967/hf/10089.

The dataset annotations are provided under CC BY-NC 4.0. Images remain under their original ownership.

Research Scope

This repository focuses on heuristic hallucination-risk estimation and selective answering for Bangla VQA. The reported results should be interpreted within the evaluated model, dataset, and human-evaluation subset.

The framework should not be interpreted as a complete hallucination-correction system.