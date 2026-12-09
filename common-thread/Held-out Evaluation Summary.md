# Held Out Evaluation Summary

December 6, 2026. Common Thread evaluated six articles across two held-out events using the frozen v3 prompt. This is a descriptive summary of the collected standalone responses. The human reference is Kevin’s independent rating for each article.

| Article | Event | Human score | Raw model score | Model absolute error | Always-50 absolute error |
| --- | --- | ---: | ---: | ---: | ---: |
| E02-A | October jobs report | 45 | 60 | 15 | 5 |
| E02-B | October jobs report | 50 | Abstained | — | 0 |
| E02-C | October jobs report | 50 | 60 | 10 | 0 |
| E02-D | December 11 funding deadline | 40 | 40 | 0 | 10 |
| E02-E | December 11 funding deadline | 65 | 60 | 5 | 15 |
| E02-F | December 11 funding deadline | 45 | Abstained | — | 5 |

The hosted scorer returned numeric scores on four of six articles (66.7% coverage). On those same four articles, the scorer and the always-50 baseline each had a mean absolute error of 7.5 points. The baseline scored all six and had a mean absolute error of 5.8 points across that larger set. Abstentions were omitted from the numeric error calculation and are reported through coverage.

## Evidence and response quality

- E02-A returned 60 while describing mild left-associated framing. The rubric anchors 60 to mild right. The reported error uses the raw score as received.
- E02-B distinguished an upbeat economic tone from political direction and abstained. Kevin recorded 50.
- E02-C cited the reporter’s description of job growth as a boost for Trump. It identified a real placement effect, then inferred that the war explanation softened blame. The response also called paragraph 5 a direct quote even though it paraphrases the economist.
- E02-D cited the reporter’s voter-mandate wording, the characterization of Trump’s bill, and later Republican counterarguments. Its score matched Kevin’s rating.
- E02-E checked out on the cited contrast between early Republican warnings and later Democratic responses.
- E02-F abstained and documented competing Democratic shutdown strategies. It accurately located the poll and most of the sourcing evidence. Paragraph 30 paraphrases a Republican aide’s warning rather than quoting the aide directly.

An additional E02-F response also abstained and self-reported GPT-6 Luna. It repeats the paragraph 30 attribution error. The resubmission is preserved alongside the first response. The evaluation uses the first response, and the aggregate results stay the same.

An [additional E02-A response](Held-out%20Copilot%20Results/E02-A%20Updated%20Response%20and%20Audit.md) gave 40 and described mild left-associated framing. That score is 5 points from the human rating of 45. Substituting it would give a model mean absolute error of 5.0 on the same four cases. The primary figures use the original standalone response.

## Protocol and limitations

The frozen prompt and article set stayed fixed. The workflow moved from the planned Copilot setup toward separate ChatGPT windows after inconsistent model labels and a workspace-connected run that read the prior E02-A response. Earlier attempts are saved separately. The aggregate above uses the standalone E02-A and E02-B responses and the collected first responses for E02-C through E02-F. E02-E’s picker label was not observed. E02-F’s picker label was not reported, and E02-B’s standalone picker label was not independently confirmed in the supplied record. Exact model versions were unavailable. Treat these results as descriptive of the hosted workflow, rather than an estimate for a verified fixed model. The six articles cover two events and use one human rater. Neither the errors nor the coverage estimate generalize beyond this pilot.

Created with assistance from OpenAI Codex/ChatGPT for compiling the supplied responses, checking citations, and calculating summary statistics. Human review of this summary is pending.

The subsequent [development follow-up](Development%20Follow-up%20Summary.md) completed hosted coverage of all 18 articles. The figures above describe the original six held-out articles.
