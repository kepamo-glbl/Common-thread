# Single-rater workbook

Protocol: single-rater-v1, November 8, 2026. Target: 18 rated articles plus two practice articles. Keep model outputs hidden until your original ratings are complete.

## Select the sample before rating

The current source roster is Fox News, CBS News, MS NOW, PBS, NBC News, NPR, Washington Examiner, Newsweek, and TIME. Use `List of Article Data V2.md` for the selected articles. For syndicated articles, record both the host outlet and the originating byline.

1. Use one fixed publication window, November 3–December 3, 2026, inclusive. A fixed window avoids continually changing your sample.
2. Choose six distinct, concrete developments in U.S. national politics. Aim to span immigration, the economy/budget, elections, and at least one other issue. An individual vote, ruling, announcement or enforcement development is an event; “immigration” alone is not. Document your six choices before assessing their framing.
3. For each event, collect three straight-news articles from three different curated sources covering the same development, preferably published within 48 hours of it. Exclude opinion, analysis, live blogs, incomplete text and duplicate/wire republications. Across the set, aim for at least six source brands; do not choose articles because you expect a particular score or use publisher ratings as labels.
4. Use complete text you are permitted to read/use. Save article URL, headline, source, publication date, event ID and access basis in a private manifest. An inability to access a story is a recorded gap, not a reason to bypass restrictions. If an event lacks three eligible articles, replace it before rating, recording why. Do not force a left/center/right outlet quota.
5. Assign event IDs E01–E06 in chronological order. Before any model development, put E02 and E05 in the final test set and the other four in development. This is a reproducible allocation, not a random or representative sample. Keep every related event/duplicate family in one split; if two events overlap, replace one before freezing the manifest. Final tests must remain unopened during model tuning.
6. If an outlet-held-out test is not feasible while preserving event separation, report it as not performed. Do not sacrifice event separation to create it.
7. Give articles neutral IDs, such as E01-A, E01-B, E01-C. Hide mastheads, authors and URLs during rating when practical, but preserve headline/body content and note if you recognize the source. Shuffle reading order before starting and record it.

Do not use the previously annotated NPR immigration article as a final test example: prior AI commentary may anchor your judgment. Use it for practice instead. A second practice article should cover a different issue. Finish practice and settle guide wording before rating the 18 pilot articles.

This is a small, purposively selected sample. Record access gaps and selection choices; results do not generalize to all news coverage.

## Rate each article

Allow roughly 10–15 minutes per article, split across several sessions; this is a planning estimate. Read the full article before deciding.

1. Eligibility: complete straight-news reporting about the selected development? If no, record an exclusion reason and leave the score blank.
2. Write a one-sentence description of the article’s main emphasis before assigning a number.
3. Examine headline/lead, reporter wording, whose perspectives dominate, how claims are attributed, and relevant counterperspectives actually present. Distinguish the reporter’s framing from a quoted person's opinion. An event unfavorable to a party is not itself evidence of slant.
4. Direction: does the article’s presentation consistently favor a recognizable U.S. left-associated or right-associated interpretation? A concern such as cost, rights or public safety does not by itself establish direction. Explain the issue-specific connection rather than counting keywords.
5. Strength: use the anchor table below, then adjust by five points if you can explain why. Do not mechanically average language/source/headline subscores; these are prompts for judgment, not a validated formula.
6. Record two short evidence references if available, identify the speaker, explain their connection to the rating, and record counterevidence. Prefer paragraph references/paraphrases if excerpt retention is unresolved. One weak clue is insufficient for a strong score.
7. Record low/moderate/high confidence and a plain-language reason. If direction or evidence is unclear, abstain and leave the numeric field blank. Confidence is subjective, not a statistical probability.
8. Save your original rating before viewing automated results. Do not revise it to match a model. Any later correction needs a separate value and reason.

| Score | Working anchor |
| --- | --- |
| 0 / 100 | Strong, sustained left / right framing across the article; use sparingly |
| 25 / 75 | Noticeable left / right framing, supported by multiple aspects of presentation |
| 40 / 60 | Mild but discernible left / right framing, with meaningful counterevidence or limited strength |
| 50 | Enough evidence to conclude no clear left-right direction; not “I am unsure” |
| Blank | Abstain: insufficient evidence or direction unclear; never substitute 50 |

Illustration: an attributed quote calling a policy “cruel” does not automatically make the article left-framed. Ask whether the headline, reporter narration and overall treatment adopt that interpretation, or whether the quote is one clearly attributed perspective among several. The same rule applies to right-associated arguments. Do not score factual accuracy, whether you agree, or the outlet’s reputation.

## Copy this record for each article

- Article ID:
- Rater ID: R1
- Guide version: single-rater-v1
- Rated at (date/time):
- Eligible: yes / no
- Exclusion reason (if any):
- Main emphasis (one sentence):
- Score (0–100 in increments of five, or blank):
- Abstention reason (if blank): insufficient_evidence / direction_unclear / excluded
- Evidence 1 (paragraph, speaker, and interpretation):
- Evidence 2 (paragraph, speaker, and interpretation):
- Counterevidence:
- Overall rationale:
- Confidence: low / moderate / high
- Confidence reason:
- Publisher recognized: yes / no

Keep the selection manifest separate from debranded rating records. Ratings are one reader’s reference judgments, not objective labels. Report model error against R1 alongside scored coverage, abstentions and explanation failures. Compare with always predicting 50 on the same eligible cases. Six test articles support case-level observations, not a reliable population accuracy estimate.
