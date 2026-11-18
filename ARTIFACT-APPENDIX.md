# Artifact Appendix

Paper title: **Understanding Help Seeking for Digital Privacy, Safety, and Security on Reddit**

Requested Badge(s):
  - [x] **Available**
  - [ ] **Functional**
  - [ ] **Reproduced**

## Description

1. **Paper**: *Understanding Help Seeking for Digital Privacy, Safety, and Security on Reddit*, by Kurt Thomas, Sai Teja Peddinti, Sarah Meiklejohn, Tara Matthews, Amelia Hassoun, Animesh Srivastava, Jessica McClearn, Patrick Gage Kelley, Sunny Consolvo, and Nina Taft.
2. **Artifact**: This artifact provides the datasets and supporting scripts associated with the [Help-seeking paper](https://arxiv.org/abs/2601.11398) at [https://github.com/google/helpseeking](https://github.com/google/helpseeking), licensed under the Apache License 2.0:
   - **Final annotated help-seeking dataset (`datasets/helpseeking.jsonl.zip`)**: Over 4 million Reddit posts (2021–2025) where users sought help with digital privacy, safety, or security, annotated across nine topic categories (`account_tools`, `privacy_tools`, `safety_tools`, `security_tools`, `compromise`, `platform_actions`, `scams`, `harassment`, and `data_concerns`).
   - **Golden datasets (`datasets/helpseeking_expert_inclusion_labels.jsonl`, `datasets/helpseeking_expert_topic_labels.jsonl`)**: Expert-labeled golden datasets for our help-seeking definition (inclusion) and nine help-seeking topics, annotated by researchers using the codebook provided in the paper's Appendix.
   - **HelpBench (`datasets/helpbench.jsonl` & `datasets/helpbench_expert_rater.jsonl`)**: A 450-question benchmark with expert-developed scoring rubrics and ground-truth expert-scored model responses for evaluating LLM help-giving quality.
   - **Autorater & scoring scripts (`scripts/autorater.py`, `scripts/scoring.py`, `tests/test_scoring.py`)**: Prompt templates and scoring utilities for running rubric-based evaluations.

   *Note on scope*: Consistent with the [Help-Seeking paper's](https://arxiv.org/abs/2601.11398) Open Science statement, the full two-billion-post Reddit crawl, internal crawler, and fine-tuned Gemini 1.5 / Gemini 2.0 Flash model and LoRA weights are not included due to Reddit data policies, technology restrictions, and closed-source model restrictions. All codebooks and classification/annotation prompts are published in the paper's Appendix, and tuning parameters and train/validation/test breakdowns are detailed in Section 3 of the [Help-seeking paper](https://arxiv.org/abs/2601.11398).

### Security/Privacy Issues and Ethical Concerns

This artifact contains no executable exploits, malware, or system-modifying code, and poses no security risk to the evaluator's machine.

Access to Reddit data is governed by Reddit's policies, which preclude publicly redistributing post content and associated metadata. As discussed in the paper's Ethics Considerations, none of the Reddit-derived datasets—neither the final annotated dataset (`datasets/helpseeking.jsonl.zip`) nor the golden datasets (`datasets/helpseeking_expert_inclusion_labels.jsonl`, `datasets/helpseeking_expert_topic_labels.jsonl`)—contain any post content or user identifiers; they provide only post `permalink`s and labels so deleted or removed posts remain inaccessible.

## Environment

### Accessibility

The artifact is publicly hosted on GitHub under the Apache License 2.0:
- Repository: [https://github.com/google/helpseeking/tree/main](https://github.com/google/helpseeking/tree/main)

Note that `datasets/helpseeking.jsonl.zip` is stored using Git LFS; ensure `git-lfs` is installed when cloning (`git lfs pull`) to retrieve the full compressed dataset.

## Notes on Reusability

Researchers can reuse and build upon this artifact to:
- **Study help-seeking trends**: Analyze real-world user privacy, safety, and security help-seeking needs across the nine annotated topic dimensions (retrieving post text via the provided permalinks where permitted).
- **Replicate data collection**: While the two billion crawled posts and internal crawler cannot be shared, researchers seeking to replicate the collection infrastructure can use alternatives such as Reddit's API or Pushshift, subject to those tools' data restrictions.
- **Replicate or train classifiers**: Using the golden datasets (`datasets/helpseeking_expert_inclusion_labels.jsonl` and `datasets/helpseeking_expert_topic_labels.jsonl`) together with the codebook and prompts in the paper's Appendix and the tuning parameters/splits in Section 3, researchers can train comparable classifiers via Google Vertex AI's tuning API, other closed-weight tuning interfaces, or open-weight models.
- **Benchmark help-giving and autoraters**: Evaluate new LLMs or prompting strategies on `HelpBench` (`datasets/helpbench.jsonl`) using `scripts/autorater.py` and `scripts/scoring.py`, and validate autorater prompts/models against human expert judgments in `datasets/helpbench_expert_rater.jsonl`.
