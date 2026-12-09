# Pilot and implementation plan

Updated November 8, 2026. Local-first development is confirmed; course requirements remain unconfirmed. This is a plan, not a claim of measured model performance.

## Scope and schedule

Current single-rater target: 18 permitted full-text articles, covering six concrete events with three distinct reports per event. Use two additional practice articles. Reserve four complete events (12 articles) for development and two complete events (6 articles) for final testing before inspecting model outputs. Coverage reporting uses the nine outlets selected after reviewing article access: Fox News, CBS News, MS NOW, PBS, NBC News, NPR, Washington Examiner, Newsweek, and TIME. Paywalls informed the revised selection. Record the host outlet and originating byline where they differ. See RATING_WORKBOOK.md for the selection and rating procedure.

Research question: How closely does an automated article-framing prototype match one reader’s independent judgments, and do its cited passages support its explanations? This pilot cannot establish reader consensus or inter-rater reliability.
- November 8–14: confirm rubric; verify at least two ingestion sources; finalize annotation guidance; build metadata import and a local browser comparison view.
- November 15–21: collect the pilot; review event groups; independently annotate; implement an interpretable baseline and a local pretrained candidate if the rubric and available data support it.
- November 22–28: freeze development choices; evaluate on untouched articles; inspect abstentions and explanation errors; finish the demo.
- November 29–early December: fix defects, prepare reproducible instructions and limitations, and rehearse against the actual due date once confirmed.

If access or rating time is insufficient, reduce the scored subset and report its size. Do not manufacture labels or promise reliable generalization from this small pilot.

## Evaluation protocol

1. Assign stable article IDs, canonical URLs, event IDs, publisher IDs and duplicate/syndication family IDs. Review grouping manually. A shared broad issue is insufficient: articles should cover the same concrete development.
2. Before fitting or prompt tuning, reserve two complete events (approximately 6 of 18 articles) as a final test set. Reserve at least one entire outlet within that set when feasible. Keep each event and duplicate family wholly in one split; move related records together even if this changes counts. Never select the held-out outlet based on model results.
3. Use the remaining four complete events (approximately 12 development articles) to design rules and choose parameters. If there are too few independent events or outlets, report that the planned outlet test was infeasible rather than relaxing leakage controls silently.
4. Give the single rater randomized, debranded text where permission allows. Hide publisher, URL, model output, existing NPR annotations and any automated labels. Record when the text itself reveals its source. Preserve original text separately only under the project's permitted-access procedure.
5. The rater first marks eligibility, then scores independently using ANNOTATION_GUIDE.md before viewing model results. Retain the original score, evidence and uncertainty. Do not turn abstention into 50.
6. Freeze the model/rules, thresholds and preprocessing before opening test labels. Save configuration and split assignments. Run the final test once; describe later fixes as post-test changes.

Compare against an always-50 baseline. A simple lexical baseline may identify language features but must not be presented as validated ideology measurement. Remove publisher identity from model inputs. Any pretrained candidate needs documented model license, input limits and a justified mapping to the display scale; its existing label classes do not automatically equal this framing construct.

Report sample counts, eligible fraction, the human rating distribution and model MAE versus the single rater. Inter-rater disagreement is unavailable; do not report a consensus reference. Report scored coverage alongside error, plus separate abstention counts/reasons and the held-out-outlet results. For intervals, report how often the single human rating falls inside the model interval and interval width; avoid claiming calibrated confidence without evidence. Report individual test cases and small-sample limitations, not just an aggregate.

Review explanations separately: exact snippet exists in the permitted input; attribution is correct; quoted viewpoints are not mistaken for reporter endorsement; explanation supports the direction; no unsupported accuracy judgment. Record failures even when the numeric score looks plausible.

## Proposed stack and first slice

Pending rubric confirmation, recommend Python with a small standard-library backend and plain HTML/CSS/JavaScript, SQLite for metadata, and no paid model APIs. Add ML libraries only when selecting the actual baseline/model. Local-first operation is confirmed; hosted deployment needs a separate decision.

