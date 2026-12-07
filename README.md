# Scaffolded AI Evaluation — EAAI 2027 Supplementary Resources

This repository accompanies the EAAI 2027 paper:

**Check the Facts but Retain the Judgment: Developing Preservice Teachers' Critical AI Literacy through Scaffolded AI Evaluation**

Zhangze Chen, Congcong Ke, Yilin Wang, Qihui Hu, Jia Zhu*  
Zhejiang Key Laboratory of Intelligent Education Technology and Application, Zhejiang Normal University

## Repository contents

- [`supplementary/EAAI27_Supplementary.pdf`](supplementary/EAAI27_Supplementary.pdf): Complete camera-ready supplementary material (Sections S1–S13), covering the 24-indicator rubric and checkable–judgment classification (S1), RQ2 reflection codebook and reliability (S2), MAILS short-form item mapping (S3), four-expert reference and sensitivity analyses (S4), per-indicator challenges and AI concessions (S5), four-expert conditional analyses and AI concession magnitudes (S6), independent 7-model benchmark (S7), RQ1 Holm correction (S8), courseware pool A–D, post-test checks/debriefing, platform configuration, and prompt templates (S9), RQ1 pairwise contrasts (S10), four-expert dependence-aware RQ3 models (S11), representative platform screenshots (S12), and complete 1–5 scoring anchors with illustrative examples for all 24 indicators (S13).
- **Complete 1–5 scoring anchors (bilingual):** [`supplementary/S13_scoring_anchors_and_examples.md`](supplementary/S13_scoring_anchors_and_examples.md) (English) and [`supplementary/S13_scoring_rubric_ZH.docx`](supplementary/S13_scoring_rubric_ZH.docx) (original Chinese scoring manual).
- [`prompts/scoring_prompts.md`](prompts/scoring_prompts.md): Abridged global scoring system prompt, per-tier user-prompt structure, output JSON schema, and low-score evidence rules (Section S9).
- [`prompts/challenge_dialogue_prompt.md`](prompts/challenge_dialogue_prompt.md): Challenge-dialogue system prompt, user-turn structure, JSON response schema, and operational definition of an AI concession (Section S9).
- [`prompts/model_configuration.md`](prompts/model_configuration.md): Summary of the deployed model (`gemini-3-flash-preview`), decoding settings (`temperature = 0`), and API logging windows (Section S9).
- [`rubric/evaluation_indicators.md`](rubric/evaluation_indicators.md): Summary table of all 24 rubric indicators, tiers, operational definitions, and checkable/judgment classifications (Table S1).

## Study rubric configuration note

In the deployed study platform, passing all Level-1 safety gates (all scores > 2) leads to Level-2 grading with L2 mean ≥ 4.0 for Grade A (B ≥ 3.5, C ≥ 2.5, D < 2.5). Because all four slide decks in the participant study (Decks A–D) contained classroom inquiry or practice tasks, conditional indicator AC2 (assessment and feedback quality) applied across all 175 valid structured evaluations (`skipped = false`).

## Scope and privacy

This repository provides research instruments, rubric anchors, prompt templates, and supplementary analyses for reproducibility. In accordance with institutional ethics approval (`ZSRT2026138`), it does **not** release participant-level datasets, raw dialogue logs, identifiable information, or proprietary platform source code.

## Citation

Please cite the EAAI 2027 proceedings version once published:

> Chen, Z.; Ke, C.; Wang, Y.; Hu, Q.; and Zhu, J. 2027. Check the Facts but Retain the Judgment: Developing Preservice Teachers' Critical AI Literacy through Scaffolded AI Evaluation. In *Proceedings of the 17th Symposium on Educational Advances in Artificial Intelligence (EAAI-27)*.
