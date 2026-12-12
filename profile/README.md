<p align="center">
  <img src="https://raw.githubusercontent.com/countermark-dev/countermark/main/docs/assets/brand/countermark-logo.svg" alt="Countermark" width="240">
</p>

**Tests for data agents.** Countermark writes test questions from your sources of truth, gets every right answer from your own platform, then asks your agent the same questions and scores it out of 100. It explains every failure by cause.

Tested live on Microsoft Foundry prompt agents. In public preview for Microsoft Fabric data agents, Databricks Genie, Snowflake Cortex Analyst and Cortex Agents, and any agent over HTTP or MCP. Free and open source under Apache 2.0. Runs on your machine or in your CI.

```bash
curl -fsSL countermark.sh/install | sh
countermark demo
```

| Repo | What's in it |
| --- | --- |
| [countermark](https://github.com/countermark-dev/countermark) | The CLI |
| [setup-countermark](https://github.com/countermark-dev/setup-countermark) | GitHub Action |
| [website](https://github.com/countermark-dev/website) | countermark.sh and the docs |
| [homebrew-tap](https://github.com/countermark-dev/homebrew-tap) | `brew install countermark-dev/tap/countermark` |
| [scoop-bucket](https://github.com/countermark-dev/scoop-bucket) | `scoop bucket add countermark https://github.com/countermark-dev/scoop-bucket`, then `scoop install countermark` |

Docs: [countermark.sh/docs](https://countermark.sh/docs/quickstart)
