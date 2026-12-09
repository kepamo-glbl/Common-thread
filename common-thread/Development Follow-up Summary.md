# Development Follow-up Summary

December 6, 2026

Common Thread has hosted responses for all 18 articles. The 12 development articles all received numeric scores. The six held-out articles received four numeric scores and two abstentions. Two development articles informed the scoring prompt. The remaining ten were run afterward using the frozen v3 prompt.

## Follow-up findings

- On the ten later development runs, the model averaged **9.0 points of absolute difference** from Kevin’s independent ratings. Assigning 50 to those same ten cases averaged **8.0 points**. Seven model scores were lower than the corresponding human ratings, two were higher, and one matched.
- The three immigration articles all leaned left in both sets of ratings. The model gave them a stronger left lean by 15, 10, and 5 points, respectively.
- For E03-E, the model rated the body mildly left at 40, while Kevin rated the article slightly right at 55. The human rating used a photo caption and related link about Soros outside the model’s input. The two ratings covered different material.
- For E04-A, the model read a possible Democratic demand for more support as a complication for peace talks and counted a paraphrase of Zelenskyy as a direct quote. E04-C’s primary quotations and speaker attributions checked out.

Across all 12 development cases, the selected hosted scores and the always-50 baseline each averaged **8.3 points of absolute difference**. This is descriptive because two cases informed the prompt. The ten later responses identify GPT-6 Luna. Exact builds, independent interface confirmations, and workspace activity are unrecorded for those responses.

The original held-out test retains **4 of 6 scored**, with **7.5 points** of mean absolute error for both the model and the always-50 baseline on the same four cases. See the [held-out evaluation](Held-out%20Evaluation%20Summary.md) for the abstentions and score-direction inconsistency.

## Article records

| Article and audit | Human | Hosted | Absolute difference |
| --- | ---: | ---: | ---: |
| [E01-A](Additional%20Development%20Results/E01-A%20Hosted%20Response%20and%20Audit.md) | 40 | 25 | 15 |
| [E01-B](Additional%20Development%20Results/E01-B%20Hosted%20Response%20and%20Audit.md) | 35 | 25 | 10 |
| [E01-C](Additional%20Development%20Results/E01-C%20Hosted%20Response%20and%20Audit.md) | 45 | 40 | 5 |
| [E03-A](E03-A%20Astra%20Development%20Result%20v3.md) | 40 | 40 | 0 |
| [E03-B](Additional%20Development%20Results/E03-B%20Hosted%20Response%20and%20Audit.md) | 40 | 40 | 0 |
| [E03-C](Additional%20Development%20Results/E03-C%20Hosted%20Response%20and%20Audit.md) | 40 | 25 | 15 |
| [E03-D](Additional%20Development%20Results/E03-D%20Hosted%20Response%20and%20Audit.md) | 45 | 40 | 5 |
| [E03-E](Additional%20Development%20Results/E03-E%20Hosted%20Response%20and%20Audit.md) | 55 | 40 | 15 |
| [E03-F](Additional%20Development%20Results/E03-F%20Hosted%20Response%20and%20Audit.md) | 35 | 25 | 10 |
| [E04-A](Additional%20Development%20Results/E04-A%20Hosted%20Response%20and%20Audit.md) | 50 | 60 | 10 |
| [E04-B](E04-B%20Astra%20Development%20Result%20v3%20Rerun.md) | 60 | 50 | 10 |
| [E04-C](Additional%20Development%20Results/E04-C%20Hosted%20Response%20and%20Audit.md) | 45 | 50 | 5 |

[Comparison](Common%20Thread%20Event%20Framing%20Comparison.html) · [Follow-up inputs](Additional%20Development%20Inputs/README.md)

## Acknowledgments

Created with assistance from OpenAI Codex/ChatGPT for evidence checks, calculations, and drafting. Kevin supplied the independent ratings and follow-up responses. Human review of this summary is pending.
