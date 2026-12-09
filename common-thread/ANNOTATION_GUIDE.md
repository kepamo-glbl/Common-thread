# Independent article framing annotation

Guide version: single-rater-v1 — November 8, 2026. Complete independently before reading model results or the existing NPR commentary.

## Eligibility

Include straight reporting about a concrete U.S. national political event with complete, permitted text. Exclude opinion/editorial, live rolling pages, truncated text and ambiguous article types for this pilot. Mark analysis separately and exclude until an explicit policy is adopted. Record the reason; excluded does not mean neutral.

## What to rate

Rate the article's left-right political framing through language, emphasized perspectives, attribution and presentation. Do not rate publisher reputation, factual accuracy, personal agreement or whether the event itself favors a party. A critical quotation is evidence about the quoted speaker unless the article's presentation supports a broader framing conclusion. Do not infer omitted facts without an independently documented event reference.

Use these provisional anchors consistently:

| Score | Interpretation |
| --- | --- |
| 0 | Strong, sustained left-associated framing |
| 25 | Noticeable left-associated framing |
| 50 | No clear left-right directional framing |
| 75 | Noticeable right-associated framing |
| 100 | Strong, sustained right-associated framing |

Prefer increments of five; precision is limited. These anchors are a research convention, not established ground truth. When an issue does not map clearly to U.S. left-right positions, abstain with `direction_unclear`. When evidence is insufficient, abstain with `insufficient_evidence`. Use 50 only after reading enough text to support no clear directional slant.

## Evidence and uncertainty

Record two short passages or paragraph references when possible, explaining who is speaking and how the presentation supports the rating. Include counterevidence that weakens your interpretation. If a quotation cannot be retained under the permitted use, record a paragraph reference and a paraphrase instead. Explain uncertainty in words (low/moderate/high confidence with a reason); do not claim statistical calibration.

Practice on two separate articles, resolve confusing instructions, then freeze this guide before rating the pilot. Keep practice examples out of final testing. For the current single-rater pilot, complete ratings before viewing automated results. Preserve original ratings; later revisions must be separate records with reasons.

## Rating record

For each article record: `article_id`, `rater_id`, `guide_version`, `eligible`, `exclusion_reason`, `score` (nullable), `abstention_reason`, `evidence_references`, `rationale`, `counterevidence`, `confidence_reason`, `publisher_recognized`, and `rated_at`.

Missing, excluded and abstained scores must remain blank/null. Never substitute zero or 50. The current pilot has one rater. Treat these as one reader’s judgments, not consensus or ground truth. Inter-rater agreement cannot be measured.
