# Scaffolded AI Evaluation — EAAI 2027 Supplementary Resources

This repository accompanies the EAAI 2027 paper:

**Check the Facts but Retain the Judgment: Developing Preservice Teachers’ Critical AI Literacy through Scaffolded AI Evaluation**

This repository provides the submission supplement, the scoring and challenge-dialogue prompt templates, and the scoring rubric used to evaluate instructional resources.

## Repository contents

- [`supplementary/EAAI27_Supplementary.pdf`](supplementary/EAAI27_Supplementary.pdf): supplementary PDF supplied with submission 74, covering Sections S1–S12.
- **S14. Scoring anchors and illustrative examples.** The [original Chinese scoring manual (Word)](supplementary/S14_scoring_rubric_ZH.docx) and the [English indicator tables](supplementary/S14_scoring_anchors_and_examples.md) give a descriptor and examples for each score from 1 to 5 on all 24 indicators.
- [`prompts/scoring_prompts.md`](prompts/scoring_prompts.md): abridged global scoring system prompt, per-tier user-prompt structure, output schema, and low-score rules reproduced from Section S9.4.
- [`prompts/challenge_dialogue_prompt.md`](prompts/challenge_dialogue_prompt.md): challenge-dialogue system prompt, user-turn structure, response schema, and operational definition reproduced from Section S9.5.
- [`prompts/model_configuration.md`](prompts/model_configuration.md): concise summary of the model and call configuration reported in Sections S9.2–S9.3.
- [`rubric/evaluation_indicators.md`](rubric/evaluation_indicators.md): 24 indicator names, operational definitions, tiers, and checkable/judgment classifications reproduced from Table S1.

## Scope and privacy

This is a research-materials repository, not a release of the PRISM platform source code. It does **not** include participant-level datasets, identifiable information, raw dialogue logs, or private experimental records.

The prompt files reproduce the excerpts and templates disclosed in Sections S9.4–S9.5. Table S1 gives the operational definitions and classifications for all 24 indicators.

## Citation

Please cite the associated EAAI 2027 paper using its final proceedings citation once available. Until then, cite the paper by its title and conference (EAAI 2027).

## Version note

The PDF matches the supplementary material in the EAAI 2027 submission archive for paper 74 byte for byte. Its title page identifies it as the anonymous submission version. The later manuscript refers to the full scoring anchors and examples as S14. This repository supplies them separately in the April 2026 Chinese scoring manual and in an excerpt from the project's existing English translation.

The April manual sets the L2 mean for grade A at 4.5 or higher. The scoring and report-export functions in the June 8 deployment archive use 4.0 or higher after the L1 safety check. Table S1 and the manual mark AC2 (assessment and feedback quality) as conditional. The June 8 archive sets the AC2 conditional flag to false. The exact server build used for individual study calls has not been independently verified.
