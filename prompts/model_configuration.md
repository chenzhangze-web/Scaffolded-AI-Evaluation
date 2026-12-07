# Model configuration (paper supplement, Sections S9.4–S9.5)

The study used Google Gemini 3 Flash Preview for evaluation-scoring and challenge-dialogue calls. The paper states that temperature was fixed at 0 for both call types. The scoring calls included the rubric prompt, extracted slide text and speaker notes, and page-ordered slide images. Challenge-dialogue calls additionally included the indicator code, current score, current AI reasoning, prior dialogue turns, and the participant's challenge message.

The paper's S9.4 contains the model rationale and Table S10 lists per-call settings. S9.5 reports the API-call windows. Consult `../supplementary/EAAI27_Supplementary.pdf` for the full published description.

This document summarizes only configuration details explicitly reported in the paper; it is not a complete API deployment specification.
