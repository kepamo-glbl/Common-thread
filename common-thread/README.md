# Common Thread — local news comparison prototype

Requires Python 3.9 or newer. No packages, accounts, paid APIs, or internet connection are required to run the prototype.

From this project folder, run:

```bash
python3 app/server.py
```

Keep Terminal open, then visit **http://127.0.0.1:5053** in your browser. Stop with Control+C. The app listens only on your computer. If port 5053 is occupied, stop the previous instance first.

The synthetic walkthrough uses fictional headlines attributed to example source slots. They are not actual publisher articles or model outputs. Switch to **Imported metadata** to see your own records. Search events/headlines, select an event, inspect coverage gaps, and follow publisher links. All scores and feeds remain disabled pending source review and model development.

## Import and persistence

Import a JSON array (maximum 1 MB / 1,000 records). Example shape, using a placeholder URL that must be replaced with the actual publisher article URL before use:

```json
[
  {
    "title": "Actual article headline",
    "source": "NPR",
    "url": "https://www.npr.org/replace-with-actual-article",
    "date": "2026-11-08",
    "event": "A specific event shared by matching articles"
  }
]
```

The current pilot outlets are Fox News, CBS News, MS NOW, PBS, NBC News, NPR, Washington Examiner, Newsweek, and TIME. Imports accept these names regardless of case and group the manifest label `PBS News (AP)` under PBS for outlet coverage. Keep the AP byline in the research manifest for attribution and duplicate checks. Previously saved records remain visible and exportable. Dates must be ISO dates. Only the five metadata fields above are retained. URLs deduplicate imports; existing records are preserved. Matching event names group articles manually. Imported records persist in `app/data/articles.sqlite3`; export makes a portable JSON copy. Back up the database while the app is stopped. No full article text is collected or stored. There is no automatic event matching, ingestion, scoring, annotation workflow, or record editor yet.

This is the first local interface slice, not a completed ML deliverable. See PILOT_PLAN.md, SOURCE_AUDIT.md, and ANNOTATION_GUIDE.md for the remaining research work. Course rubric/model requirements remain unconfirmed; local-first development is confirmed.

## Local scoring practice

The browser app and the scoring command run separately. The scoring command uses Kevin’s fictional Harwell County article in `app/practice_article.txt`. It sends only the rubric and practice article to Ollama on this computer, and prints the model result. It does not read the pilot PDFs, human rating form, or SQLite database.

Install and launch [Ollama for macOS](https://ollama.com/download/mac). From the project folder, download the starter model and run the practice command:

```bash
ollama pull qwen2.5:3b
python3 app/score_practice.py
```

The command checks the score, abstention reason, and paragraph ranges. Read the cited paragraphs to check whether the model attributes the viewpoints correctly and whether the evidence supports its rationale. This is a practice run outside the frozen evaluation.

Created with assistance from OpenAI Codex/ChatGPT for implementing the practice scoring command and its response checks. Human review of the implementation is pending.

## API reproducibility check

The API rater sends the saved v3 inputs as separate requests. The results live in dated folders under `API Reproducibility Runs/`. The original chat results stay in their original files. The rater records the SDK version, input hashes, requested and returned model IDs, API usage, and raw response text. It uses the OpenAI Responses API with storage disabled in the request and automatic retries disabled. It leaves temperature at the model’s default. Review every `check_manually` entry before interpreting the results.

From the project folder, create and activate a Python environment, then install the official SDK.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install openai==2.48.0
python -m pip show openai
```

Set `OPENAI_API_KEY` securely in the terminal environment and set `RATER_MODEL` to your chosen dated snapshot ID or the approved undated `gpt-6-luna` ID. The undated ID can point to a different build over time. The run metadata and summary label it as unpinned. Keep the key out of files, command history, and chat. Review `human_ratings.csv` against the human rating form. The inputs are read from their existing project locations.

The first command below is local. The second sends only the model ID to the API to verify access. The third makes **one paid generation call** and sends the E03-A article.

```bash
python app/api_rater.py plan --article E03-A --runs 1
python app/api_rater.py verify-model
python app/api_rater.py score --article E03-A --runs 1 --approve-calls 1
```

Review the dry-run response, parsed score, and returned model ID before approving the full run. The full run sends **54 generation calls** and checks model access first.

```bash
python app/api_rater.py plan
python app/api_rater.py score --approve-calls 54
```

Review `raw_responses.jsonl` and `scores.csv`. Audit one response per article for paragraph numbering, attribution, quotation accuracy, and score–rationale consistency. The generated Markdown summary reports the original held-out and development figures alongside the API results. Median comparisons use articles with a numeric human rating and at least one parsed numeric model response.

Created with assistance from Claude for the supplied draft and OpenAI Codex/ChatGPT for adapting it to the frozen inputs and documenting the workflow. The API connection and human review are pending.
