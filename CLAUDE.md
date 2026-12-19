# Research & Verification Workflow

When I give you a research topic or question, always execute this two-step pipeline:

1. **Gather:** Invoke the `researcher` subagent with my topic. Instruct it to save its complete findings to `research/draft.md`.
2. **Audit:** Once `research/draft.md` is saved, invoke the `fact-checker` subagent. Pass it **only** the file path `research/draft.md` (do not paste raw search results into its prompt). Instruct it to save its audit to `research/verified-report.md`.
3. **Final Output:** Read `research/verified-report.md` and present the clean, verified summary to me in chat. Highlight any claims that were flagged as `[UNVERIFIED]` or `[CONTRADICTED]`.

