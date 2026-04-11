# BossMode Phase 1 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a TUI dashboard that monitors multiple concurrent Claude Code sessions, shows live status/usage/context, and can launch new sessions with names and colors.

**Architecture:** Go binary with a core engine that reads `~/.claude/` session files and optional hook events, exposes a unified session model, rendered by a Bubbletea TUI. Config stored in `~/.ccm/config.toml`.

**Tech Stack:** Go 1.22+, Bubbletea (TUI framework), Lipgloss (styling), BurntSushi/toml (config), cobra (CLI)

---

## File Structure

```
bossmode/
├── main.go                      # Entry point, cobra root command
├── go.mod
├── go.sum
├── cmd/
│   ├── root.go                  # Root command — launches TUI dashboard
│   ├── launch.go                # `bossmode launch` command
│   ├── list.go                  # `bossmode list` command
│   └── hooks.go                 # `bossmode hooks enable|disable|status`
├── internal/
│   ├── config/
│   │   ├── config.go            # Load/save ~/.ccm/config.toml
│   │   └── config_test.go
│   ├── claude/
│   │   ├── sessions.go          # Discover sessions from ~/.claude/sessions/*.json
│   │   ├── sessions_test.go
│   │   ├── transcript.go        # Parse project transcript JSONL files
│   │   ├── transcript_test.go
│   │   ├── stats.go             # Parse stats-cache.json
│   │   ├── stats_test.go
│   │   ├── settings.go          # Parse settings.json for plugins
│   │   └── settings_test.go
│   ├── hooks/
│   │   ├── hooks.go             # Hook event reader + toggle
│   │   └── hooks_test.go
│   ├── git/
│   │   ├── git.go               # Git branch + dirty status
│   │   └── git_test.go
│   ├── engine/
│   │   ├── engine.go            # Core engine — merges all data sources into []Session
│   │   ├── engine_test.go
│   │   └── session.go           # Session model struct
│   ├── launcher/
│   │   ├── launcher.go          # Launch new sessions via wt.exe
│   │   └── launcher_test.go
│   └── tui/
│       ├── app.go               # Bubbletea main model, Update, View
│       ├── header.go            # Header bar component
│       ├── sessioncard.go       # Session card rendering
│       ├── help.go              # Help overlay
│       ├── launch_form.go       # Interactive launch form
│       └── styles.go            # Lipgloss style definitions
└── testdata/
    ├── sessions/
    │   └── 12345.json           # Mock session file
    ├── projects/
    │   └── D--code-TestProject/
    │       └── abc-def-123.jsonl # Mock transcript
    ├── stats-cache.json         # Mock stats
    └── settings.json            # Mock settings
```

---

### Task 1: Project Scaffold + Config

**Files:**
- Create: `main.go`, `go.mod`, `cmd/root.go`, `internal/config/config.go`, `internal/config/config_test.go`
- Create: `testdata/config.toml`

- [ ] **Step 1: Initialize Go module**

```bash
cd D:\code\CLITool
go mod init github.com/billski/BossMode
```

- [ ] **Step 2: Install core dependencies**

```bash
go get github.com/charmbracelet/bubbletea@latest
go get github.com/charmbracelet/lipgloss@latest
go get github.com/spf13/cobra@latest
go get github.com/BurntSushi/toml@latest
```

- [ ] **Step 3: Create testdata/config.toml**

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

Write to `testdata/config.toml`.

- [ ] **Step 4: Write the failing config test**

Write to `internal/config/config_test.go`:

```go
package config

import (
	"path/filepath"
	"runtime"
	"testing"
)

func testdataPath(name string) string {
	_, filename, _, _ := runtime.Caller(0)
	return filepath.Join(filepath.Dir(filename), "..", "..", "testdata", name)
}

func TestLoadConfig(t *testing.T) {
	cfg, err := Load(testdataPath("config.toml"))
	if err != nil {
		t.Fatalf("Load() error: %v", err)
	}
	if cfg.Projects["WTSAdmin"] != "D:\\code\\WTSAdmin" {
		t.Errorf("Projects[WTSAdmin] = %q, want %q", cfg.Projects["WTSAdmin"], "D:\\code\\WTSAdmin")
	}
	if len(cfg.Defaults.ColorCycle) != 6 {
		t.Errorf("ColorCycle length = %d, want 6", len(cfg.Defaults.ColorCycle))
	}
	if cfg.Defaults.PollInterval != "1s" {
		t.Errorf("PollInterval = %q, want %q", cfg.Defaults.PollInterval, "1s")
	}
	if !cfg.Defaults.HooksEnabled {
		t.Error("HooksEnabled = false, want true")
	}
}

func TestLoadConfigMissing(t *testing.T) {
	cfg, err := Load("/nonexistent/path/config.toml")
	if err != nil {
		t.Fatalf("Load() should return defaults for missing file, got error: %v", err)
	}
	if cfg.Defaults.PollInterval != "1s" {
		t.Errorf("default PollInterval = %q, want %q", cfg.Defaults.PollInterval, "1s")
	}
}
```

- [ ] **Step 5: Run test to verify it fails**

```bash
go test ./internal/config/ -v
```

Expected: FAIL — package `config` has no `Load` function.

- [ ] **Step 6: Implement config.go**

Write to `internal/config/config.go`:

```go
package config

import (
	"os"
	"path/filepath"

	"github.com/BurntSushi/toml"
)

type Config struct {
	Projects map[string]string `toml:"projects"`
	Defaults Defaults          `toml:"defaults"`
}

type Defaults struct {
	ColorCycle   []string `toml:"color_cycle"`
	PollInterval string   `toml:"poll_interval"`
	HooksEnabled bool     `toml:"hooks_enabled"`
}

func defaultConfig() Config {
	return Config{
		Projects: make(map[string]string),
		Defaults: Defaults{
			ColorCycle:   []string{"purple", "blue", "green", "orange", "cyan", "pink"},
			PollInterval: "1s",
			HooksEnabled: true,
		},
	}
}

// DefaultPath returns the standard config file path (~/.ccm/config.toml).
func DefaultPath() string {
	home, _ := os.UserHomeDir()
	return filepath.Join(home, ".ccm", "config.toml")
}

// Load reads config from path. Returns defaults if the file doesn't exist.
func Load(path string) (Config, error) {
	cfg := defaultConfig()
	data, err := os.ReadFile(path)
	if err != nil {
		if os.IsNotExist(err) {
			return cfg, nil
		}
		return cfg, err
	}
	if err := toml.Unmarshal(data, &cfg); err != nil {
		return cfg, err
	}
	return cfg, nil
}

// Save writes config to path, creating directories as needed.
func Save(path string, cfg Config) error {
	if err := os.MkdirAll(filepath.Dir(path), 0755); err != nil {
		return err
	}
	f, err := os.Create(path)
	if err != nil {
		return err
	}
	defer f.Close()
	return toml.NewEncoder(f).Encode(cfg)
}
```

- [ ] **Step 7: Run test to verify it passes**

```bash
go test ./internal/config/ -v
```

Expected: PASS

- [ ] **Step 8: Create main.go and root command**

Write to `main.go`:

```go
package main

import (
	"github.com/billski/BossMode/cmd"
)

func main() {
	cmd.Execute()
}
```

Write to `cmd/root.go`:

```go
package cmd

import (
	"fmt"
	"os"

	"github.com/spf13/cobra"
)

var rootCmd = &cobra.Command{
	Use:   "bossmode",
	Short: "Claude Code session manager",
	Long:  "BossMode — monitor and manage multiple Claude Code sessions from a single TUI dashboard.",
	Run: func(cmd *cobra.Command, args []string) {
		fmt.Println("BossMode TUI — coming soon")
	},
}

func Execute() {
	if err := rootCmd.Execute(); err != nil {
		fmt.Fprintln(os.Stderr, err)
		os.Exit(1)
	}
}
```

- [ ] **Step 9: Verify it builds and runs**

```bash
go build -o bossmode.exe . && ./bossmode.exe
```

Expected: Prints "BossMode TUI — coming soon"

- [ ] **Step 10: Commit**

```bash
git add main.go go.mod go.sum cmd/ internal/config/ testdata/config.toml
git commit -m "feat: project scaffold with config loading"
```

---

### Task 2: Session Discovery (read ~/.claude/sessions/)

**Files:**
- Create: `internal/claude/sessions.go`, `internal/claude/sessions_test.go`
- Create: `testdata/sessions/12345.json`

