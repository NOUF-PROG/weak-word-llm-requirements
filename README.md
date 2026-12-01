# LLM-Based Detection and Refinement of Weak-Word Quality Defects in Software Requirements

MSCS811 course project, Taibah University (Fall 2026).
Author: Nouf Hendi. Supervisor: Dr. Abdulmajeed Aljuhani.

## What this project does
A zero-shot study of **Qwen3-4B** (no fine-tuning, no examples in the prompt) on weak-word quality defects in the industrial **QuRE** requirements data. It has two separately evaluated stages:

1. **Detection:** does a whole requirement contain a weak-word defect? Experiment A gives the requirement text only. Experiment B adds all candidate weak words (without their labels).
2. **Oracle-guided refinement:** given the human-confirmed defective words, rewrite the requirement without inventing details, or ask a clarification question.

## Main results (from the report)
| | Experiment A (text only) | Experiment B (text + candidate words) |
|---|---|---|
| Accuracy | 51.29% | 49.68% |
| Precision (defect) | 35.50% | 34.55% |
| Recall (defect) | 80.73% | 79.90% |
| F1 (defect) | 49.32% | 48.24% |
| TP / TN / FP / FN | 486 / 566 / 883 / 116 | 481 / 538 / 911 / 121 |

Test set: 2,051 requirements (602 defect, 1,449 ok). Exact McNemar test: 125 correct only in A vs 92 only in B, p = 0.0296 (accuracy gap 1.61 percentage points).

Refinement: 597 outputs checked by program (364 text changed, 233 unchanged, 596 with a clarification question). One researcher manually reviewed 100 outputs: no defect resolved, meaning kept in 90, no invented content, 98 useful clarification questions. These results describe the reviewed sample only.

## Repository contents
| Path | Description |
|---|---|
| `docs/report.pdf` | Full project report |
| `prompts/detection_v4.txt` | Final detection prompt (Appendix A.1) |
| `prompts/experiment_b_addition.txt` | Extra block used in Experiment B (Appendix A.2) |
| `prompts/refinement_v4.txt` | Final refinement prompt (Appendix A.3) |
| `notebooks/qwen3_4b_full_experiments.ipynb` | Full Colab notebook covering: data preparation, pilots and prompt development (V1-V3), final detection (Experiments A and B, 2,051 requirements), McNemar test, refinement (597 outputs) and human-evaluation sampling. Outputs cleared; code comments are partly in Arabic |

**Dataset:** the QuRE data file is not included because its redistribution terms were not checked. Place `QuRE_Organized.xlsx` (sheet `QuRE Data`) in Google Drive / Colab as the notebook expects (paths such as `/content/drive/MyDrive/QuRE_Organized.xlsx`).

## Setup
Python with the packages in `requirements.txt`. The experiments ran on Google Colab with a Tesla T4 GPU.

Model settings used: `Qwen/Qwen3-4B`, `torch.float16`, `device_map="auto"`, `model.eval()`, chat template with `enable_thinking=False`, `do_sample=False`, `max_new_tokens=10` for detection and `400` for refinement. Any detection output other than `defect` or `ok` is recorded as invalid.

## Limitations
One model, one setup, one industrial dataset; labels follow the Any-Defect rule; one reviewer for the manual check; refinement used the true weak words from the data, so it is not a full detect-then-fix pipeline. See Section 5.3 of the report.
