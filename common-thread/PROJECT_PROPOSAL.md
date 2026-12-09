# AI-generated project proposal

**Project title:** Common Thread: Comparing Political Framing Across News Articles  
**Prepared:** November 8, 2026  
**Target completion:** Early December 2026; exact course deadline to be confirmed

## Project purpose and research question

Common Thread is a local browser-based application that helps readers compare how different news outlets frame the same U.S. political event. Rather than assigning a publisher-wide bias label, the project examines the language, emphasis, and perspectives in individual straight-news articles.

The research question is: **How closely does an automated article-framing prototype match one reader’s independent judgments, and do its supporting passages justify its explanations?** This is an exploratory class project, not a validated measure of political bias or factual accuracy.

## Proposed approach

The pilot will use 18 articles covering six concrete events, with three reports from different outlets for each event. Topics will primarily concern U.S. politics, with one event potentially involving a U.S. foreign-policy decision. The pilot draws from Fox News, CBS News, MS NOW, PBS, NBC News, NPR, Washington Examiner, Newsweek, and TIME. This nine-outlet roster reflects article access, including paywall limits. Use complete text where permitted and record the originating byline for syndicated coverage. Opinion, analysis, live blogs, and duplicate wire reports will be excluded.

One human rater will practice on two additional articles, then independently rate the pilot before seeing automated results. Ratings will use a provisional 0–100 framing scale, where 0 indicates strong left-associated framing, 100 indicates strong right-associated framing, and 50 indicates no clear directional framing. Each rating will include evidence, counterevidence, and a qualitative confidence explanation. Unclear or insufficient evidence will result in abstention rather than a forced score.

Four complete events, approximately 12 articles, will form the development set. Two complete events, approximately six articles, will be reserved for final evaluation. Related events and duplicate families will remain in the same split. The project will not claim to measure agreement among readers because only one rater is available.

The application will use Python, SQLite, and plain HTML/CSS/JavaScript. A local pretrained language model will be investigated for provisional scoring, explanations, and abstention. Model selection will depend on hardware suitability, licensing, and a successful local trial. Publisher identity will be removed from model inputs where practical. Full article text will be processed temporarily when permitted; the application will retain metadata, scores, and permitted evidence snippets or paragraph references rather than full bodies by default.

## Current progress

A local prototype already supports event comparison, event/headline search, source-coverage gaps, metadata import/export, and SQLite persistence. One supplied NPR article’s metadata has been saved. A single-rater annotation guide, selection workbook, and evaluation plan have been prepared. Live ingestion, automated grouping, and automated scoring are not yet implemented.

## Recommended timeline

| Dates | Work | Milestone |
| --- | --- | --- |
| November 8–14 | Confirm course requirements and exact deadline; select six events; check access and permitted uses; complete two practice ratings; freeze the guide and development/test allocation. Check local model hardware requirements, license, and basic execution using synthetic or permitted practice text. | Finalized sample plan and a feasible local model candidate, or an explicit fallback decision. |
| November 15–21 | Collect the 18 eligible articles and metadata; complete independent human ratings with automated outputs hidden. Implement transient text analysis, structured model output, evidence-reference checks, abstention handling, and result storage. Use only development articles for prompt/rule adjustments. | Human reference ratings saved and an end-to-end development demonstration working locally. |
| November 22–28 | Freeze the model, prompt, preprocessing, and abstention rules. Evaluate once on the reserved events; compare with an always-50 baseline. Review explanation quality and failures, integrate results into the comparison view, and document limitations. | Recorded final evaluation and a reproducible local demo. |
| November 29–December 4, adjusted to the actual deadline | Fix interface and runtime defects; distinguish post-test changes from the evaluated version. Finish setup instructions, proposal/report, and presentation materials; rehearse the demonstration and prepare a backup recording or screenshots. | Submission-ready project by the confirmed deadline. |

## Evaluation and deliverables

Evaluation will report the actual sample size, eligible and scored coverage, abstention reasons, and mean absolute error against the single rater on cases both score. The always-50 baseline will be evaluated on the same cases, with its full eligible-set performance reported separately where possible. Explanation review will check whether cited passages exist, attribution is correct, and the explanation supports the assigned direction. Individual cases and failures will accompany aggregate results because the test set is very small. There will be no claim of human consensus, calibrated model confidence, or broad generalization.

Deliverables will include the local application, setup instructions, article metadata and split manifest, human rating records, documented model configuration, an evaluation report, and a short presentation or demonstration. Any sharing of article material will respect its permitted use; original publisher links will remain available.

## Scope and contingency

Manual metadata import and reviewed event groups are sufficient for the core deliverable. Live feeds, automatic grouping, hosting, fact-checking, and AI-authorship detection are stretch goals or deferred work. No paid API is required by the proposed design, although local model download and hardware feasibility still need verification.

If a local model is not feasible by November 14, the project will prioritize the working comparison and annotation workflow and a clearly labeled, interpretable experimental baseline. Any reduced scope will be documented and checked against course requirements. If fewer eligible articles can be collected, the project will report the smaller sample rather than fabricate labels or relax access restrictions.

## One-line evaluation

**This proposal is feasible for an early-December class demo if automated scoring is treated as exploratory and live ingestion and hosting remain outside the core scope; its main limitation is the small, single-rater evaluation.**