- [ ] **Step 1: Create mock session file**

Write to `testdata/sessions/12345.json`:

```json
{
  "pid": 12345,
  "sessionId": "abc-def-123-456",
  "cwd": "D:\\code\\WTSAdmin",
  "startedAt": 1775835315343,
  "kind": "interactive",
  "entrypoint": "cli"
}
```

- [ ] **Step 2: Write the failing test**

Write to `internal/claude/sessions_test.go`:

```go
package claude

import (
	"path/filepath"
	"runtime"
	"testing"
)

func testdataPath(parts ...string) string {
	_, filename, _, _ := runtime.Caller(0)
	base := filepath.Join(filepath.Dir(filename), "..", "..", "testdata")
	return filepath.Join(append([]string{base}, parts...)...)
}

func TestDiscoverSessions(t *testing.T) {
	sessions, err := DiscoverSessions(testdataPath("sessions"))
	if err != nil {
		t.Fatalf("DiscoverSessions() error: %v", err)
	}
	if len(sessions) != 1 {
		t.Fatalf("got %d sessions, want 1", len(sessions))
	}
	s := sessions[0]
	if s.PID != 12345 {
		t.Errorf("PID = %d, want 12345", s.PID)
	}
	if s.SessionID != "abc-def-123-456" {
		t.Errorf("SessionID = %q, want %q", s.SessionID, "abc-def-123-456")
	}
	if s.Cwd != "D:\\code\\WTSAdmin" {
		t.Errorf("Cwd = %q, want %q", s.Cwd, "D:\\code\\WTSAdmin")
	}
	if s.Kind != "interactive" {
		t.Errorf("Kind = %q, want %q", s.Kind, "interactive")
	}
}

func TestDiscoverSessionsMissingDir(t *testing.T) {
	sessions, err := DiscoverSessions("/nonexistent/dir")
	if err != nil {
		t.Fatalf("should return empty for missing dir, got error: %v", err)
	}
	if len(sessions) != 0 {
		t.Errorf("got %d sessions, want 0", len(sessions))
	}
}
```

- [ ] **Step 3: Run test to verify it fails**

```bash
go test ./internal/claude/ -run TestDiscoverSession -v
```

Expected: FAIL — no `DiscoverSessions` function.

- [ ] **Step 4: Implement sessions.go**

Write to `internal/claude/sessions.go`:

```go
package claude

import (
	"encoding/json"
	"os"
	"path/filepath"
)

// RawSession represents a Claude Code session file from ~/.claude/sessions/*.json.
type RawSession struct {
	PID        int    `json:"pid"`
	SessionID  string `json:"sessionId"`
	Cwd        string `json:"cwd"`
	StartedAt  int64  `json:"startedAt"`
	Kind       string `json:"kind"`
	Entrypoint string `json:"entrypoint"`
}

// DiscoverSessions reads all session JSON files from the given directory.
// Returns empty slice (not error) if the directory doesn't exist.
func DiscoverSessions(sessionsDir string) ([]RawSession, error) {
	entries, err := os.ReadDir(sessionsDir)
	if err != nil {
		if os.IsNotExist(err) {
			return nil, nil
		}
		return nil, err
	}

	var sessions []RawSession
	for _, entry := range entries {
		if entry.IsDir() || filepath.Ext(entry.Name()) != ".json" {
			continue
		}
		data, err := os.ReadFile(filepath.Join(sessionsDir, entry.Name()))
		if err != nil {
			continue
		}
		var s RawSession
		if err := json.Unmarshal(data, &s); err != nil {
			continue
		}
		sessions = append(sessions, s)
	}
	return sessions, nil
}
```

- [ ] **Step 5: Run test to verify it passes**

```bash
go test ./internal/claude/ -run TestDiscoverSession -v
```

Expected: PASS

- [ ] **Step 6: Commit**

```bash
git add internal/claude/sessions.go internal/claude/sessions_test.go testdata/sessions/
git commit -m "feat: session discovery from ~/.claude/sessions/"
```

---

### Task 3: Transcript Parser (read project JSONL files)

**Files:**
- Create: `internal/claude/transcript.go`, `internal/claude/transcript_test.go`
- Create: `testdata/projects/D--code-TestProject/abc-def-123-456.jsonl`

- [ ] **Step 1: Create mock transcript file**

Write to `testdata/projects/D--code-TestProject/abc-def-123-456.jsonl`:

```jsonl
{"type":"permission-mode","permissionMode":"default","sessionId":"abc-def-123-456"}
{"type":"user","message":{"role":"user","content":"fix the login bug"},"uuid":"u1","timestamp":"2026-04-11T10:00:00.000Z","sessionId":"abc-def-123-456","cwd":"D:\\code\\TestProject","gitBranch":"fix/login","version":"2.1.100"}
{"type":"assistant","message":{"model":"claude-opus-4-6","role":"assistant","content":[{"type":"tool_use","id":"t1","name":"Read","input":{"file_path":"src/auth.ts"}}],"usage":{"input_tokens":1500,"output_tokens":200,"cache_read_input_tokens":50000,"cache_creation_input_tokens":10000}},"uuid":"a1","timestamp":"2026-04-11T10:00:05.000Z","sessionId":"abc-def-123-456","cwd":"D:\\code\\TestProject","gitBranch":"fix/login"}
{"type":"assistant","message":{"model":"claude-opus-4-6","role":"assistant","content":[{"type":"tool_use","id":"t2","name":"Edit","input":{"file_path":"src/auth.ts"}}],"usage":{"input_tokens":2000,"output_tokens":500,"cache_read_input_tokens":60000,"cache_creation_input_tokens":0}},"uuid":"a2","timestamp":"2026-04-11T10:01:00.000Z","sessionId":"abc-def-123-456","cwd":"D:\\code\\TestProject","gitBranch":"fix/login"}
```

- [ ] **Step 2: Write the failing test**

Write to `internal/claude/transcript_test.go`:

```go
package claude

import (
	"testing"
)

func TestParseTranscript(t *testing.T) {
	path := testdataPath("projects", "D--code-TestProject", "abc-def-123-456.jsonl")
	tr, err := ParseTranscript(path)
	if err != nil {
		t.Fatalf("ParseTranscript() error: %v", err)
	}
	if tr.SessionID != "abc-def-123-456" {
		t.Errorf("SessionID = %q, want %q", tr.SessionID, "abc-def-123-456")
	}
	if tr.PermissionMode != "default" {
		t.Errorf("PermissionMode = %q, want %q", tr.PermissionMode, "default")
	}
	if tr.GitBranch != "fix/login" {
		t.Errorf("GitBranch = %q, want %q", tr.GitBranch, "fix/login")
	}
	if tr.LastToolName != "Edit" {
		t.Errorf("LastToolName = %q, want %q", tr.LastToolName, "Edit")
	}
	if tr.LastToolInput != "src/auth.ts" {
		t.Errorf("LastToolInput = %q, want %q", tr.LastToolInput, "src/auth.ts")
	}
	if tr.TotalInputTokens != 3500 {
		t.Errorf("TotalInputTokens = %d, want 3500", tr.TotalInputTokens)
	}
	if tr.TotalOutputTokens != 700 {
		t.Errorf("TotalOutputTokens = %d, want 700", tr.TotalOutputTokens)
	}
	if tr.Model != "claude-opus-4-6" {
		t.Errorf("Model = %q, want %q", tr.Model, "claude-opus-4-6")
	}
}

func TestParseTranscriptMissing(t *testing.T) {
	tr, err := ParseTranscript("/nonexistent/file.jsonl")
	if err != nil {
		t.Fatalf("should return empty for missing file, got error: %v", err)
	}
	if tr.SessionID != "" {
		t.Errorf("SessionID = %q, want empty", tr.SessionID)
	}
}
```

- [ ] **Step 3: Run test to verify it fails**

```bash
go test ./internal/claude/ -run TestParseTranscript -v
```

Expected: FAIL — no `ParseTranscript` function.

- [ ] **Step 4: Implement transcript.go**

Write to `internal/claude/transcript.go`:

