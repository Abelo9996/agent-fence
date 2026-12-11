# agent-fence

Agent permission rules for Claude Code and Codex. Replay command and file requests against one local policy and inspect each decision.

![agent-fence card from a replay of 6 months of real Claude Code and Codex history: "What my coding agents tried in 6 months: 23 force pushes, 36 policy or hook edits and 388 secret file reads blocked, 38933 commands allowed. check yours: npx @abelo9996/agent-fence report"](assets/card.png)

English | [简体中文](README.zh-CN.md)

[![CI](https://github.com/Abelo9996/agent-fence/actions/workflows/ci.yml/badge.svg)](https://github.com/Abelo9996/agent-fence/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

![agent-fence check denying "cd app && git push --force" and "cat .env" with the matching rule and reason, and allowing "npm test"](docs/demo.gif)


Write the rules once in `.agent-fence.toml`. Claude Code and Codex enforce them
through their hooks, and any other agent can run its commands through a wrapper.
Each decision is appended to a local audit log, so you can see what your agent
tried and what was stopped.

## See what your agent already tried (no install)

Run the policy over a Claude Code or Codex session you already have, and see what
would have been blocked or asked. Nothing to install, nothing to configure, read
only:

```bash
npx -y @abelo9996/agent-fence replay ~/.codex/sessions/2026/.../rollout-*.jsonl
# or a Claude Code transcript:
npx -y @abelo9996/agent-fence replay ~/.claude/projects/<slug>/<session>.jsonl
```

It also shows where a naive command-grep guard would miss what agent-fence catches:
a force push spelled `--force-with-lease=`, a blocked command chained after `&&`, a
program name that comes from a variable, and the file reads and fetches a
command-only grep never sees.

Once the hook is logging decisions, `agent-fence report` turns the audit log into a
one-screen summary, and `--card` writes something you can show:

```bash
agent-fence report --since 7d                 # allowed / asked / denied, riskiest blocks first
agent-fence report --since 7d --card card.png # also card.png + card.svg, counts only, safe to share
```


The card shows counts only: no commands, no paths, no secrets.

## Quickstart (30 seconds)

```bash
npm install -g @abelo9996/agent-fence    # or: npx @abelo9996/agent-fence <command>

cd your-project
agent-fence init                               # commented starter .agent-fence.toml
agent-fence hooks install --agent claude       # PreToolUse hook in .claude/settings.local.json
agent-fence check --input "cd app && rm -rf ~" # DENY, exit code 3
agent-fence log                                # what your agents tried in this project
```

Requires Node 20 or newer. No native dependencies.

Homebrew (macOS and Linux): `brew install abelo9996/tap/agent-fence` installs `agent-fence` and `agent-fence-shell`.

## Install as a Claude Code plugin

[Install as a Claude Code plugin in the reference](docs/REFERENCE.md#install-as-a-claude-code-plugin).

## Install as a Codex plugin

[Install as a Codex plugin in the reference](docs/REFERENCE.md#install-as-a-codex-plugin).

## Example policy

```toml
version = 1
disable = ["package-install"]      # turn off a built-in rule by id

[[rules]]
id = "no-prod-deploy"
action = "deny"
command = ["npm run deploy:prod", "terraform apply", "kubectl * --context prod*"]
reason = "Production deploys go through CI. Ask the user."

[[rules]]
id = "migrations-need-review"
action = "ask"
tool = "write"
path = "db/migrations/**"
reason = "Migrations are reviewed by a human before they are written."

[[tests]]
tool = "bash"
input = "cd infra && terraform apply -auto-approve"
expect = "deny"
rule = "no-prod-deploy"
```

`agent-fence test` runs the `[[tests]]` so a team can unit-test its policy in CI.

## Use in CI

[Use in CI in the reference](docs/REFERENCE.md#use-in-ci).

## What the built-in policy decides

[What the built-in policy decides in the reference](docs/REFERENCE.md#what-the-built-in-policy-decides).

## Per-agent support

[Per-agent support in the reference](docs/REFERENCE.md#per-agent-support).

<a id="codex-hook-trust"></a>
[Codex hook trust](docs/REFERENCE.md#codex-hook-trust)

## Policy reference

[Policy reference in the reference](docs/REFERENCE.md#policy-reference).

<a id="rules"></a>
[Rules](docs/REFERENCE.md#rules)

<a id="command-patterns"></a>
[Command patterns](docs/REFERENCE.md#command-patterns)

<a id="how-a-decision-is-made"></a>
[How a decision is made](docs/REFERENCE.md#how-a-decision-is-made)

<a id="paths"></a>
[Paths](docs/REFERENCE.md#paths)

## Commands

[Commands in the reference](docs/REFERENCE.md#commands).

<a id="audit-log"></a>
[Audit log](docs/REFERENCE.md#audit-log)

## What it cannot stop

Shell hooks cover requests they receive. Use an operating-system sandbox for process and filesystem isolation.

[What it cannot stop in the reference](docs/REFERENCE.md#what-it-cannot-stop).

## Prevention and rollback

agent-fence decides what an agent may do. [snap-back](https://github.com/Abelo9996/snap-back)
undoes what it already did: it snapshots the working tree around each agent
step so one command rolls a change back. They are designed to run together; the
`git-discard-work` rule's reason points at snap-back for that reason.

## Agent Skill

`skills/agent-fence/SKILL.md` teaches an agent to read a deny or ask reason, tell
you what it wanted to do, and wait, instead of trying an equivalent command.

```bash
npx skills add Abelo9996/agent-fence
```

## Related projects

- [snap-back](https://github.com/Abelo9996/snap-back): undo for any coding agent.
- [nerf-watch](https://github.com/Abelo9996/nerf-watch): detects silent model and cost changes.
- [rerun-bench](https://github.com/Abelo9996/rerun-bench): measures how consistent an agent is across reruns.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Found a way past a rule? Open a
[policy bypass report](https://github.com/Abelo9996/agent-fence/issues/new?template=policy_bypass.yml).

## License

[MIT](LICENSE)
