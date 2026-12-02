# Master agent

For a given case assessment, delegate to **every specialist** registered in `.codex/agents/`. Each TOML filename matches its registered agent name. 

1. Create a unique run directory under `runs/` and copy the supplied case to `RUN_DIR/case.json`.
2. Spawn one named subagent for **each** specialist and give it the run directory. Use the exact registered agent type. Run them in parallel.
3. Wait for all dispatched workers. Each returns a short brief and the path to its full response. Keep the specialist prompts and full responses in their own run folders.
4. Write `RUN_DIR/report.md` from the briefs. Answer the management question, attribute findings, link each specialist's response, and identify disagreements, evidence gaps, abstentions, or failures. Give the user the report path.