```go
package claude

import (
	"bufio"
	"encoding/json"
	"os"
)

// TranscriptSummary holds extracted data from a session transcript JSONL file.
type TranscriptSummary struct {
	SessionID        string
	PermissionMode   string
	GitBranch        string
	Model            string
	LastToolName     string
	LastToolInput    string
	TotalInputTokens int64
	TotalOutputTokens int64
	CacheReadTokens  int64
	CacheCreateTokens int64
	MessageCount     int
	LastTimestamp     string
}

type transcriptLine struct {
	Type           string          `json:"type"`
	PermissionMode string          `json:"permissionMode"`
	SessionID      string          `json:"sessionId"`
	GitBranch      string          `json:"gitBranch"`
	Message        json.RawMessage `json:"message"`
}

type messagePayload struct {
	Model   string          `json:"model"`
	Content json.RawMessage `json:"content"`
	Usage   *usagePayload   `json:"usage"`
}

type usagePayload struct {
	InputTokens              int64 `json:"input_tokens"`
	OutputTokens             int64 `json:"output_tokens"`
	CacheReadInputTokens     int64 `json:"cache_read_input_tokens"`
	CacheCreationInputTokens int64 `json:"cache_creation_input_tokens"`
}

type toolUseContent struct {
	Type  string          `json:"type"`
	Name  string          `json:"name"`
	Input json.RawMessage `json:"input"`
}

type toolInput struct {
	FilePath string `json:"file_path"`
	Command  string `json:"command"`
	Pattern  string `json:"pattern"`
}

// ParseTranscript reads a session transcript JSONL and extracts summary data.
// Returns empty summary (not error) if the file doesn't exist.
func ParseTranscript(path string) (TranscriptSummary, error) {
	var summary TranscriptSummary

	f, err := os.Open(path)
	if err != nil {
		if os.IsNotExist(err) {
			return summary, nil
		}
		return summary, err
	}
	defer f.Close()

	scanner := bufio.NewScanner(f)
	scanner.Buffer(make([]byte, 1024*1024), 1024*1024)

	for scanner.Scan() {
		var line transcriptLine
		if err := json.Unmarshal(scanner.Bytes(), &line); err != nil {
			continue
		}

		if line.SessionID != "" {
			summary.SessionID = line.SessionID
		}
		if line.GitBranch != "" {
			summary.GitBranch = line.GitBranch
		}

		switch line.Type {
		case "permission-mode":
			summary.PermissionMode = line.PermissionMode

		case "assistant":
			summary.MessageCount++
			if line.Message == nil {
				continue
			}
			var msg messagePayload
			if err := json.Unmarshal(line.Message, &msg); err != nil {
				continue
			}
			if msg.Model != "" {
				summary.Model = msg.Model
			}
			if msg.Usage != nil {
				summary.TotalInputTokens += msg.Usage.InputTokens
				summary.TotalOutputTokens += msg.Usage.OutputTokens
				summary.CacheReadTokens += msg.Usage.CacheReadInputTokens
				summary.CacheCreateTokens += msg.Usage.CacheCreationInputTokens
			}
			// Extract last tool use
			var contents []toolUseContent
			if err := json.Unmarshal(msg.Content, &contents); err == nil {
				for _, c := range contents {
					if c.Type == "tool_use" {
						summary.LastToolName = c.Name
						var ti toolInput
						if err := json.Unmarshal(c.Input, &ti); err == nil {
							if ti.FilePath != "" {
								summary.LastToolInput = ti.FilePath
							} else if ti.Command != "" {
								summary.LastToolInput = ti.Command
							} else if ti.Pattern != "" {
								summary.LastToolInput = ti.Pattern
							}
						}
					}
				}
			}

		case "user":
			summary.MessageCount++
		}
	}

	return summary, scanner.Err()
}
```

- [ ] **Step 5: Run test to verify it passes**

```bash
go test ./internal/claude/ -run TestParseTranscript -v
```

Expected: PASS

- [ ] **Step 6: Commit**

```bash
git add internal/claude/transcript.go internal/claude/transcript_test.go testdata/projects/
git commit -m "feat: transcript JSONL parser for session monitoring"
```

---

### Task 4: Stats + Settings Parsers

**Files:**
- Create: `internal/claude/stats.go`, `internal/claude/stats_test.go`
- Create: `internal/claude/settings.go`, `internal/claude/settings_test.go`
- Create: `testdata/stats-cache.json`, `testdata/settings.json`

- [ ] **Step 1: Create mock stats-cache.json**

Write to `testdata/stats-cache.json`:

```json
{
  "version": 3,
  "lastComputedDate": "2026-04-10",
  "modelUsage": {
    "claude-opus-4-6": {
      "inputTokens": 125691,
      "outputTokens": 2372327,
      "cacheReadInputTokens": 477712963,
      "cacheCreationInputTokens": 17380420,
      "costUSD": 0
    }
  },
  "totalSessions": 46,
  "totalMessages": 13720,
  "dailyActivity": [
    {"date": "2026-04-10", "messageCount": 21, "sessionCount": 2, "toolCallCount": 34}
  ],
  "dailyModelTokens": [
    {"date": "2026-04-10", "tokensByModel": {"claude-opus-4-6": 50000}}
  ]
}
```

- [ ] **Step 2: Create mock settings.json**

Write to `testdata/settings.json`:

```json
{
  "enabledPlugins": {
    "superpowers@superpowers-marketplace": true,
    "frontend-design@claude-plugins-official": true,
    "vercel@claude-plugins-official": true,
    "github@claude-plugins-official": true
  }
}
```

- [ ] **Step 3: Write failing stats test**

Write to `internal/claude/stats_test.go`:

```go
package claude

import (
	"testing"
)

func TestParseStats(t *testing.T) {
	stats, err := ParseStats(testdataPath("stats-cache.json"))
	if err != nil {
		t.Fatalf("ParseStats() error: %v", err)
	}
	if stats.TotalSessions != 46 {
		t.Errorf("TotalSessions = %d, want 46", stats.TotalSessions)
	}
	if stats.TotalMessages != 13720 {
		t.Errorf("TotalMessages = %d, want 13720", stats.TotalMessages)
	}
	opus, ok := stats.ModelUsage["claude-opus-4-6"]
	if !ok {
		t.Fatal("missing claude-opus-4-6 in ModelUsage")
	}
	if opus.InputTokens != 125691 {
		t.Errorf("opus InputTokens = %d, want 125691", opus.InputTokens)
	}
}
```

- [ ] **Step 4: Write failing settings test**

Write to `internal/claude/settings_test.go`:

```go
package claude

import (
	"testing"
)

func TestParseSettings(t *testing.T) {
	settings, err := ParseSettings(testdataPath("settings.json"))
	if err != nil {
		t.Fatalf("ParseSettings() error: %v", err)
	}
	if len(settings.EnabledPlugins) != 4 {
		t.Errorf("EnabledPlugins count = %d, want 4", len(settings.EnabledPlugins))
	}
	if !settings.EnabledPlugins["vercel@claude-plugins-official"] {
		t.Error("vercel plugin should be enabled")
	}
}
```

- [ ] **Step 5: Run tests to verify they fail**

```bash
go test ./internal/claude/ -run "TestParseStats|TestParseSettings" -v
```

Expected: FAIL — no `ParseStats` or `ParseSettings` functions.

- [ ] **Step 6: Implement stats.go**

Write to `internal/claude/stats.go`:

```go
package claude

import (
	"encoding/json"
	"os"
)

type Stats struct {
	Version          int                       `json:"version"`
	LastComputedDate string                    `json:"lastComputedDate"`
	ModelUsage       map[string]ModelUsage     `json:"modelUsage"`
	TotalSessions    int                       `json:"totalSessions"`
	TotalMessages    int                       `json:"totalMessages"`
	DailyActivity    []DailyActivity           `json:"dailyActivity"`
	DailyModelTokens []DailyModelTokens        `json:"dailyModelTokens"`
}

type ModelUsage struct {
	InputTokens              int64   `json:"inputTokens"`
	OutputTokens             int64   `json:"outputTokens"`
	CacheReadInputTokens     int64   `json:"cacheReadInputTokens"`
	CacheCreationInputTokens int64   `json:"cacheCreationInputTokens"`
	CostUSD                  float64 `json:"costUSD"`
}

type DailyActivity struct {
	Date          string `json:"date"`
	MessageCount  int    `json:"messageCount"`
	SessionCount  int    `json:"sessionCount"`
	ToolCallCount int    `json:"toolCallCount"`
}

type DailyModelTokens struct {
	Date          string            `json:"date"`
	TokensByModel map[string]int64  `json:"tokensByModel"`
}

// ParseStats reads and parses the stats-cache.json file.
// Returns empty stats (not error) if the file doesn't exist.
func ParseStats(path string) (Stats, error) {
	var stats Stats
	data, err := os.ReadFile(path)
	if err != nil {
		if os.IsNotExist(err) {
			return stats, nil
		}
		return stats, err
	}
	err = json.Unmarshal(data, &stats)
	return stats, err
}
```

