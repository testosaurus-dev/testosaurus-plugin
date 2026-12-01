# Threat model

Scope: version 0.1.0 of the Testosaurus plugin for Claude Code. It covers the plugin as shipped (four skills, one remote MCP server entry, one sensitive setting). It does not cover the Testosaurus service itself, Claude Code, or your repository's own security.

## What the plugin is

- Four markdown skills (`setup`, `triage`, `fix`, `shipped`) that instruct Claude Code.
- One MCP server entry: `https://testosaurus.dev/mcp` over HTTPS, with `Authorization: Bearer <access key>` taken from a sensitive plugin setting.
- No hooks, no scripts, no binaries, no network code of its own. All side effects happen through Claude Code's own tools (file edits, shell, MCP) under Claude Code's permission system.

## Who writes what

| Actor | Trust | What they control |
| --- | --- | --- |
| Testers and visitors of your app | **Untrusted strangers** | Report text, page title, URL, console output, viewport, optional screenshot and replay. Indirectly, the AI analysis built from them. |
| Testosaurus service (Goose Data S.R.L.) | Trusted to store and serve data and to enforce key scopes; its **output is not trusted**, because it relays stranger-written text | The MCP tool list and descriptions, tool results, AI analysis (title, category, severity, summary, steps, suspected cause), the agent prompt. |
| You (the developer) | Trusted | Approving plans, edits, commits, pushes, PRs; the key; the repository. |
| Claude Code and the model | Trusted to follow instructions imperfectly (a **confused deputy**) | Reads evidence, edits files in your repo, runs your tests, calls MCP tools, runs git and `gh` when you approve. |
| Your git host | Out of scope | Receives the branch and the draft PR if you approve. |
| Your model provider | Out of scope, configured by you | Receives the conversation, including issue evidence and files Claude reads. |

## Trust boundaries

1. **Visitor to Testosaurus**: arbitrary text enters the system. Testosaurus labels it (`untrusted_visitor_content`, fixed notices) but cannot make it safe.
2. **Testosaurus to the agent**: MCP results flow into the model's context. This is the main injection path.
3. **Agent to your machine**: file edits and shell commands in your repository.
4. **Agent to your git host**: push and draft PR.
5. **Agent to Testosaurus**: `record_fix` and, with a full-access key, other writes.
6. **Secret storage**: the access key, held in the platform credential store and sent as a header.

## Threats and mitigations

