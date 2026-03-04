# cc-tool-mix

> Which tools does Claude Code use most in your sessions?

Break down your tool usage across all Claude Code sessions — Bash, Read, Edit, Grep, Task, and more.

```
npx cc-tool-mix
```

## Output

```
⚒  cc-tool-mix — Claude Code tool usage breakdown
   141,600 total tool calls across all projects

Category Breakdown
  File Ops      ████████░░░░░░░░░░░░   41.4%  58,608
  Shell         ████████░░░░░░░░░░░░   37.5%  53,114
  Search        ██░░░░░░░░░░░░░░░░░░   11.0%  15,591
  Web           █░░░░░░░░░░░░░░░░░░░    2.8%   3,909
  AI Agents     ░░░░░░░░░░░░░░░░░░░░    2.2%   3,091

Top Tools
  Bash                ████████░░░░░░░░░░░░   37.5%  53,114
  Read                █████░░░░░░░░░░░░░░░   25.6%  36,287
  Edit                ██░░░░░░░░░░░░░░░░░░   11.8%  16,746
  Grep                ██░░░░░░░░░░░░░░░░░░    9.0%  12,798
  Write               █░░░░░░░░░░░░░░░░░░░    3.9%   5,575

Insight
  Heavy Bash user (38%) — consider Grep/Glob for searches
  Top tool: Bash (37.5%)
```

## Options

```
npx cc-tool-mix                  # full breakdown
npx cc-tool-mix --project        # per-project top tool
npx cc-tool-mix --top=10         # show only top 10 tools
npx cc-tool-mix --json           # JSON output (pipe to other tools)
```

## Browser version

No install: [yurukusa.github.io/cc-tool-mix](https://yurukusa.github.io/cc-tool-mix/)

Drop your `~/.claude` folder to see your breakdown instantly.

## Categories

| Category  | Tools |
|-----------|-------|
| File Ops  | Read, Write, Edit, MultiEdit |
| Shell     | Bash |
| Search    | Grep, Glob |
| AI Agents | Task, TaskOutput, Agent |
| Web       | WebFetch, WebSearch |
| UI / Flow | ExitPlanMode, AskUserQuestion |

## Zero dependencies

Reads directly from `~/.claude/projects/` — no network, no auth, no tracking.

MIT License · [cc-toolkit](https://yurukusa.github.io/cc-toolkit/) · 48 free tools