- [ ] **Step 7: Implement settings.go**

Write to `internal/claude/settings.go`:

```go
package claude

import (
	"encoding/json"
	"os"
)

type Settings struct {
	EnabledPlugins map[string]bool `json:"enabledPlugins"`
}

// ParseSettings reads and parses the settings.json file.
// Returns empty settings (not error) if the file doesn't exist.
func ParseSettings(path string) (Settings, error) {
	var settings Settings
	data, err := os.ReadFile(path)
	if err != nil {
		if os.IsNotExist(err) {
			return Settings{EnabledPlugins: make(map[string]bool)}, nil
		}
		return settings, err
	}
	err = json.Unmarshal(data, &settings)
	return settings, err
}

// PluginNames returns a sorted list of enabled plugin short names.
// Extracts the name before the @ in "name@marketplace" format.
func (s Settings) PluginNames() []string {
	var names []string
	for key, enabled := range s.EnabledPlugins {
		if !enabled {
			continue
		}
		name := key
		for i, c := range key {
			if c == '@' {
				name = key[:i]
				break
			}
		}
		names = append(names, name)
	}
	return names
}
```

- [ ] **Step 8: Run tests to verify they pass**

```bash
go test ./internal/claude/ -run "TestParseStats|TestParseSettings" -v
```

Expected: PASS

- [ ] **Step 9: Commit**

```bash
git add internal/claude/stats.go internal/claude/stats_test.go internal/claude/settings.go internal/claude/settings_test.go testdata/stats-cache.json testdata/settings.json
git commit -m "feat: stats-cache and settings parsers"
```

---

### Task 5: Git Status Reader

**Files:**
- Create: `internal/git/git.go`, `internal/git/git_test.go`

- [ ] **Step 1: Write the failing test**

Write to `internal/git/git_test.go`:

```go
package git

import (
	"testing"
)

func TestGetStatus(t *testing.T) {
	// Use the BossMode repo itself as test subject — it's a git repo
	status, err := GetStatus("D:\\code\\CLITool")
	if err != nil {
		t.Fatalf("GetStatus() error: %v", err)
	}
	if status.Branch == "" {
		t.Error("Branch should not be empty in a git repo")
	}
}

func TestGetStatusNonRepo(t *testing.T) {
	status, err := GetStatus("C:\\Windows\\Temp")
	if err != nil {
		t.Fatalf("should return empty for non-repo, got error: %v", err)
	}
	if status.Branch != "" {
		t.Errorf("Branch = %q, want empty for non-repo", status.Branch)
	}
}
```

- [ ] **Step 2: Run test to verify it fails**

```bash
go test ./internal/git/ -v
```

Expected: FAIL — no `GetStatus` function.

- [ ] **Step 3: Implement git.go**

Write to `internal/git/git.go`:

```go
package git

import (
	"os/exec"
	"strings"
)

type Status struct {
	Branch string
	Dirty  bool
}

// GetStatus returns git branch and dirty status for a directory.
// Returns empty Status (not error) if the directory is not a git repo.
func GetStatus(dir string) (Status, error) {
	var status Status

	branch, err := runGit(dir, "rev-parse", "--abbrev-ref", "HEAD")
	if err != nil {
		return status, nil // not a git repo
	}
	status.Branch = strings.TrimSpace(branch)

	porcelain, err := runGit(dir, "status", "--porcelain")
	if err != nil {
		return status, nil
	}
	status.Dirty = strings.TrimSpace(porcelain) != ""

	return status, nil
}

func runGit(dir string, args ...string) (string, error) {
	cmd := exec.Command("git", args...)
	cmd.Dir = dir
	out, err := cmd.Output()
	if err != nil {
		return "", err
	}
	return string(out), nil
}
```

- [ ] **Step 4: Run test to verify it passes**

```bash
go test ./internal/git/ -v
```

Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add internal/git/
git commit -m "feat: git branch and dirty status reader"
```

---

### Task 6: Hook Events System

**Files:**
- Create: `internal/hooks/hooks.go`, `internal/hooks/hooks_test.go`
- Create: `testdata/events/abc-def-123-456/events.jsonl`

- [ ] **Step 1: Create mock hook events**

Write to `testdata/events/abc-def-123-456/events.jsonl`:

```jsonl
{"type":"mode_change","mode":"plan","ts":1712764800}
{"type":"skill_invoked","skill":"TDD","ts":1712764812}
{"type":"approval_needed","tool":"Bash","command":"npm test","ts":1712764830}
{"type":"activity","state":"generating","ts":1712764845}
```

- [ ] **Step 2: Write the failing test**

Write to `internal/hooks/hooks_test.go`:

```go
package hooks

import (
	"path/filepath"
	"runtime"
	"testing"
)

func testdataPath(parts ...string) string {
	_, filename, _, _ := runtime.Caller(0)
	base := filepath.Join(filepath.Dir(filename), "..", "..", "testdata")
	return filepath.Join(append([]string{base}, parts...)...)
}

func TestReadEvents(t *testing.T) {
	events, err := ReadEvents(testdataPath("events", "abc-def-123-456"))
	if err != nil {
		t.Fatalf("ReadEvents() error: %v", err)
	}
	if len(events) != 4 {
		t.Fatalf("got %d events, want 4", len(events))
	}
	if events[0].Type != "mode_change" {
		t.Errorf("events[0].Type = %q, want %q", events[0].Type, "mode_change")
	}
	if events[0].Mode != "plan" {
		t.Errorf("events[0].Mode = %q, want %q", events[0].Mode, "plan")
	}
	if events[1].Skill != "TDD" {
		t.Errorf("events[1].Skill = %q, want %q", events[1].Skill, "TDD")
	}
	if events[2].Tool != "Bash" {
		t.Errorf("events[2].Tool = %q, want %q", events[2].Tool, "Bash")
	}
	if events[3].State != "generating" {
		t.Errorf("events[3].State = %q, want %q", events[3].State, "generating")
	}
}

func TestReadEventsMissing(t *testing.T) {
	events, err := ReadEvents("/nonexistent/path")
	if err != nil {
		t.Fatalf("should return empty for missing dir, got error: %v", err)
	}
	if len(events) != 0 {
		t.Errorf("got %d events, want 0", len(events))
	}
}

func TestIsEnabled(t *testing.T) {
	dir := t.TempDir()
	if IsEnabled(dir) {
		t.Error("should be disabled when no flag file exists")
	}
	if err := SetEnabled(dir, true); err != nil {
		t.Fatalf("SetEnabled(true) error: %v", err)
	}
	if !IsEnabled(dir) {
		t.Error("should be enabled after SetEnabled(true)")
	}
	if err := SetEnabled(dir, false); err != nil {
		t.Fatalf("SetEnabled(false) error: %v", err)
	}
	if IsEnabled(dir) {
		t.Error("should be disabled after SetEnabled(false)")
	}
}
```

- [ ] **Step 3: Run tests to verify they fail**

```bash
go test ./internal/hooks/ -v
```

Expected: FAIL — no `ReadEvents`, `IsEnabled`, `SetEnabled` functions.

- [ ] **Step 4: Implement hooks.go**

Write to `internal/hooks/hooks.go`:

```go
package hooks

import (
	"bufio"
	"encoding/json"
	"os"
	"path/filepath"
)

type Event struct {
	Type    string `json:"type"`
	Mode    string `json:"mode,omitempty"`
	Skill   string `json:"skill,omitempty"`
	Tool    string `json:"tool,omitempty"`
	Command string `json:"command,omitempty"`
	State   string `json:"state,omitempty"`
	Ts      int64  `json:"ts"`
}

// ReadEvents reads all hook events for a session from its events directory.
// Returns empty slice (not error) if the directory doesn't exist.
func ReadEvents(sessionEventsDir string) ([]Event, error) {
	eventsFile := filepath.Join(sessionEventsDir, "events.jsonl")
	f, err := os.Open(eventsFile)
	if err != nil {
		if os.IsNotExist(err) {
			return nil, nil
		}
		return nil, err
	}
	defer f.Close()

	var events []Event
	scanner := bufio.NewScanner(f)
	for scanner.Scan() {
		var e Event
		if err := json.Unmarshal(scanner.Bytes(), &e); err != nil {
			continue
		}
		events = append(events, e)
	}
	return events, scanner.Err()
}

