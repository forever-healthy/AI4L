![Version 3.0.1](https://img.shields.io/badge/Version-3.0.1-green.svg)
[![Forever Healthy](https://img.shields.io/badge/(c)_2026-Forever_Healthy-573D7D.svg)](https://forever-healthy.org)

# Project Instructions


### Session related

* For interactive conversations, follow "prompts/PERSONA.md"


### Glossary

* "ER" stands for evidence review
* "_ER.md" refers to the .md file of an ER
* "ER.md" refers to the ER prompt ([er_prompt]), never to an ER file

* "QA" stands for quality assurance; a "QA audit" is the audit of an ER against ER.md
* "_ER_QA.md" refers to the .md file of a QA of an ER


### Timestamps

* When generating timestamps (for filenames, headers, etc.), always obtain the current date/time by running `date` in the shell. Never use the model's internal clock, as it may differ from the local timezone.


### Globals for Skills and @Agents

* [er_prompt]     = "prompts/ER.md"

* [creation_dir]  = "creation/"
* [tmp_dir]       = "creation/tmp/"
* [trash_dir]     = "creation/trash/"

* [max_audits]    = 20
* [needed_passes] = 1



### Hard Rule

* NEVER modify any files outside of [creation_dir], [tmp_dir], or [trash_dir] without explicit user permission. This includes, but is not limited to, files in the root directory, configuration files, and any other files not in the listed directories.


### When Calling @Agents

* ALWAYS call the @agent exactly as specified in the prompt
* DO NOT modify the prompts for the @agent or the way to call them; pass the prompt as it is.
* DO NOT modify the arguments you pass to the @agent; pass them as they are.


### Temporary Files

* When creating temporary files (scripts, working copies, etc), always create them in the [tmp_dir]


### Obstacle Protocol

* If a sub-agent fails, reaches a limit, or otherwise runs into an error that prevents the completion of a directive, you MUST immediately stop execution and report the specific problem to the user. Do not attempt to bypass errors or perform manual recovery (such as manual file edits) unless explicitly directed by the user.

* The Obstacle Protocol applies only when a sub-agent itself cannot continue: it crashes, hits a hard limit, or a required agent, tool, or file does not exist. A single failed call is never an obstacle: an error page, 403, bot wall, timeout, empty response, an unconfigured tier, or a tool rejecting its arguments. Fix the arguments, retry, or move to the next tier; record the failed attempt where ER.md asks for it; and continue with the directive. Never stop, and never ask the user, for a failed call.


## OpenAI Codex & Muse Code

### Canonical Paths

When running in Codex or Muse Code, use `.codex/skills` and `.codex/agents` as the canonical repo-local skill and agent paths.

These paths may be symlinks. When inspecting them from the shell, follow symlinks, for example with `find -L`.

Do not use `.claude/skills` or `.claude/agents` as the primary path unless explicitly asked or unless resolving the `.codex` symlink target.


### Muse Code: Calling @Agents

When running in Muse Code, do not start the project's agents by their name: the files in `.agents/agents` are written for Antigravity, and Muse rejects them. For a call of the form `@<agent>: <argument>`:

* Read `.codex/agents/<agent>.md`
* Start the built-in `general-purpose` sub-agent with this task: the complete text of that file below its front matter, unchanged, followed by the line `Your instructions: <argument>`
* Wait for its result and continue as the skill says


### Sub-Agent Defaults

Never set `model` or `reasoning_effort` when spawning sub-agents unless the user explicitly asks for a specific model or reasoning effort in the current turn.

Do not set `fork_context: true` when spawning sub-agents. Sub-agents must start without inherited conversation history and receive only the explicit task instructions, relevant repo paths, globals, and target filenames needed for their assigned work.

When spawning a sub-agent, set `task_name` to the agent name with hyphens replaced by underscores (er-creator → er_creator); Codex accepts only lowercase letters, digits, and underscores there.

## Google Antigravity

### Permission Notice

When running in Antigravity (the `agy` CLI), start every `/er` command by telling the user, in one line: Antigravity needs the permission rules from the section "Antigravity Setup" of `docs/Using-CLI-Environments.md`; without them a sub-agent stops at its first Evidence MCP call. Then continue with the command. Do not try to read Antigravity's settings file: Antigravity blocks it.

In every other environment, ignore this section.

## Grok Build 2

### Background Agents

Grok Build 2 runs every sub-agent in the background and shows no activity while it works. When running in Grok Build 2:

* Before starting an agent, tell the user in one line which agent starts, that it runs in the background, that a creation or an audit-and-fix pass typically takes 20 to 40 minutes, and that `Ctrl+G` lists the running sub-agents
* While the agent runs, do not go silent and do not end your turn: about every minute (shell: `sleep 60`), look at the newest file the agent writes in [creation_dir] and print one short progress line with the minutes elapsed and what the agent is doing or what the file shows
* Do not start a second agent and do not do the agent's work yourself
* When the agent's result arrives, or its file shows that it has finished, continue as the skill says

In every other environment, ignore this section.
