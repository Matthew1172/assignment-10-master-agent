# Emerging Technology Mixture of Experts

Give Codex a technology case in JSON and it will send the case to all seven specialists. Each specialist builds its own prompt and saves a full response. The master uses their short briefs to write one management report.

## 1. Set up your computer

Install the ChatGPT desktop app for your operating system, sign in with a ChatGPT account that has Codex access, and select **Codex**. This workflow uses that sign-in.

### macOS

Open **Terminal** and check that Git and Python 3 are available:

```sh
git --version
python3 --version
```

## 2. Run the sample in Codex

1. Add the cloned **assignment-10-master-agent** folder as a **local project** in Codex. Choose the folder containing `AGENTS.md`.
2. Trust the project when prompted and start a fresh chat in it. Codex loads the seven named roles from the included `.codex/agents/` directory.
3. Send this message:

   > run the master agent.md against the example robotics case

Codex returns the path to `runs/<run-id>/report.md`. A complete run also contains a `response.json` under each of the seven specialist directories. The report identifies any specialist failures.