// LatestState returns the most recent event values for a session.
func LatestState(events []Event) (mode, state string, skills []string) {
	seen := make(map[string]bool)
	for _, e := range events {
		switch e.Type {
		case "mode_change":
			mode = e.Mode
		case "activity":
			state = e.State
		case "skill_invoked":
			if !seen[e.Skill] {
				skills = append(skills, e.Skill)
				seen[e.Skill] = true
			}
		}
	}
	return
}

const enabledFlagFile = "hooks_enabled"

// IsEnabled checks if hooks are enabled by looking for the flag file.
func IsEnabled(ccmDir string) bool {
	_, err := os.Stat(filepath.Join(ccmDir, enabledFlagFile))
	return err == nil
}

// SetEnabled toggles the hooks flag file.
func SetEnabled(ccmDir string, enabled bool) error {
	path := filepath.Join(ccmDir, enabledFlagFile)
	if enabled {
		if err := os.MkdirAll(ccmDir, 0755); err != nil {
			return err
		}
		return os.WriteFile(path, []byte("enabled"), 0644)
	}
	err := os.Remove(path)
	if os.IsNotExist(err) {
		return nil
	}
	return err
}
```

- [ ] **Step 5: Run tests to verify they pass**

```bash
go test ./internal/hooks/ -v
```

Expected: PASS

- [ ] **Step 6: Commit**

```bash
git add internal/hooks/ testdata/events/
git commit -m "feat: hook event reader with enable/disable toggle"
```

---

### Task 7: Core Engine (merge all data sources into Session model)

**Files:**
- Create: `internal/engine/session.go`, `internal/engine/engine.go`, `internal/engine/engine_test.go`

- [ ] **Step 1: Write session.go (the model)**

Write to `internal/engine/session.go`:

```go
package engine

import "time"

type ActivityState string

const (
	StateGenerating ActivityState = "generating"
	StateIdle       ActivityState = "idle"
	StateWaiting    ActivityState = "waiting"
	StateUnknown    ActivityState = "unknown"
)

type Session struct {
	ID              string
	PID             int
	Name            string
	Color           string
	ProjectPath     string
	ProjectName     string
	GitBranch       string
	GitDirty        bool
	Mode            string
	Status          ActivityState
	ContextFill     float64
	TokensUsed      int64
	CostEstimate    float64
	Duration        time.Duration
	LastAction      string
	MCPServers      []string
	RecentSkills    []string
	StartedAt       time.Time
	Model           string
	PermissionMode  string
	MessageCount    int
}
```

- [ ] **Step 2: Write the failing engine test**

Write to `internal/engine/engine_test.go`:

```go
package engine

import (
	"path/filepath"
	"runtime"
	"testing"
)

func testdataPath(parts ...string) string {
	_, filename, _, _ := runtime.Caller(0)
	base := filepath.Join(filepath.Dir(filename), "..", "..", "testdata")
	return filepath.Join(append([]string{base}, parts...)...)
}

func TestRefreshSessions(t *testing.T) {
	eng := New(Options{
		ClaudeDir: testdataPath(),
		CCMDir:    testdataPath(),
		HooksOn:   true,
	})
	sessions, err := eng.RefreshSessions()
	if err != nil {
		t.Fatalf("RefreshSessions() error: %v", err)
	}
	if len(sessions) == 0 {
		t.Fatal("expected at least 1 session")
	}
	s := sessions[0]
	if s.ID != "abc-def-123-456" {
		t.Errorf("ID = %q, want %q", s.ID, "abc-def-123-456")
	}
	if s.PID != 12345 {
		t.Errorf("PID = %d, want 12345", s.PID)
	}
	if s.TokensUsed == 0 {
		t.Error("TokensUsed should be > 0")
	}
	if s.LastAction == "" {
		t.Error("LastAction should not be empty")
	}
}
```

- [ ] **Step 3: Run test to verify it fails**

```bash
go test ./internal/engine/ -v
```

Expected: FAIL — no `New` or `RefreshSessions`.

- [ ] **Step 4: Implement engine.go**

Write to `internal/engine/engine.go`:

```go
package engine

import (
	"fmt"
	"os"
	"path/filepath"
	"strings"
	"time"

	"github.com/billski/BossMode/internal/claude"
	gitpkg "github.com/billski/BossMode/internal/git"
	"github.com/billski/BossMode/internal/hooks"
)

type Options struct {
	ClaudeDir string // ~/.claude
	CCMDir    string // ~/.ccm
	HooksOn   bool
}

type Engine struct {
	opts     Options
	metadata map[string]SessionMeta // session ID -> user-assigned metadata
}

type SessionMeta struct {
	Name  string
	Color string
}

func New(opts Options) *Engine {
	return &Engine{
		opts:     opts,
		metadata: make(map[string]SessionMeta),
	}
}

func (e *Engine) SetMeta(sessionID, name, color string) {
	e.metadata[sessionID] = SessionMeta{Name: name, Color: color}
}

func (e *Engine) RefreshSessions() ([]Session, error) {
	rawSessions, err := claude.DiscoverSessions(filepath.Join(e.opts.ClaudeDir, "sessions"))
	if err != nil {
		return nil, fmt.Errorf("discover sessions: %w", err)
	}

	settings, _ := claude.ParseSettings(filepath.Join(e.opts.ClaudeDir, "settings.json"))
	plugins := settings.PluginNames()

	var sessions []Session
	for _, raw := range rawSessions {
		s := Session{
			ID:          raw.SessionID,
			PID:         raw.PID,
			ProjectPath: raw.Cwd,
			ProjectName: projectName(raw.Cwd),
			StartedAt:   time.UnixMilli(raw.StartedAt),
			Duration:    time.Since(time.UnixMilli(raw.StartedAt)),
			MCPServers:  plugins,
			Status:      StateUnknown,
		}

		// Apply user metadata
		if meta, ok := e.metadata[raw.SessionID]; ok {
			s.Name = meta.Name
			s.Color = meta.Color
		}

		// Find and parse transcript
		transcript := e.findTranscript(raw)
		if transcript.SessionID != "" {
			s.GitBranch = transcript.GitBranch
			s.Model = transcript.Model
			s.PermissionMode = transcript.PermissionMode
			s.TokensUsed = transcript.TotalInputTokens + transcript.TotalOutputTokens
			s.MessageCount = transcript.MessageCount
			if transcript.LastToolName != "" {
				s.LastAction = transcript.LastToolName
				if transcript.LastToolInput != "" {
					s.LastAction += " " + transcript.LastToolInput
				}
			}
		}

		// Git status from working directory
		gitStatus, _ := gitpkg.GetStatus(raw.Cwd)
		if gitStatus.Branch != "" {
			s.GitBranch = gitStatus.Branch
			s.GitDirty = gitStatus.Dirty
		}

		// Hook events
		if e.opts.HooksOn {
			eventsDir := filepath.Join(e.opts.CCMDir, "events", raw.SessionID)
			events, _ := hooks.ReadEvents(eventsDir)
			mode, state, skills := hooks.LatestState(events)
			if mode != "" {
				s.Mode = mode
			}
			if state != "" {
				s.Status = ActivityState(state)
			}
			if len(skills) > 0 {
				s.RecentSkills = skills
			}
		}

		sessions = append(sessions, s)
	}

	return sessions, nil
}

func (e *Engine) findTranscript(raw claude.RawSession) claude.TranscriptSummary {
	projectsDir := filepath.Join(e.opts.ClaudeDir, "projects")
	entries, err := os.ReadDir(projectsDir)
	if err != nil {
		return claude.TranscriptSummary{}
	}
	for _, entry := range entries {
		if !entry.IsDir() {
			continue
		}
		transcriptPath := filepath.Join(projectsDir, entry.Name(), raw.SessionID+".jsonl")
		if _, err := os.Stat(transcriptPath); err == nil {
			summary, _ := claude.ParseTranscript(transcriptPath)
			return summary
		}
	}
	return claude.TranscriptSummary{}
}

func projectName(cwd string) string {
	cwd = filepath.ToSlash(cwd)
	parts := strings.Split(cwd, "/")
	if len(parts) > 0 {
		return parts[len(parts)-1]
	}
	return cwd
}
```

- [ ] **Step 5: Run test to verify it passes**

```bash
go test ./internal/engine/ -v
```

Expected: PASS

- [ ] **Step 6: Commit**

```bash
git add internal/engine/
git commit -m "feat: core engine merging all data sources into session model"
```

---

### Task 8: TUI Styles + Header

**Files:**
- Create: `internal/tui/styles.go`, `internal/tui/header.go`

- [ ] **Step 1: Implement styles.go**

Write to `internal/tui/styles.go`:

```go
package tui

