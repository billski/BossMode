# BossMode — Claude Code Session Manager

**Date:** 2026-04-10
**Repo:** https://github.com/billski/BossMode
**Status:** Design approved, ready for implementation

## Overview

BossMode is a TUI/CLI tool for managing multiple concurrent Claude Code sessions. It provides a unified dashboard to monitor session status, token/cost usage, context window fill, mode, MCP servers, skills, and git state — with the ability to launch new sessions with custom names and colors.

Built for a workflow where 3-4 Claude Code sessions run simultaneously in separate Windows Terminal windows, each working on a different project.

## Architecture

### Stack

- **Language:** Go
- **TUI:** Bubbletea + Lipgloss
- **GUI (Phase 2):** Wails + HTML/Tailwind CSS
- **Config:** TOML (`~/.ccm/config.toml`)
- **Platform:** Windows 11 (primary), cross-platform compatible

### Three-Layer Design

```
┌─────────────────────────────────────────┐
│           Shared Core (Go)              │
│  Session discovery, file watcher,       │
│  hook events, git status, usage stats   │
│  ──────────────────────────────────     │
│  Exposes a clean internal API           │
└──────────┬──────────────┬───────────────┘
           │              │
    ┌──────┴──────┐ ┌─────┴──────────┐
    │  TUI Layer  │ │   GUI Layer    │
    │  Bubbletea  │ │  Wails + HTML  │
    │  Lipgloss   │ │  Tailwind CSS  │
    └─────────────┘ └────────────────┘
```

### Data Flow

```
Claude Code Sessions (separate terminal windows)
    │                        │
    │ writes files           │ hook events (toggleable)
    ▼                        ▼
~/.claude/               ~/.ccm/events/
  sessions/                <sessionId>/
  projects/                  mode_change.jsonl
  stats-cache.json           skill_invoked.jsonl
  settings.json              approval_needed.jsonl
    │                        │
    └────────┬───────────────┘
             ▼
      BossMode Core Engine
        (merges both sources)
             │
             ▼
      TUI Dashboard / GUI Window
```

## Data Sources

### File Watcher (Always On)

Polls `~/.claude/` every 1 second:

| File | Data Extracted |
|------|---------------|
| `sessions/*.json` | PID, sessionId, working directory, start time |
| `projects/<path>/<sessionId>.jsonl` | Live transcript — tool calls, activity status |
| `stats-cache.json` | Token usage by model, daily costs |
| `settings.json` | Active MCP servers / plugins |

Additionally reads from each session's working directory:
- Git branch and dirty/clean status via `git` commands

### Hook Events (Toggleable)

When enabled, Claude Code hooks write structured JSON events to `~/.ccm/events/<sessionId>/`:

```json
{"type": "mode_change", "mode": "plan", "ts": 1712764800}
{"type": "skill_invoked", "skill": "TDD", "ts": 1712764812}
{"type": "approval_needed", "tool": "Bash", "command": "npm test", "ts": 1712764830}
{"type": "activity", "state": "generating", "ts": 1712764845}
```

**Toggle behavior:**
- **ON:** Real-time mode changes, skill tracking, approval alerts
- **OFF:** File watcher still runs; mode/skill/approval fields show "—"
- Toggle is instant (`h` key in TUI or `bossmode hooks disable`)
- Hooks check a flag file before emitting, so toggle takes effect immediately

## Session Model

Each tracked session contains:

```go
type Session struct {
    ID            string        // Claude Code session UUID
    PID           int           // OS process ID
    Name          string        // User-assigned name (e.g. "fixing invoices")
    Color         string        // User-assigned color (e.g. "purple")
    ProjectPath   string        // Working directory
    ProjectName   string        // Short name (e.g. "WTSAdmin")
    GitBranch     string        // Current branch
    GitDirty      bool          // Uncommitted changes
    Mode          string        // plan / implement / normal
    Status        ActivityState // generating / idle / waiting_approval
    ContextFill   float64       // 0.0–1.0, context window usage
    TokensUsed    int64         // Total tokens consumed
    CostEstimate  float64       // Estimated cost in USD
    Duration      time.Duration // Time since session start
    LastAction    string        // Most recent tool call description
    MCPServers    []string      // Connected MCP servers
    RecentSkills  []string      // Recently invoked skills
    StartedAt     time.Time
}
```

## TUI Dashboard

### Main View