First slice acceptance criteria:

- Import metadata from one verified, enabled publisher feed; validate dates and HTTP(S) links; deduplicate URLs; show explicit refresh errors.
- Show reviewed event groups, original publisher links, and source coverage states. Distinguish no matching item, feed failure, disabled source and unavailable text.
- Render external strings as text and validate links; never render feed HTML directly.
- Keep scores null until an eligible article has permitted text and an implemented analysis result. Display an explicit reason for each unscored article.
- Store source, permission basis/check date, article type, event review state, model version, evidence and uncertainty separately. Do not store full article bodies by default or log them.
- Demonstrate analysis first with synthetic text or explicitly permitted material. The existing local NPR capture is not blanket authorization for automated collection, redistribution or training.

Before enabling numeric scoring, define and freeze the model-specific abstention rule using development data. Do not invent confidence percentages from heuristics.

## Frozen hosted evaluation procedure

Protocol frozen December 6, 2026. Use the text block in [Scoring Prompt v3.md](Scoring%20Prompt%20v3.md) exactly as saved. The file retains its development draft label for version history. SHA-256 of the UTF-8 prompt text without a trailing newline: `33b494c50211e006d4d09262c6178d414e89f5718beb08fe15fd49fa4006f4c6`. V3 was selected for reviewable sourcing explanations in development. The two development cases provide no held-out accuracy estimate.

- Hosted service: Copilot. Target model picker label: `MAI-Code-2-Flash`, observed during development. Record the visible picker label for every run and note whether the exact version is unavailable. If the target label is unavailable, pause and document a model choice before beginning or continuing the test.
- Use one fresh, standalone chat per article. Keep the project workspace and files detached. Paste only the frozen prompt, headline, and numbered body paragraphs. Preserve article wording and any source masking consistently. Exclude human ratings, source metadata, and earlier model results from the input.
- Final test: October jobs report (E02-A, E02-B, E02-C) and December 11 government funding deadline (E02-D, E02-E, E02-F). Process in that order. Preserve the first completed scoring response per article, including abstentions and evidence errors. Log deviations separately. Do not revise the prompt or model in response to test outputs.
- Record the basis for hosted processing before sending article text. The manifest currently documents public access and intended local use. Save each raw response, then compare against the original human ratings and the always-50 baseline after collecting the test outputs. Report score error on scored cases, coverage and abstentions, and whether paragraph references and attributions support the rationale.

The Astra comparison on E03-A and E04-B did not change the model choice. On these two development cases, mean absolute error was 10 points for Astra and 5 for the Copilot v3 comparison using the E04-B rerun. The earlier workspace-context Copilot run is retained separately. Exact model versions remain unconfirmed. Keep the Copilot target label above for the held-out run.

A later fresh-chat Astra rerun on E04-B scored 50 after the first Astra response scored 40. Using that rerun, Astra and Copilot each average 5 points of absolute error across the two development articles. Both Astra responses remain in the record. The repeat shows score variation and weakens any claim of a Copilot advantage. Keep the already selected Copilot setup for consistency.

### Held out model setup amendment

December 6, 2026. GPT-6 Luna is the confirmed picker label for E02-B. Kevin clarified that “flash” described the label appearing suddenly. The original MAI-Code-2-Flash setup above is retained as history. Use GPT-6 Luna for the revised fixed-model evaluation, keeping the frozen v3 prompt, original inputs, and six article IDs.

Retain E02-B’s first Luna response, including its abstention. Preserve E02-A’s first response separately because its model label cannot be confirmed for that run. Run E02-A once more in a fresh standalone chat after verifying GPT-6 Luna. Then use the same verified setup for E02-C through E02-F. Keep the first completed verified Luna response for each article. Record the picker label before submission. This amendment addresses model consistency after two held-out attempts. Disclose it in the final evaluation.
