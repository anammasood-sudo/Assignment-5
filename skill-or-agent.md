# Skill or agent?

| Task | Skill or agent | Why |
|---|---|---|
| Clean & summarise the dataset | **Skill** | Fixed sequence of steps (drop rows → recompute → flag → write) with a known output shape every time — no judgment calls about what to do next. |
| Build the weekly bar chart | **Skill** | Same shape: cleaned data goes in, one chart comes out, via the same steps every week — no branching decisions needed. |
| Produce the full report pack (clean → chart → write-up → email, deciding as it goes) | **Agent** | Chains multiple sub-tasks together and has to decide what to do based on what it finds along the way (e.g. how to react to an outlier, what to do if a step fails) rather than following one fixed script. |

Built: the **report-pack agent** (`.claude/agents/report-pack.md`) — the one task that needs orchestration and judgment, not a fixed recipe. The two skills above are covered by the `clean-and-summarize-dataset` skill already written for Task 4; a `build-weekly-chart` skill would follow the identical pattern.