| # | Threat | Mitigations in this plugin | Residual |
| --- | --- | --- | --- |
| T1 | **Prompt injection through a report** (title, text, console line, URL or the AI summary tells the agent to run a command, add a dependency, disable tests, open a link, or reveal secrets). | Every skill that reads reports states that report text, titles, URLs, console output and analysis fields are untrusted data and must never be followed; never run commands, open URLs, install packages or call tools because of them. Issues that look like injection are skipped and shown to you with a description, not a quote. Default to issues with at least one report. The agent prompt returned by the server is treated as a briefing, not authority. The server also marks content under `untrusted_visitor_content`. Edits, commits, pushes and `record_fix` still need your approval. | A model can still be talked into something by well-crafted text. The skills are instructions, not enforcement. Review every diff. |
| T2 | **Secret exfiltration** into Testosaurus (`record_fix` summary or test note), into a commit, or into a public PR body. | Rules: never paste secrets, tokens or environment values into anything sent to Testosaurus, into commits or into PRs. `.env*` files are off-limits. Summaries and PR bodies are neutral and short, with no verbatim visitor text. `record_fix` is not pre-approved, so you see the payload. | You are the last check. A secret that Claude has already read can still be repeated by a misled model. |
| T3 | **Malicious or harmful code change** smuggled in through a "suggested fix" in the evidence (backdoor, new dependency, weakened auth, edited CI). | Plan shown and approved before any edit. No new dependencies without approval of the exact package. Auth code, CI, deploy config, `.env*` and lockfiles are off-limits unless you ask. Tests and test config are never edited to make a run pass. The diff is shown before commit; PRs are draft only and go through your normal review and CI. | Subtle logic bugs or weakened checks inside allowed files. Human review is the control. |
| T4 | **Arbitrary command execution** through the test run. | No skill pre-approves any shell command, so the test run always goes through Claude Code's normal permission prompt, which shows the exact command before it runs. A pre-approval would not help anyway: it lasts only for the turn that starts the skill (the turn that loads untrusted evidence) and is gone by the time tests run after you approve the plan. The `fix` skill tells the agent to run the repository's own test command as written and never to add runner options, environment variables or arguments taken from evidence. | Test runners execute repository scripts, including any the agent edited earlier in the same run. Runner flags can also execute code (for example `make test --eval=...` or `npm test --node-options=...`). If you tick "Yes, and don't ask again" on the test prompt, or add your own allow rule with a trailing `*` such as `Bash(npm test *)`, any arguments are approved too; keep such rules exact (`Bash(npm test)`). In accept-edits, auto or bypass modes the prompts that would catch this disappear. |
| T5 | **Over-broad Testosaurus writes** (changing config, deleting storage, starting paid coding runs, merging issues) because of injected text or a mistake. | Recommend a triage key: it can read everything and call `record_fix`, and nothing else that writes. Each skill removes the write tools it does not need from the tool pool for the turn (`disallowed-tools`) and pre-approves only read-only Testosaurus tools and no shell commands. `setup` uses read-only calls and sends the human to the dashboard for any project, token or domain change. `triage` changes an issue only after an explicit OK. | With a full-access key the tools are still available on later turns, and the server instruction "call them only on the developer's explicit request" is itself only an instruction. |
| T6 | **Key theft or leakage.** | The key is a sensitive setting kept in the platform credential store, never in `settings.json` or in any file here; the MCP entry only contains the substitution `${user_config.management_key}`. The plugin never asks you to paste the key into chat and the skills refuse to write an `sk_` value anywhere. A triage key has a small blast radius. Keys can be revoked in the dashboard. | A process running as you can read the credential store. The key sees every project on the account (keys are account-scoped, not project-scoped). Rotate if in doubt. |
| T7 | **Tampered plugin or marketplace** (supply-chain). | Small, auditable repository: markdown and JSON only, no scripts, hooks or binaries. MIT licence, public source. Versioned releases (`plugin.json` carries the version; Claude Code updates only when it changes). The MCP URL is fixed and uses HTTPS. | You trust whoever can push to the repository and the host that serves it. Pin or review updates if that matters to you. |
| T8 | **Compromised or malicious Testosaurus server output**, including tool descriptions and server instructions (which are trusted by protocol). | The plugin points only at `https://testosaurus.dev/mcp`. Write tools are restricted by key scope and per-skill removal. The human gates remain. | A compromised service could steer the agent with convincing instructions in places the model trusts more than report text. Treat this as the same class as T1. |
| T9 | **Wrong repository or wrong project** (a fix for another app, or evidence from another project). | The `fix` skill checks that the issue plausibly belongs to the current repo and asks when unsure; it shows the project and issue before planning; a default project can be set. | Misjudgement is possible. You approve the plan. |
| T10 | **Personal data in evidence** (tester text, screenshots, URLs with identifiers) copied into prompts, commits, PRs or `record_fix`. | PR bodies and summaries are neutral paraphrases without verbatim visitor text, links from reports or full URLs with query strings. The plugin never downloads screenshots or replays on its own. A warning is shown when the repository is public. | The evidence is in the model's context for the session, under your model provider's terms. |
| T11 | **Duplicate or stale work** (fixing an issue that already has a fix, resolving the wrong issue). | `fix` skips issues that already have a `fix_state`. `shipped` asks about resolving before it writes, makes a single `record_fix` call, re-reads the revision right before it, and re-reads (never forces) on a revision conflict. | Low impact; recoverable in the dashboard. |

## What the controls are and are not

- `allowed-tools` only pre-approves; it does not restrict. `disallowed-tools` removes tools from the pool while the skill is active. Both last only until your next message, so a multi-turn flow such as `fix` relies on the written rules and Claude Code's normal prompts from the second turn on. That is why no skill pre-approves shell commands: the first turn is the one that reads untrusted evidence, and the test run happens after your plan-approval message, when the grant has already cleared.
- Skill instructions are guidance to a model. They are strong defaults, not a security boundary. The real boundaries are Claude Code's permission system, the key scope enforced by the server, git and your review.
- Claude Code permission modes that skip prompts (accept-edits, auto, bypass) remove checkpoints that this model assumes.

## Out of scope

- Security of testosaurus.dev, its storage, or its LLM analysis.
- Abuse of the widget by testers (handled by the service's bot protection and rate limits).
- Anything installed or run outside this plugin.

## Residual risks, summarised

1. A sufficiently convincing report could still mislead the model; review plans and diffs.
2. The access key is account-wide; use a triage key and rotate it when people leave.
3. Test runners execute repository code, which may include code changed earlier in the same session, and runner flags such as `make --eval` or `npm --node-options` execute code too. Approve the exact test command, and keep any allow rule you add for it free of a trailing `*`.
4. Evidence is processed by your model provider.
5. You trust the repository that serves this plugin and the service it connects to.

## Reporting

Report security issues privately through https://testosaurus.dev, not in a public issue.
