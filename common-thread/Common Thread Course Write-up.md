# Common Thread Article Framing Pilot

December 6, 2026

Common Thread is a local browser prototype for comparing straight-news coverage of the same political event. This pilot asked how closely a hosted language model could match one reader’s judgments about political framing and whether the model’s evidence supported its explanations. Across six held-out articles, the workflow scored four and abstained on two. On the four scored cases, its mean absolute error was **7.5 points on a 100-point scale**, equal to a baseline that assigns every article 50.

## Article selection and ratings

The pilot used 18 articles from eight outlets, published within the November 3–December 3, 2026 selection window. Three articles covered each of six events spanning immigration, the economy and federal budget, elections, and U.S. foreign policy. Publisher links and wire-service attribution are recorded in the manifest. An overlapping AP follow-up was replaced with an independently authored TIME article before the final set was used. [Article manifest](List%20of%20Article%20Data%20V2.md)

Kevin independently rated each article on a 0–100 scale. Scores below 50 indicate left-associated framing, scores above 50 indicate right-associated framing, and 50 indicates enough evidence to judge that the framing has no clear left–right direction. The rubric examines reporter wording, placement, emphasis, and whose perspectives receive direct attention. The human records include evidence, counterevidence, and confidence. Four events, comprising 12 articles, were designated for development. The October jobs report and the December 11 funding deadline, comprising six articles, were reserved for testing. [Annotation guide](ANNOTATION_GUIDE.md) · [Human rating record](Record%20Rating%20Form.md) · [Pilot plan](PILOT_PLAN.md#frozen-hosted-evaluation-procedure)

## Scoring procedure

Two fictional examples tested the response format. Two real development articles then informed revisions to score anchors, citation checks, and sourcing analysis. For the held-out articles, the workflow used the frozen v3 prompt with each article’s headline and numbered body paragraphs. The inputs omitted human ratings and page furniture and masked explicit publisher self-references where applicable. The model returned a score or abstention, supporting paragraphs, counterevidence, and qualitative confidence. The review checked paragraph numbers, speaker attribution, and whether the cited text supported the explanation. [Frozen prompt](Scoring%20Prompt%20v3.md) · [Held-out inputs](Held-out%20Copilot%20Inputs)

The planned Copilot setup shifted to separate ChatGPT conversations after inconsistent model labels and a workspace-connected attempt that read a prior response. That workspace-connected attempt was excluded. Exact model versions were unavailable, and the picker label was unconfirmed on some retained runs. The results describe the collected hosted workflow. The six cases cover two events and use one human reference rater, so they offer case-level findings about agreement and explanation quality. [Protocol and limitations](Held-out%20Evaluation%20Summary.md#protocol-and-limitations)

## Held out results

| Article | Event | Human | Model | Model error | Always-50 error |
| --- | --- | ---: | ---: | ---: | ---: |
| E02-A | October jobs report | 45 | 60 | 15 | 5 |
| E02-B | October jobs report | 50 | Abstained | — | 0 |
| E02-C | October jobs report | 50 | 60 | 10 | 0 |
| E02-D | December 11 funding deadline | 40 | 40 | 0 | 10 |
| E02-E | December 11 funding deadline | 65 | 60 | 5 | 15 |
| E02-F | December 11 funding deadline | 45 | Abstained | — | 5 |

The model scored **4 of 6 articles (66.7% coverage)**. On those four, model absolute errors totaled 30 points and baseline absolute errors also totaled 30 points. The baseline scored all six with a mean absolute error of 5.8 points. The two abstentions remain blank in the numeric comparison. [Detailed evaluation and response records](Held-out%20Evaluation%20Summary.md)

- **Agreement with supporting evidence.** E02-D matched the human score of 40. The model identified the reporter’s early voter-mandate framing and negative wording about the funding bill, then cited later Republican counterarguments.
- **Score and rationale conflict.** E02-A returned 60 while describing mild left-associated framing, which the rubric anchors at 40. The evaluation uses the raw 60. The explanation also overlooked high interest rates as another hiring factor in paragraph 15. The updated response gives 40, consistent with mild left-associated framing, and identifies both high interest rates and Trump’s trade policies. Its absolute error is 5 points against my rating of 45. Substituting 40 would lower the mean absolute error to 5.0 on the same four scored articles. The primary analysis uses the original response. [Updated response and audit](Held-out%20Copilot%20Results/E02-A%20Updated%20Response%20and%20Audit.md)
- **Abstentions and attribution.** E02-B saw positive economic emphasis and abstained on political direction, while the human rating was 50. E02-F abstained on an intraparty strategy story and called a paraphrased Republican aide’s warning a direct quote. The additional E02-F response repeated both the abstention and the attribution error.

## Development follow-up

After freezing the v3 prompt, we collected responses for the ten development articles that had yet to be scored. All 18 articles now have hosted responses, with 16 numeric scores and two held-out abstentions. On the ten later development cases, the model averaged 9.0 points of absolute difference from my ratings. Always assigning 50 averaged 8.0 points on those cases. Seven model scores were lower, two were higher, and one matched. In E03-E, my rating used a caption and related link that the model’s input excluded. E04-A also showed how an explanation can infer a political implication and mistake a paraphrase for a direct quotation. The follow-up results describe these development cases. The original held-out figures above provide the pilot comparison. [Development findings and audits](Development%20Follow-up%20Summary.md)

## API reproducibility check

I reran the same frozen v3 scoring inputs through the OpenAI Responses API three times per article. All 54 calls used SDK 2.48.0 and returned the requested undated model ID, `gpt-6-luna`. The API metadata verifies the returned ID. An exact dated build remains unknown. For each article, I compared the median of the numeric API scores with my independent rating, then calculated the average absolute error by split. Abstentions and parser flags stayed outside the numeric median. [API summary](API%20Reproducibility%20Runs/20261207T191748.483080Z/API%20Reproducibility%20Summary.md)

| Articles compared | API median error | Always-50 error | API direction agreement |
| --- | ---: | ---: | ---: |
| Six held-out articles | 4.17 | 5.83 | 5 of 6 |
| Twelve development articles | 12.50 | 8.33 | 8 of 12 |

On the four held-out articles both workflows scored, the API median error was **5.00 points** against **7.50** for the original chat scores and the neutral baseline. The API medians beat the baseline on the held-out events and fell behind it on the development events. The results describe a small sample with one human rater and two test events. The articles were sent to a third-party API.

I checked the first API response to each article against the numbered source text. Five of the 18 first responses used a number on the opposite side of 50 from their own explanation. For example, the NPR congressional-control story received **60 in all three API batch runs**, while the first response called its framing mildly left. The selected original chat score and my human rating were both 40. One response was classified as an abstention and one explicit abstention in a different format was flagged for manual review. Raw scores and statuses were preserved. [Evidence audit](API%20Reproducibility%20Runs/20261207T191748.483080Z/API%20Reproducibility%20Evidence%20Audit.md)

## Prototype and conclusion

The Python and SQLite prototype groups manually imported article metadata by event. It supports event and headline search, source coverage indicators, original publisher links, and metadata export. The hosted scoring runs and evidence review took place separately. The local app displays article metadata and an **Unscored** state. A separate browser mockup displays the saved human and hosted results for all six events. [Framing comparison](Common%20Thread%20Event%20Framing%20Comparison.html) [Prototype setup](README.md) · [Demo walkthrough](Common%20Thread%20Demo%20Walkthrough.md)

The original chat test tied the neutral baseline on its four scored cases. The API check showed that a repeated score can still conflict with the explanation. That added the ability to identify disagreements about source prominence and catch citation or attribution mistakes. A larger pilot could use a dated model snapshot, check score–rationale consistency before displaying scores, and compare results against multiple independent raters across more events.

## Acknowledgments

Created with assistance from OpenAI Codex/ChatGPT for the prototype and evaluation workflow, evidence checks, calculations, and drafting this write-up. Hosted scoring responses are credited in the individual run records. Human review of this write-up is pending. Kevin supplied the independent human ratings.
