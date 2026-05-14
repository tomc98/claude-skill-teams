# teams

A [Claude Code](https://docs.claude.com/en/docs/claude-code) skill that orchestrates a team of Claude agents to parallelize complex tasks. The lead Claude decomposes the request into subtasks, spawns specialized teammates with unique voices, coordinates via shared task lists, and cleans up when done.

## Prerequisites

- [Claude Code](https://docs.claude.com/en/docs/claude-code) **v2.1.32 or later** installed
- Agent teams enabled — this feature is **experimental** and disabled by default. Enable it by adding the env var to `~/.claude/settings.json`:

  ```json
  {
    "env": {
      "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
    }
  }
  ```

  Or export it in your shell. Official docs: [code.claude.com/docs/en/agent-teams](https://code.claude.com/docs/en/agent-teams).

- *Optional:* the [`speak`](https://github.com/tomc98/speak) skill for per-agent TTS voices. If not installed, teammates skip the voice step and orchestration works as normal.

## Installation

```bash
# Clone into your skills directory
git clone https://github.com/tomc98/claude-skill-teams ~/.claude/skills/teams
```

Or with the [skill-manager](https://github.com/tomc98/claude-code-skill-manager) skill:

```bash
/skill-manager install https://github.com/tomc98/claude-skill-teams
```

## What it does

- **Three strategies** — picks one based on the task:
  - **Breadth** — 3–5 agents in parallel for ≥4 independent subtasks
  - **Depth** — 2–3 agents in sequential phases (research → design → implement → test)
  - **Mixed** — parallel exploration followed by sequential implementation
- **Parallel agent spawning** — independent agents launch in a single message and run concurrently
- **Task coordination** — shared task list with ownership, status, and dependencies
- **Per-agent voice channels** — every teammate gets a distinct ElevenLabs voice (optional, requires the `speak` skill)
- **Auto-cleanup** — teammates are shut down and the team is deleted when work is complete

## Usage

Trigger phrases the lead Claude recognises:

```
"use a team to refactor src/auth/"
"swarm this — write tests for all the modules in src/lib/"
"parallelize this codebase audit"
"/teams review every PR in this repo and summarise"
"use 4 agents to fix these flaky tests"
```

You can specify the agent count (max 5); otherwise the lead chooses based on the strategy.

## How it works

The lead Claude:

1. **Analyses** the request and classifies it (Breadth / Depth / Mixed)
2. Creates a **team** and a **task** for each subtask
3. **Spawns teammates** in parallel via the `Agent` tool, each with a self-contained briefing
4. **Monitors** progress, forwards context between phases, unblocks stuck agents
5. **Synthesises** the combined output for the user
6. **Cleans up** — shuts down teammates and deletes the team

The full prompt that drives this is in [`SKILL.md`](SKILL.md).

## Configuration

**Disable TTS.** Don't install the `speak` skill — the lead detects the absence and skips the voice step.

**Override the agent count.** Say "use 3 agents" or "use 5 agents" in your prompt. The hard cap is 5, since more agents create coordination overhead that outweighs parallelism gains.

**Change permission mode.** Teammates inherit the orchestrator's permission mode. Start Claude Code with `--permission-mode auto` or `--permission-mode bypassPermissions` to control it for the whole session.

## File structure

```
teams/
├── SKILL.md       # Skill prompt loaded by Claude Code
├── README.md      # This file
├── LICENSE        # MIT
└── .gitignore
```

The skill is fully self-contained in `SKILL.md` — no scripts, no external dependencies (beyond Claude Code itself and the optional `speak` skill).

## License

MIT
