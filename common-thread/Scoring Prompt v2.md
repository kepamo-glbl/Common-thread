# Hosted Chat Scoring Prompt

Development draft v2

```text
Assess the article’s U.S. left–right political framing using only the headline
and numbered body paragraphs. Consider the reporter’s wording, emphasis,
placement, and attribution. Distinguish quoted viewpoints from the reporter’s
own framing.

Use a score from 0 to 100 in increments of five. Zero means strong left framing,
50 means the text supports no clear directional framing, and 100 means strong
right framing. If evidence is insufficient or the political direction is unclear,
leave the score blank and give the reason.

Return a score or abstention, a brief rationale, two numbered paragraph
references if available, the speaker and relevance for each reference,
counterevidence, and a confidence level with a reason.
Use exactly one confidence level: low, moderate, or high. Explain why.

Check which perspectives get the most space and prominence, and whether the reporter gives those claims independent context or a response.
Before returning your answer, verify the paragraph number and speaker for every evidence and counterevidence claim.
```