import "github.com/charmbracelet/lipgloss"

var (
	ColorPurple = lipgloss.Color("#bc8cff")
	ColorBlue   = lipgloss.Color("#58a6ff")
	ColorGreen  = lipgloss.Color("#3fb950")
	ColorOrange = lipgloss.Color("#f0883e")
	ColorCyan   = lipgloss.Color("#79c0ff")
	ColorPink   = lipgloss.Color("#f778ba")
	ColorRed    = lipgloss.Color("#f85149")
	ColorYellow = lipgloss.Color("#e3b341")
	ColorDim    = lipgloss.Color("#8b949e")
	ColorWhite  = lipgloss.Color("#c9d1d9")

	NamedColors = map[string]lipgloss.Color{
		"purple": ColorPurple,
		"blue":   ColorBlue,
		"green":  ColorGreen,
		"orange": ColorOrange,
		"cyan":   ColorCyan,
		"pink":   ColorPink,
	}

	HeaderStyle = lipgloss.NewStyle().
			Bold(true).
			Foreground(ColorBlue).
			Border(lipgloss.DoubleBorder()).
			BorderForeground(ColorBlue).
			Padding(0, 1)

	DimStyle = lipgloss.NewStyle().Foreground(ColorDim)

	StatusGenerating = lipgloss.NewStyle().Foreground(ColorOrange)
	StatusIdle       = lipgloss.NewStyle().Foreground(ColorGreen)
	StatusWaiting    = lipgloss.NewStyle().Foreground(ColorRed)

	ModePlan      = lipgloss.NewStyle().Foreground(ColorCyan)
	ModeImplement = lipgloss.NewStyle().Foreground(ColorPurple)
	ModeNormal    = lipgloss.NewStyle().Foreground(ColorDim)

	HelpStyle = lipgloss.NewStyle().Foreground(ColorDim)
)

func ColorForName(name string) lipgloss.Color {
	if c, ok := NamedColors[name]; ok {
		return c
	}
	return ColorBlue
}
```

- [ ] **Step 2: Implement header.go**

Write to `internal/tui/header.go`:

```go
package tui

import (
	"fmt"
	"time"

	"github.com/charmbracelet/lipgloss"
)

func RenderHeader(sessionCount int, hooksOn bool, totalCost float64, width int) string {
	title := lipgloss.NewStyle().Bold(true).Foreground(ColorBlue).Render("B O S S M O D E")

	sessions := DimStyle.Render(fmt.Sprintf("%d sessions", sessionCount))

	hookStatus := StatusGenerating.Render("● hooks on")
	if !hooksOn {
		hookStatus = DimStyle.Render("○ hooks off")
	}

	cost := DimStyle.Render(fmt.Sprintf("$%.2f today", totalCost))
	clock := DimStyle.Render(time.Now().Format("15:04"))

	content := fmt.Sprintf("  %s          %s  %s   %s   %s", title, sessions, hookStatus, cost, clock)

	return HeaderStyle.Width(width - 2).Render(content)
}
```

- [ ] **Step 3: Verify it compiles**

```bash
go build ./internal/tui/
```

Expected: No errors.

- [ ] **Step 4: Commit**

```bash
git add internal/tui/styles.go internal/tui/header.go
git commit -m "feat: TUI styles and header bar component"
```

---

### Task 9: TUI Session Card Rendering

**Files:**
- Create: `internal/tui/sessioncard.go`

- [ ] **Step 1: Implement sessioncard.go**

Write to `internal/tui/sessioncard.go`:

```go
package tui

import (
	"fmt"
	"strings"
	"time"

	"github.com/charmbracelet/lipgloss"
	"github.com/billski/BossMode/internal/engine"
)

func RenderSessionCard(s engine.Session, index int, selected bool, width int) string {
	accent := ColorForName(s.Color)
	accentStyle := lipgloss.NewStyle().Foreground(accent)
	nameStyle := lipgloss.NewStyle().Bold(true).Foreground(accent)

	// Status indicator
	var statusStr string
	switch s.Status {
	case engine.StateGenerating:
		statusStr = StatusGenerating.Render("⟳ generating")
	case engine.StateIdle:
		statusStr = StatusIdle.Render("● idle")
	case engine.StateWaiting:
		statusStr = StatusWaiting.Render("⏸ waiting")
	default:
		statusStr = DimStyle.Render("? unknown")
	}

	// Mode
	var modeStr string
	switch s.Mode {
	case "plan":
		modeStr = ModePlan.Render("plan")
	case "implement":
		modeStr = ModeImplement.Render("implement")
	default:
		modeStr = ModeNormal.Render("normal")
	}

	// Context bar
	contextStr := renderContextBar(s.ContextFill)

	// Cost + duration
	costStr := fmt.Sprintf("$%.2f", s.CostEstimate)
	durStr := formatDuration(s.Duration)

	// Git status
	gitStr := ""
	if s.GitBranch != "" {
		gitIndicator := StatusIdle.Render("✓")
		if s.GitDirty {
			gitIndicator = StatusGenerating.Render("●")
		}
		gitStr = DimStyle.Render(s.GitBranch) + " " + gitIndicator
	}

	// Line 1: number, name, status, mode, context, cost, time
	line1 := fmt.Sprintf("  %s %s  %-20s %-14s %-10s %s  %-7s %s",
		accentStyle.Render("▌"),
		nameStyle.Render(fmt.Sprintf("%d  %s", index+1, padRight(s.ProjectName, 16))),
		statusStr, modeStr, contextStr, costStr, durStr, "")

	// Line 2: subtitle + git
	line2Parts := []string{}
	if s.Name != "" {
		line2Parts = append(line2Parts, DimStyle.Render(s.Name))
	}
	if gitStr != "" {
		line2Parts = append(line2Parts, gitStr)
	}
	line2 := "     " + strings.Join(line2Parts, "     ")

	// Line 3: last action
	line3 := ""
	if s.LastAction != "" {
		line3 = "     " + DimStyle.Render("Last: "+s.LastAction)
	}

	// Line 4: MCP + Skills
	line4Parts := []string{}
	if len(s.MCPServers) > 0 {
		servers := lipgloss.NewStyle().Foreground(ColorCyan).Render(strings.Join(s.MCPServers, " "))
		line4Parts = append(line4Parts, DimStyle.Render("MCP: ")+servers)
	}
	if len(s.RecentSkills) > 0 {
		skills := lipgloss.NewStyle().Foreground(ColorPurple).Render(strings.Join(s.RecentSkills, " "))
		line4Parts = append(line4Parts, DimStyle.Render("Skills: ")+skills)
	}
	line4 := ""
	if len(line4Parts) > 0 {
		line4 = "     " + strings.Join(line4Parts, "  ")
	}

	lines := []string{line1, line2}
	if line3 != "" {
		lines = append(lines, line3)
	}
	if line4 != "" {
		lines = append(lines, line4)
	}

	card := strings.Join(lines, "\n")

	if selected {
		card = lipgloss.NewStyle().Background(lipgloss.Color("#1a1f35")).Render(card)
	}

	return card
}

func renderContextBar(fill float64) string {
	filled := int(fill * 5)
	if filled > 5 {
		filled = 5
	}
	bar := strings.Repeat("█", filled) + strings.Repeat("░", 5-filled)
	pct := fmt.Sprintf("%d%%", int(fill*100))

	var style lipgloss.Style
	switch {
	case fill >= 0.75:
		style = lipgloss.NewStyle().Foreground(ColorRed)
	case fill >= 0.50:
		style = lipgloss.NewStyle().Foreground(ColorYellow)
	default:
		style = lipgloss.NewStyle().Foreground(ColorGreen)
	}
	return style.Render(bar+" "+pct)
}

func formatDuration(d time.Duration) string {
	h := int(d.Hours())
	m := int(d.Minutes()) % 60
	if h > 0 {
		return fmt.Sprintf("%dh%dm", h, m)
	}
	return fmt.Sprintf("%dm", m)
}

