![Version 3.0.1](https://img.shields.io/badge/Version-3.0.1-green.svg)
[![Forever Healthy](https://img.shields.io/badge/(c)_2026-Forever_Healthy-573D7D.svg)](https://forever-healthy.org)

# Using CLI Environments

Although CLI environments are primarily designed for software and website development, they are also great environments for creating ERs.

They offer several advantages for our use case:

* Automatic loading of skills 
* Automatic loading of settings/permissions
* Automatic loading of MCP servers

* Proper handling of @agents, avoiding session bias and context bloat
* Multiple, parallel sessions


## Tested Environments

We tested six environments for ER creation and auditing, as well as model evaluation. The repository provides the configuration for all of them.

* **Claude Code** - Opus, Fable

* **Grok Build 2** (experimental) - Grok & any other model it offers (e.g., Claude, GPT)

* **OpenAI Codex** - GPT

* **Muse Code** - Muse Wonder, Muse Wonder Full

* **Google Antigravity** - Gemini

* **OpenCode** - DeepSeek, Kimi, Nemotron, Inkling, ... & any other model that can use MCP servers


## Installing AI4L

* Check out this project

``` bash
git clone https://github.com/forever-healthy/AI4L
```

* Or download and expand [AI4L-main.zip](https://github.com/forever-healthy/AI4L/archive/refs/heads/main.zip) if you don't want to use git.


> [!TIP]
> On macOS, use `CMD-SHIFT-.` to show hidden files and access `.claude`, `.opencode`, `.agents`, or `.mcp.json`


## Project Structure

* `prompts/`   - prompt files used by the agents and skills, including the ER prompt (ER.md)
* `creation/`  - created ERs & QA audits, tmp files & trash
* `docs/`      - documentation files, including this one


## Configuration Files

* `AGENTS.md`    - project global instructions for all environments (read directly by Codex, OpenCode, Grok Build 2, Muse Code & Antigravity)
* `CLAUDE.md`    - one-line `@AGENTS.md` import for Claude Code

* `.claude/`     - related to Claude Code, including agents, skills, and settings. The skills are the single source for all environments: Grok Build 2 reads them directly, `.opencode/skills` and `.codex/skills` link here, and Antigravity registers them via `.agents/skills.json`
* `.mcp.json`    - configuration for the Evidence MCP server (used by Claude Code & Muse Code)

* `.grok/`       - related to Grok Build 2, including settings & agents

* `.codex/`      - related to OpenAI Codex, including settings; agents and skills link to `.opencode/` (both also used by Muse Code)

* `.opencode/`   - related to OpenCode, including agents, skills, and settings

* `.agents/`     - related to Google Antigravity (the MCP servers inside the `ai4l` plugin, the skill registration `skills.json`, and the permission template) and its agents


## OpenCode Setup

* AI4L requires OpenCode 2 (`opencode --version`). Install or upgrade with `curl -fsSL https://opencode.ai/v2/install | bash`

* Logins from OpenCode 1 carry over. If `opencode auth list` shows none, run `opencode auth login`

* Web search is set to OpenCode's keyless hosted provider (`websearch.provider: random` in `.opencode/opencode.json`). Without a provider, OpenCode 2 cancels every web search

* A bare `opencode` command starts a shared background service that keeps running after you quit the TUI


## Grok Build 2 (experimental)

AI4L supports the new, unified Grok CLI (2.x), not Grok Build 1.x. The support is experimental:

* Grok Build 2 runs every sub-agent in the background. While an agent works, typically 20 to 40 minutes for a creation or an audit-and-fix pass, the main session shows little activity. `Ctrl+G` lists the running sub-agents. AI4L therefore has Grok announce each agent and report its progress about every minute
* The agents come from `.grok/agents/`, without a model, so they run on the session's model


## Muse Code Setup

Muse Code reads the MCP servers from `.mcp.json` and runs the agents through its built-in sub-agent, with the agent texts from `.codex/agents/` (the files in `.agents/agents/` carry Antigravity's tool list, which Muse rejects); nothing needs to be configured. Muse has no project-level permission file, so start an interactive session with

```bash
muse --approval-mode never
```

to turn the tool prompts off while its sandbox stays on (`--yolo` would also disable the sandbox).


## Antigravity Setup

Antigravity reads permissions only from the global `~/.gemini/antigravity-cli/settings.json`; there is no project-level permission file. Without allow rules, it asks for approval every few seconds, and a sub-agent, which cannot ask, stops at its first Evidence MCP call. So merge the provided template once, from the AI4L folder:

```bash
f=~/.gemini/antigravity-cli/settings.json; [ -f "$f" ] || echo '{}' > "$f"
jq -s '.[0] * {permissions: {allow: (((.[0].permissions.allow // []) + .[1].permissions.allow) | unique)}}' \
  "$f" .agents/antigravity-permissions.json > "$f.new" && mv "$f.new" "$f"
```

Then restart `agy`. In Antigravity, every `/er` command starts with a one-line reminder of this step.

* The template allows all tools of the evidence-mcp servers and all shell commands (`command(*)`). Per-command rules do not work in practice: Antigravity requires an exact match for any command line containing `$(…)` or a heredoc, which the agents use constantly

* Known bug in Antigravity: it does not tell its sub-agents which model they run on. The agents take their model name only from their system prompt, so a review or audit created in Antigravity names its model `Unknown`, in the file name as well as in the header


## Evidence MCP Server

AI4L takes full advantage of the [Forever Healthy Evidence MCP](https://github.com/forever-healthy/evidence-mcp) and its advanced features.

The MCP is configured in:

* Claude Code & Muse Code: [.mcp.json](../.mcp.json)
* Grok Build 2: [.grok/config.toml](../.grok/config.toml)
* Codex: [.codex/config.toml](../.codex/config.toml)
* OpenCode: [.opencode/opencode.json](../.opencode/opencode.json)
* Antigravity: [.agents/plugins/ai4l/mcp_config.json](../.agents/plugins/ai4l/mcp_config.json)


Antigravity prefixes the MCP servers with the plugin name: `evidence-mcp` becomes `ai4l_evidence-mcp`. The prompts use the plain names, which the models map without problems.

The server is started by the CLI with `npx` (part of [Node.js](https://nodejs.org)) and is configured in [.env](../.env). Every key is optional and explained in the file. Without a decision model (the Verify section), the claim verification of the audit is skipped.

To increase the PubMed rate limits (10 instead of 3 requests per second):

* Get a [free account with NCBI](https://account.ncbi.nlm.nih.gov/signup/) > Account settings > API Key Management > create a free API key
* Save it as `FH_NCBI_API_KEY` in `.env`


## First Startup

First startup might take a while:

* On first startup, `npx` downloads the Evidence MCP server
* Sometimes the MCP might be displayed as failed on the first run
* You can check the status of the MCP server with `/mcp`
* On next startup, the server is cached and will launch and connect instantly


## Current Model / CLI of Choice

We are currently using `Opus` / `Claude Code` for all creation/audit/fixing agents and `Sonnet` for workflow processing, particularly for [evipedia.ai](https://evipedia.ai).

`Sonnet` is more cost-effective and faster for processing tasks that don't require the advanced capabilities of `Opus`.


## Your first ER Creation & Audit

You can use this simple prompt to create your first ER and iteratively audit it with the /er skill:

Claude Code / Grok Build 2 / Muse Code / OpenCode / Antigravity

```bash
/er full Tadalafil
```

Codex

```bash
$er full Tadalafil
```

It will create an [ER for Tadalafil (Cialis)](https://evipedia.ai/tadalafil_er), then audit it, then fix the findings, then audit it again, and so on until it gets a 100% pass rate or reaches the maximum number of audits defined.

Real-world protocols sometimes combine interventions — PDE5 inhibitors with statins to treat cancer, a statin with ezetimibe to lower LDL. AI4L can review such a combination as one intervention:

```bash
/er full Combining PDE5 Inhibitors & Statins to Treat Cancer
```


## Using the /er Skill ($er for Codex)

We have included our /er skill, which allows for easy creation and auditing of evidence reviews. The skill is automatically loaded by the CLIs on startup.

We have implemented the following /er commands in the skill:

* **/er create** \<intervention> \[ for\|to\|as\|\:  \<goal> ] - Create evidence review for \<intervention> to achieve \<goal>. The default goal is "for Health & Longevity". Results are saved in [creation_dir] with filenames constructed as defined in ER.md

* **/er audit** \[ \<filename> | \<intervention> ] - Audit a specific ER, the latest ER for \<intervention>, or the latest ER if nothing is specified. Can also be used to audit ERs generated with other environments/models and saved in [creation_dir].

* **/er fix** \[ \<filename> | \<intervention> ] - Audit a specific ER, the latest ER for \<intervention>, or the latest ER if nothing is specified, and fix the findings.

* **/er iterate** \[ \<filename> | \<intervention> ] - Loop (audit → fix) on a specific ER, the latest ER for \<intervention>, or the latest ER if nothing is specified, until an audit shows 100% pass rate (up to [max_audits])

* **/er combine** \[ \<filename> | \<intervention> ] - Merge all timestamped audits of an ER into one _ER_QA.md file (newest audit first), and move the originals to the trash. Runs automatically at the end of /er iterate

* **/er full** \<intervention> \[ for\|to\|as\|\:  \<goal> ] -  Create ER for \<intervention> → Loop (audit → fix)

* **/er compare** \[ \<intervention> ] - Compare all ERs for \<intervention>, or use the latest \<intervention> worked on, if none specified. Allows comparison of ERs across different models for the same intervention, taking their latest audits into account.


## Helpful Tools

* [**ZED**](https://zed.dev/) as a lightweight editor
* [**MacDown**](https://macdown.uranusjr.com) for visually editing .md files
* [**Markdown Reader Chrome Extension**](https://chromewebstore.google.com/detail/medapdbncneneejhbgcjceippjlfkmkg) as an easy-to-use markdown viewer


## Lessons Learned

Check out our [Lessons Learned](Lessons-Learned.md) document for insights and best practices.
