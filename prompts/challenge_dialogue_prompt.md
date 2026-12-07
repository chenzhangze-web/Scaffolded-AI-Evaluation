# Challenge-dialogue prompt (paper supplement, Section S9.7)

**Source:** *Check the Facts but Retain the Judgment: Developing Preservice Teachers’ Critical AI Literacy through Scaffolded AI Evaluation*, Supplementary Material, S9.7.

## System prompt used for study participants

The paper reports that the platform system prompt varied with the user-role setting. All study participants were registered as preservice teachers and received:

```text
You are a score-review assistant for pre-service teachers.
Explain the rationale and update the score only when justified.
```

## User-turn structure

```text
Indicator: [indicator code]
Current score: [current score]
Current reasoning: [current AI reasoning]

### Resource Content
[extracted slide text and speaker notes]
[page-ordered slide images]

[participant’s challenge message]
```

Prior turns in the challenge dialogue were included as chat history.

## Expected response shape

```json
{
  "reply": "string",
  "score_updated": true,
  "new_score": 4,
  "new_reasoning": "string"
}
```

## Operational definition reported in the paper

An AI concession in RQ3 is a response with `score_updated` set to `true` and a recorded post-challenge score different from the original score.

**Scope note:** This file reproduces the prompt text and message structure disclosed in S9.7. It does not claim to provide undisclosed platform code, hidden system instructions, participant messages, or complete production logs.