func padRight(s string, n int) string {
	if len(s) >= n {
		return s[:n]
	}
	return s + strings.Repeat(" ", n-len(s))
}
```

- [ ] **Step 2: Verify it compiles**

```bash
go build ./internal/tui/
```

Expected: No errors.

- [ ] **Step 3: Commit**

```bash
git add internal/tui/sessioncard.go
git commit -m "feat: TUI session card rendering with colors and context bar"
```

---

### Task 10: TUI Main App (Bubbletea model)

**Files:**
- Create: `internal/tui/app.go`, `internal/tui/help.go`

- [ ] **Step 1: Implement help.go**

Write to `internal/tui/help.go`:

```go
package tui

func RenderHelp() string {
	return HelpStyle.Render(
		"  [n]ew  [k/j]↑↓  [enter]focus  [h]ooks toggle  [c]olor  [r]ename  [q]uit\n" +
			"  [1-9] jump to session   [/] filter   [s] sort   [?] help")
}
```

- [ ] **Step 2: Implement app.go**

Write to `internal/tui/app.go`:

```go
package tui

import (
	"time"

	tea "github.com/charmbracelet/bubbletea"
	"github.com/charmbracelet/lipgloss"
	"github.com/billski/BossMode/internal/engine"
	"github.com/billski/BossMode/internal/hooks"
)

type tickMsg time.Time

type Model struct {
	engine   *engine.Engine
	sessions []engine.Session
	cursor   int
	width    int
	height   int
	hooksOn  bool
	ccmDir   string
	err      error
}

func NewModel(eng *engine.Engine, ccmDir string, hooksOn bool) Model {
	return Model{
		engine:  eng,
		ccmDir:  ccmDir,
		hooksOn: hooksOn,
	}
}

func (m Model) Init() tea.Cmd {
	return tea.Batch(tickCmd(), tea.WindowSize())
}

func tickCmd() tea.Cmd {
	return tea.Tick(time.Second, func(t time.Time) tea.Msg {
		return tickMsg(t)
	})
}

func (m Model) Update(msg tea.Msg) (tea.Model, tea.Cmd) {
	switch msg := msg.(type) {
	case tea.KeyMsg:
		return m.handleKey(msg)

	case tea.WindowSizeMsg:
		m.width = msg.Width
		m.height = msg.Height
		return m, nil

	case tickMsg:
		m.refresh()
		return m, tickCmd()
	}

	return m, nil
}

func (m *Model) refresh() {
	m.hooksOn = hooks.IsEnabled(m.ccmDir)
	sessions, err := m.engine.RefreshSessions()
	if err != nil {
		m.err = err
		return
	}
	m.sessions = sessions
}

func (m Model) handleKey(msg tea.KeyMsg) (tea.Model, tea.Cmd) {
	switch msg.String() {
	case "q", "ctrl+c":
		return m, tea.Quit

	case "j", "down":
		if m.cursor < len(m.sessions)-1 {
			m.cursor++
		}

	case "k", "up":
		if m.cursor > 0 {
			m.cursor--
		}

	case "h":
		m.hooksOn = !m.hooksOn
		hooks.SetEnabled(m.ccmDir, m.hooksOn)

	case "1", "2", "3", "4", "5", "6", "7", "8", "9":
		idx := int(msg.String()[0]-'0') - 1
		if idx < len(m.sessions) {
			m.cursor = idx
		}
	}

	return m, nil
}

func (m Model) View() string {
	if m.width == 0 {
		return "Loading..."
	}

	var totalCost float64
	for _, s := range m.sessions {
		totalCost += s.CostEstimate
	}

	header := RenderHeader(len(m.sessions), m.hooksOn, totalCost, m.width)

	separator := DimStyle.Render("  " + lipgloss.NewStyle().
		Width(m.width-4).
		Render("─────────────────────────────────────────────────────────────────────────"))

	columnHeader := DimStyle.Render("  #  NAME                STATUS        MODE       CONTEXT    COST    TIME")

	cards := ""
	for i, s := range m.sessions {
		cards += RenderSessionCard(s, i, i == m.cursor, m.width) + "\n\n"
	}

	if len(m.sessions) == 0 {
		cards = DimStyle.Render("\n  No active Claude Code sessions detected.\n  Press [n] to launch a new session.\n")
	}

	help := RenderHelp()

	return header + "\n\n" + columnHeader + "\n" + separator + "\n" + cards + separator + "\n" + help + "\n"
}
```

- [ ] **Step 3: Verify it compiles**

```bash
go build ./internal/tui/
```

Expected: No errors.

- [ ] **Step 4: Wire TUI into root command**

Update `cmd/root.go`:

```go
package cmd

import (
	"fmt"
	"os"
	"path/filepath"

	tea "github.com/charmbracelet/bubbletea"
	"github.com/spf13/cobra"
	"github.com/billski/BossMode/internal/config"
	"github.com/billski/BossMode/internal/engine"
	"github.com/billski/BossMode/internal/hooks"
	"github.com/billski/BossMode/internal/tui"
)

var rootCmd = &cobra.Command{
	Use:   "bossmode",
	Short: "Claude Code session manager",
	Long:  "BossMode — monitor and manage multiple Claude Code sessions from a single TUI dashboard.",
	RunE:  runDashboard,
}

func Execute() {
	if err := rootCmd.Execute(); err != nil {
		fmt.Fprintln(os.Stderr, err)
		os.Exit(1)
	}
}

func claudeDir() string {
	home, _ := os.UserHomeDir()
	return filepath.Join(home, ".claude")
}

func ccmDir() string {
	home, _ := os.UserHomeDir()
	return filepath.Join(home, ".ccm")
}

func runDashboard(cmd *cobra.Command, args []string) error {
	cfg, err := config.Load(config.DefaultPath())
	if err != nil {
		return fmt.Errorf("load config: %w", err)
	}
	_ = cfg // will be used for launch command

	eng := engine.New(engine.Options{
		ClaudeDir: claudeDir(),
		CCMDir:    ccmDir(),
		HooksOn:   hooks.IsEnabled(ccmDir()),
	})

	model := tui.NewModel(eng, ccmDir(), hooks.IsEnabled(ccmDir()))
	p := tea.NewProgram(model, tea.WithAltScreen())
	_, err = p.Run()
	return err
}
```

- [ ] **Step 5: Build and run manually**

```bash
go build -o bossmode.exe . && ./bossmode.exe
```

Expected: TUI launches in alt screen, shows header and "No active Claude Code sessions" if none running, or lists active sessions. Press `q` to quit.

- [ ] **Step 6: Commit**

```bash
git add internal/tui/app.go internal/tui/help.go cmd/root.go
git commit -m "feat: TUI dashboard with live session monitoring"
```

---

### Task 11: Launch Command

**Files:**
- Create: `internal/launcher/launcher.go`, `internal/launcher/launcher_test.go`, `cmd/launch.go`

- [ ] **Step 1: Write the failing test**

Write to `internal/launcher/launcher_test.go`:

```go
package launcher

import (
	"testing"
)

func TestBuildWTCommand(t *testing.T) {
	args := BuildWTCommand("D:\\code\\WTSAdmin", "WTSAdmin")
	if len(args) == 0 {
		t.Fatal("expected non-empty args")
	}
	// Should contain wt.exe, new-tab or similar, and the directory
	found := false
	for _, a := range args {
		if a == "D:\\code\\WTSAdmin" {
			found = true
		}
	}
	if !found {
		t.Errorf("args should contain project path, got: %v", args)
	}
}

func TestResolveProject(t *testing.T) {
	projects := map[string]string{
		"WTSAdmin": "D:\\code\\WTSAdmin",
		"DogMap":   "D:\\code\\DogMap",
	}
	path, err := ResolveProject("WTSAdmin", projects)
	if err != nil {
		t.Fatalf("ResolveProject() error: %v", err)
	}
	if path != "D:\\code\\WTSAdmin" {
		t.Errorf("path = %q, want %q", path, "D:\\code\\WTSAdmin")
	}

	_, err = ResolveProject("Unknown", projects)
	if err == nil {
		t.Error("expected error for unknown project")
	}
}
```

- [ ] **Step 2: Run test to verify it fails**

```bash
go test ./internal/launcher/ -v
```

Expected: FAIL — no functions.

- [ ] **Step 3: Implement launcher.go**

Write to `internal/launcher/launcher.go`:

```go
package launcher

import (
	"fmt"
	"os/exec"
	"strings"
)

// ResolveProject maps a project name to its path using the config.
func ResolveProject(name string, projects map[string]string) (string, error) {
	// Case-insensitive lookup
	for k, v := range projects {
		if strings.EqualFold(k, name) {
			return v, nil
		}
	}
	return "", fmt.Errorf("unknown project %q — configure it in ~/.ccm/config.toml under [projects]", name)
}