```
╔══════════════════════════════════════════════════════════════════════════╗
║  B O S S M O D E        3 sessions  ● hooks on   $4.82 today   14:32  ║
╚══════════════════════════════════════════════════════════════════════════╝

  #  NAME                STATUS        MODE       CONTEXT    COST    TIME
  ─────────────────────────────────────────────────────────────────────────
  ▌ 1  WTSAdmin            ⟳ generating  implement  ██░░░ 38%  $1.24   42m
     fixing invoices     feature/stripe-payments ●
     Last: Edit src/lib/stripe/checkout.ts
     MCP: vercel supabase  Skills: TDD brainstorming

  ▌ 2  DogMap              ● idle        plan       ███░░ 62%  $2.15   1h23m
     map tile caching    feature/tile-cache ✓
     Last: Read src/lib/map/tile-service.ts
     MCP: supabase  Skills: writing-plans

  ▌ 3  WTS                 ⏸ waiting     normal     █░░░░ 15%  $1.43   28m
     chatbot auth fix    fix/chatbot-auth ●
     Last: Bash npm test — NEEDS APPROVAL
     MCP: github  Skills: debugging

  ─────────────────────────────────────────────────────────────────────────
  [n]ew  [k/j]↑↓  [enter]focus  [h]ooks toggle  [c]olor  [r]ename  [q]uit
  [1-9] jump to session   [/] filter   [s] sort   [?] help
```

### Session Card Fields

| Field | Source | Description |
|-------|--------|-------------|
| Color accent | User config | Left border in session's assigned color |
| Status | File watcher + hooks | `⟳ generating`, `● idle`, `⏸ waiting` |
| Mode | Hooks (or transcript fallback) | plan / implement / normal |
| Context bar | Transcript analysis | Visual fill: green <50%, yellow 50-75%, red >75% |
| Cost + duration | stats-cache.json + start time | Running totals |
| Subtitle | User-assigned | Custom description of current task |
| Git | Working directory | Branch + dirty/clean indicator |
| Last action | Transcript tail | Most recent tool call |
| MCP + Skills | settings.json + hooks | Active plugins and recently used skills |

### Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `n` | Launch new session (interactive project picker) |
| `j/k` or `↑/↓` | Navigate sessions |
| `Enter` | Focus view — expanded detail for one session |
| `h` | Toggle hooks on/off |
| `c` | Change session color |
| `r` | Rename session |
| `1-9` | Jump directly to session |
| `/` | Filter sessions |
| `s` | Sort (by name, cost, activity, context) |
| `?` | Help |
| `q` | Quit |

## Launch System

```bash
bossmode launch WTSAdmin --name "stripe payments" --color purple
```

### Behavior

1. Resolves project name to path via `~/.ccm/config.toml`
2. Opens a new Windows Terminal window via `wt.exe`
3. Starts `claude` in that directory
4. Registers the session with the assigned name and color in `~/.ccm/sessions.toml`

### Interactive Launch

`bossmode launch` with no args shows an interactive picker:
- Lists configured projects from config
- Prompts for name and color
- Launches immediately

## Configuration

`~/.ccm/config.toml`:

```toml
[projects]
WTSAdmin = "D:\\code\\WTSAdmin"
DogMap = "D:\\code\\DogMap"
WTS = "D:\\code\\WTS"

[defaults]
color_cycle = ["purple", "blue", "green", "orange", "cyan", "pink"]
poll_interval = "1s"
hooks_enabled = true
```

## CLI Commands

| Command | Description |
|---------|-------------|
| `bossmode` | Launch TUI dashboard |
| `bossmode --gui` | Launch GUI window (Phase 2) |
| `bossmode launch [project]` | Launch new Claude Code session |
| `bossmode list` | Quick non-interactive session list |
| `bossmode hooks enable\|disable\|status` | Manage hook integration |
| `bossmode config` | Edit configuration |

## Phasing

### Phase 1 — Core + TUI

- Shared core engine (session discovery, file watcher, hook events, usage stats)
- TUI dashboard with Bubbletea/Lipgloss
- `bossmode launch` with Windows Terminal integration
- Hook system with toggle
- Config file (`~/.ccm/config.toml`)
- CLI commands: `bossmode`, `bossmode launch`, `bossmode list`, `bossmode hooks`

### Phase 2 — GUI

- Wails-based desktop window
- HTML/Tailwind frontend consuming the same core API
- System tray icon with quick status
- `bossmode --gui` flag

### Phase 3 — Nice-to-haves

- Session notifications (Windows toast when approval needed)
- Historical usage dashboard (daily/weekly cost trends)
- Session templates (pre-configured launch profiles)
- Export usage reports

## Testing Strategy

- **Unit tests:** Session discovery, JSONL parsing, hook event processing, config loading
- **Integration tests:** Read real `~/.claude/` directory structure with mock session data
- **Manual TUI testing:** Launch `bossmode` and verify dashboard renders correctly
