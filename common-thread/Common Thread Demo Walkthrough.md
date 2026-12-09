# Common Thread Demo Walkthrougho0,,,,,,,mn[;'''B ?]
v/;....//fd.;v
Allow about three minutes. The demo shows the local comparison interface and the separately recorded held-out and development results.

## Before presentingo

1. Open Terminal in the project folder and run:

   ```bash
   python3 app/server.py
   ```

. sr tyuioπ…“
3. Open the [course write-up](Common%20Thread%20Course%20Write-up.md#held-out-results) in a separate tab or editor. Keep the [E02-D response](Held-out%20Copilot%20Results/E02-D%20First%20Response.md) available for the evidence example.
4. To demo real article records, use **Import JSON** and select [Common Thread Demo Metadata.json](Common%20Thread%20Demo%20Metadata.json). Importing saves the six held-out articles’ metadata in local SQLite and skips URLs already present. The file contains headlines, outlets, dates, publisher URLs, and event names. For a setup with zero imports, use **Synthetic walkthrough** and label the examples as fictional.

## What to show and say

| Time | Show | Say |
| --- | --- | --- |
| 0:00–0:30 | Common Thread home screen and collection selector | “Common Thread groups reports on the same event so a reader can compare coverage. The pilot asks whether a language model can match one reader’s framing judgments and cite passages we can check.” |
| 0:30–1:10 | In **Imported metadata**, search for **October** and select **October 2026 jobs report**. Point to publisher names, original links, and the coverage count. If using the synthetic collection, select **Walkthrough: housing proposal** instead. | “These cards show the coverage available in this collection. The coverage count reflects saved records. The app displays metadata and publisher links. I ran the scoring evaluation separately.” |
| 1:10–2:00 | Switch to the results table in the write-up. | “I rated 18 articles across six events. We held out six articles across two events. The hosted workflow scored four and abstained twice. On the four scored cases, its average error was 7.5 points, the same as always assigning 50.” |
| 2:00–2:40 | Show the E02-D score and evidence review, then point to E02-A in the write-up. | “In E02-D, the model and I both scored 40. Its paragraph references let me review the reporter’s wording and the Republican counterarguments. In E02-A, the model returned 60 while describing mild left framing. We kept the number it actually returned and flagged the inconsistency.” |
| 2:40–3:00 | Open the standalone [framing comparison](Common%20Thread%20Event%20Framing%20Comparison.html) and select the Mississippi Senate event. | “All 18 articles now have hosted responses. On E03-E, my rating drew on a caption and link outside the model’s input. The comparison makes that evidence gap visible.” |

If the browser cannot reach the app, use the [demo metadata file](Common%20Thread%20Demo%20Metadata.json) to show how three headlines share an event and the [evaluation summary](Held-out%20Evaluation%20Summary.md) to walk through the results. Keep that fallback labeled as a file walkthrough.

## Acknowledgments

Created with assistance from OpenAI Codex/ChatGPT for drafting the demo script and preparing the metadata import. Human review and rehearsal are pending.