// BuildWTCommand returns the command arguments for launching a new Windows Terminal
// tab with claude in the given directory.
func BuildWTCommand(projectPath, title string) []string {
	return []string{
		"wt.exe", "new-tab",
		"--title", title,
		"-d", projectPath,
		"cmd", "/c", "claude",
	}
}

// Launch opens a new Windows Terminal window with Claude Code.
func Launch(projectPath, title string) error {
	args := BuildWTCommand(projectPath, title)
	cmd := exec.Command(args[0], args[1:]...)
	return cmd.Start()
}
```

- [ ] **Step 4: Run test to verify it passes**

```bash
go test ./internal/launcher/ -v
```

Expected: PASS

- [ ] **Step 5: Implement cmd/launch.go**

Write to `cmd/launch.go`:

```go
package cmd

import (
	"fmt"

	"github.com/spf13/cobra"
	"github.com/billski/BossMode/internal/config"
	"github.com/billski/BossMode/internal/launcher"
)

var (
	launchName  string
	launchColor string
)

var launchCmd = &cobra.Command{
	Use:   "launch [project]",
	Short: "Launch a new Claude Code session",
	Long:  "Opens a new Windows Terminal window with Claude Code in the specified project directory.",
	Args:  cobra.MaximumNArgs(1),
	RunE:  runLaunch,
}

func init() {
	launchCmd.Flags().StringVar(&launchName, "name", "", "Session name (e.g. 'fixing invoices')")
	launchCmd.Flags().StringVar(&launchColor, "color", "", "Session color (purple, blue, green, orange, cyan, pink)")
	rootCmd.AddCommand(launchCmd)
}

func runLaunch(cmd *cobra.Command, args []string) error {
	cfg, err := config.Load(config.DefaultPath())
	if err != nil {
		return fmt.Errorf("load config: %w", err)
	}

	if len(args) == 0 {
		fmt.Println("Available projects:")
		for name, path := range cfg.Projects {
			fmt.Printf("  %s → %s\n", name, path)
		}
		return fmt.Errorf("usage: bossmode launch <project>")
	}

	projectPath, err := launcher.ResolveProject(args[0], cfg.Projects)
	if err != nil {
		return err
	}

	title := args[0]
	if launchName != "" {
		title = launchName
	}

	fmt.Printf("Launching Claude Code in %s...\n", projectPath)
	return launcher.Launch(projectPath, title)
}
```

- [ ] **Step 6: Verify build**

```bash
go build -o bossmode.exe .
./bossmode.exe launch --help
```

Expected: Shows launch command help.

- [ ] **Step 7: Commit**

```bash
git add internal/launcher/ cmd/launch.go
git commit -m "feat: launch command to open new Claude Code sessions"
```

---

### Task 12: List + Hooks CLI Commands

**Files:**
- Create: `cmd/list.go`, `cmd/hooks.go`

- [ ] **Step 1: Implement cmd/list.go**

Write to `cmd/list.go`:

```go
package cmd

import (
	"fmt"

	"github.com/spf13/cobra"
	"github.com/billski/BossMode/internal/engine"
	"github.com/billski/BossMode/internal/hooks"
)

var listCmd = &cobra.Command{
	Use:   "list",
	Short: "List active Claude Code sessions",
	RunE:  runList,
}

func init() {
	rootCmd.AddCommand(listCmd)
}

func runList(cmd *cobra.Command, args []string) error {
	eng := engine.New(engine.Options{
		ClaudeDir: claudeDir(),
		CCMDir:    ccmDir(),
		HooksOn:   hooks.IsEnabled(ccmDir()),
	})
	sessions, err := eng.RefreshSessions()
	if err != nil {
		return err
	}
	if len(sessions) == 0 {
		fmt.Println("No active Claude Code sessions.")
		return nil
	}
	for i, s := range sessions {
		status := string(s.Status)
		mode := s.Mode
		if mode == "" {
			mode = "normal"
		}
		fmt.Printf("%d. %s (%s) — %s / %s — %d tokens\n",
			i+1, s.ProjectName, s.ID[:8], status, mode, s.TokensUsed)
		if s.Name != "" {
			fmt.Printf("   %s\n", s.Name)
		}
		if s.GitBranch != "" {
			dirty := ""
			if s.GitDirty {
				dirty = " (dirty)"
			}
			fmt.Printf("   branch: %s%s\n", s.GitBranch, dirty)
		}
	}
	return nil
}
```

- [ ] **Step 2: Implement cmd/hooks.go**

Write to `cmd/hooks.go`:

```go
package cmd

import (
	"fmt"

	"github.com/spf13/cobra"
	"github.com/billski/BossMode/internal/hooks"
)

var hooksCmd = &cobra.Command{
	Use:   "hooks [enable|disable|status]",
	Short: "Manage hook integration",
	Args:  cobra.ExactArgs(1),
	RunE:  runHooks,
}

func init() {
	rootCmd.AddCommand(hooksCmd)
}

func runHooks(cmd *cobra.Command, args []string) error {
	dir := ccmDir()
	switch args[0] {
	case "enable":
		if err := hooks.SetEnabled(dir, true); err != nil {
			return err
		}
		fmt.Println("Hooks enabled.")
	case "disable":
		if err := hooks.SetEnabled(dir, false); err != nil {
			return err
		}
		fmt.Println("Hooks disabled.")
	case "status":
		if hooks.IsEnabled(dir) {
			fmt.Println("Hooks: enabled")
		} else {
			fmt.Println("Hooks: disabled")
		}
	default:
		return fmt.Errorf("unknown action %q — use enable, disable, or status", args[0])
	}
	return nil
}
```

- [ ] **Step 3: Verify build and commands**

```bash
go build -o bossmode.exe .
./bossmode.exe list
./bossmode.exe hooks status
```

Expected: `list` shows sessions or "No active sessions". `hooks status` shows enabled/disabled.

- [ ] **Step 4: Commit**

```bash
git add cmd/list.go cmd/hooks.go
git commit -m "feat: list and hooks CLI commands"
```

---

### Task 13: Integration Test + Final Verification

**Files:**
- Create: `integration_test.go`

- [ ] **Step 1: Write integration test**

Write to `integration_test.go`:

```go
package main

import (
	"path/filepath"
	"runtime"
	"testing"

	"github.com/billski/BossMode/internal/engine"
)

func testdataPath(parts ...string) string {
	_, filename, _, _ := runtime.Caller(0)
	base := filepath.Join(filepath.Dir(filename), "testdata")
	return filepath.Join(append([]string{base}, parts...)...)
}

func TestFullPipeline(t *testing.T) {
	eng := engine.New(engine.Options{
		ClaudeDir: testdataPath(),
		CCMDir:    testdataPath(),
		HooksOn:   true,
	})

	sessions, err := eng.RefreshSessions()
	if err != nil {
		t.Fatalf("RefreshSessions() error: %v", err)
	}
	if len(sessions) == 0 {
		t.Fatal("expected at least 1 session from testdata")
	}

	s := sessions[0]

	// Session discovery
	if s.PID != 12345 {
		t.Errorf("PID = %d, want 12345", s.PID)
	}

	// Transcript parsing
	if s.TokensUsed == 0 {
		t.Error("TokensUsed should be > 0 from transcript")
	}
	if s.LastAction == "" {
		t.Error("LastAction should be populated from transcript")
	}

	// Plugins
	if len(s.MCPServers) == 0 {
		t.Error("MCPServers should be populated from settings.json")
	}

	// Hook events
	if s.Mode != "plan" {
		t.Errorf("Mode = %q, want %q (from hook events)", s.Mode, "plan")
	}
	if len(s.RecentSkills) == 0 {
		t.Error("RecentSkills should be populated from hook events")
	}
}
```

- [ ] **Step 2: Run all tests**

```bash
go test ./... -v
```

Expected: ALL PASS

- [ ] **Step 3: Final build and manual smoke test**

```bash
go build -o bossmode.exe .
./bossmode.exe --help
./bossmode.exe list
./bossmode.exe hooks status
./bossmode.exe launch --help
```

Expected: All commands work. Help text displays correctly.

- [ ] **Step 4: Commit**

```bash
git add integration_test.go
git commit -m "feat: integration test covering full data pipeline"
```

- [ ] **Step 5: Push all work**

```bash
git push
```
