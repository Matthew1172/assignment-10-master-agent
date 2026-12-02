# Emerging Technology Mixture of Experts

Give Codex a technology case in JSON and it will send the case to all seven specialists. Each specialist builds its own prompt and saves a full response. The master uses their short briefs to write one management report.

## 1. Set up your computer

Install the ChatGPT desktop app for your operating system, sign in with a ChatGPT account that has Codex access, and select **Codex**. This workflow uses that sign-in. The prompt builder uses the Python 3 standard library and requires no additional Python packages. [OpenAI desktop quickstart](https://learn.chatgpt.com/docs/quickstart)

### macOS

Open **Terminal** and check that Git and Python 3 are available:

```sh
git --version
python3 --version
```

If Git is missing, run `xcode-select --install` and finish the installer. If Python 3 is missing, install the current macOS release, reopen Terminal, and repeat the checks. [Python for macOS](https://www.python.org/downloads/macos/)

### Windows

These steps use **Ubuntu in WSL 2** so the specialists can run the same `python3` commands as on macOS.

1. If Ubuntu is not installed, open **PowerShell as Administrator** and run `wsl --install -d Ubuntu`. Restart if prompted, then open **Ubuntu** from Start and complete the username and password setup. In PowerShell, `wsl -l -v` should show Ubuntu with version `2`. [Microsoft WSL installation guide](https://learn.microsoft.com/en-us/windows/wsl/install)
2. In the **Ubuntu terminal**, run `sudo apt update && sudo apt install -y git python3`.
3. In the desktop app settings, change the **agent** environment from Windows native to **WSL** and restart the app. The integrated terminal has a separate setting. [OpenAI’s Windows setup guide](https://learn.chatgpt.com/docs/windows/windows-app#windows-subsystem-for-linux-wsl)

## 2. Clone the project and check the builder

Run these commands in **Terminal on macOS** or the **Ubuntu terminal on Windows**, from the directory where you want to keep the project:

```sh
git clone https://github.com/Matthew1172/assignment-10-master-agent.git
cd assignment-10-master-agent
python3 tools/build_prompt.py --agent agents/promethean_agent --case examples/case.json --out runs/setup-check/prompt.md
```

The last command prints `runs/setup-check/prompt.md`. Open that file to see the Promethean instructions, sample case, and required response schema. This checks your local installation without starting a model run.

## 3. Run the sample in Codex

1. Add the cloned **assignment-10-master-agent** folder as a **local project** in Codex. Choose the folder containing `AGENTS.md`. On Windows, open the folder picker and browse through `\\wsl$\Ubuntu` to your clone. For example, a clone in your Ubuntu home folder is under `\\wsl$\Ubuntu\home\YOUR_LINUX_USERNAME\assignment-10-master-agent`.
2. Trust the project when prompted and start a fresh chat in it. Codex loads the seven named roles from the included `.codex/agents/` directory. If a specialist is unavailable, check the project root and trust setting, then open a new chat. [OpenAI custom agent configuration](https://learn.chatgpt.com/docs/agent-configuration/subagents)
3. Send this message:

   > Assess examples/case.json.

Codex returns the path to `runs/<run-id>/report.md`. A complete run also contains a `response.json` under each of the seven specialist directories. The report identifies any specialist failures.

For your own assessment, copy [the sample case](examples/case.json), replace its values while keeping the field names, and give Codex the new file path. The [master instructions](AGENTS.md) describe how the results are combined.
