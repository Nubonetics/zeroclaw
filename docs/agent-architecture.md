# Multi-Agent Architecture

> Status: **reference** (tracks current runtime behavior).
> Last updated: 2026-02-18.

This document describes ZeroClaw's agent runtime: how agents are composed, how they reason over tools and memory, how delegation enables multi-agent workflows, how skills extend behavior, and how SkillForge automates skill discovery.

---

## Overview

ZeroClaw is a trait-driven, modular agent runtime written in Rust. The core design principle is that every major subsystem is defined by a trait and wired through a factory, making each component independently swappable without touching orchestration code.

A running agent composes six pluggable subsystems:

```
                    ┌─────────────────────────────┐
                    │          Agent               │
                    │                              │
                    │  ┌─────────┐  ┌──────────┐  │
  User message ────▶│  │Provider │  │  Memory  │  │
                    │  └────┬────┘  └────┬─────┘  │
                    │       │            │         │
                    │  ┌────▼────────────▼─────┐  │
                    │  │   Agentic Loop        │  │
                    │  │  (turn → tools → LLM) │  │
                    │  └────┬──────────────────┘  │
                    │       │                      │
                    │  ┌────▼────┐  ┌──────────┐  │
                    │  │ Tools[] │  │ Observer  │  │
                    │  └────┬────┘  └──────────┘  │
                    │       │                      │
                    │  ┌────▼─────────────┐        │
                    │  │  ToolDispatcher  │        │
                    │  │ (XML or Native)  │        │
                    │  └──────────────────┘        │
                    └─────────────────────────────┘
```

| Component | Trait | Role |
|---|---|---|
| **Provider** | `Provider` (`src/providers/traits.rs`) | LLM backend (chat, tool calling, streaming) |
| **Tool** | `Tool` (`src/tools/traits.rs`) | Executable capability (shell, file I/O, HTTP, delegate, etc.) |
| **Memory** | `Memory` (`src/memory/traits.rs`) | Persistent recall (SQLite, Markdown, Postgres, Lucid, None) |
| **Observer** | `Observer` (`src/observability/traits.rs`) | Event/metric telemetry (log, OTEL, Prometheus, NOOP) |
| **ToolDispatcher** | `ToolDispatcher` (`src/agent/dispatcher.rs`) | Parses tool calls from LLM output (XML tags or native API) |
| **RuntimeAdapter** | `RuntimeAdapter` (`src/runtime/traits.rs`) | Platform abstraction (native, Docker, WASM) |

---

## Agent Lifecycle

### Construction

Agents are created via the builder pattern (`AgentBuilder`) or from a config file (`Agent::from_config`). The builder requires a provider, tools, memory, observer, and dispatcher. Everything else has sensible defaults.

```
Config (TOML)
  │
  ├── create_provider()      → Box<dyn Provider>
  ├── all_tools_with_runtime() → Vec<Box<dyn Tool>>
  ├── create_memory()        → Arc<dyn Memory>
  ├── create_observer()      → Arc<dyn Observer>
  ├── create_runtime()       → Arc<dyn RuntimeAdapter>
  ├── SecurityPolicy::from_config()
  └── load_skills()          → Vec<Skill>
          │
          ▼
    AgentBuilder::new()
      .provider(...)
      .tools(...)
      .memory(...)
      .observer(...)
      .tool_dispatcher(...)
      .skills(...)
      .build() → Agent
```

### The Agentic Loop

Each call to `Agent::turn()` runs a single user message through the agentic loop:

```
 1. If first turn → build system prompt (tools + skills + identity)
 2. Auto-save user message to memory (if enabled)
 3. Load relevant memory context (top-5 by relevance score)
 4. Enrich user message with memory context
 5. Classify query → select model/hint for routing
 6. Loop (up to max_tool_iterations, default 10):
    a. Convert history → provider messages
    b. Send ChatRequest to provider (with tool specs)
    c. Parse response → (text, tool_calls)
    d. If no tool calls → return final text, trim history, auto-save
    e. Execute tool calls (sequential or parallel)
    f. Format results → append to history
    g. Trim history (keep system messages + last N)
 7. If loop exhausted → error: exceeded max iterations
```

Key safety properties:
- **Bounded iteration**: `max_tool_iterations` (default: 10) prevents runaway loops.
- **History compaction**: `max_history_messages` (default: 50) keeps context bounded. System messages are always preserved; oldest non-system messages are dropped first.
- **Credential scrubbing**: API keys, tokens, and secrets are redacted from tool output before being fed back to the LLM.

---

## Providers

The `Provider` trait is the LLM abstraction layer. Each provider implements:

| Method | Purpose |
|---|---|
| `chat_with_system()` | One-shot prompt with optional system message |
| `chat()` | Structured multi-turn conversation with optional tool specs |
| `chat_with_tools()` | Native function-calling for providers that support it |
| `supports_native_tools()` | Declares whether provider handles tool calls natively |
| `convert_tools()` | Converts `ToolSpec[]` to provider-native format |
| `warmup()` | Pre-establishes HTTP connections (TLS, DNS, HTTP/2) |

### Tool Calling Modes

Two dispatch paths exist depending on provider capabilities:

**Native tool calling** (Anthropic, OpenAI, Gemini): The provider API handles tool definitions natively. The LLM returns structured `ToolCall` objects. `NativeToolDispatcher` extracts them directly.

**Prompt-guided tool calling** (Ollama, others): Tool definitions are serialized as XML instructions and injected into the system prompt. The LLM responds with `<tool_call>` XML tags. `XmlToolDispatcher` parses them out.

### Provider-Specific Payload Formats

```
ToolsPayload::Gemini     → functionDeclarations (Google AI)
ToolsPayload::Anthropic  → tools with input_schema
ToolsPayload::OpenAI     → tools with type: "function"
ToolsPayload::PromptGuided → text instructions in system prompt
```

### Model Routing

The config supports `model_routes`, enabling query classification to route different user intents to different models:

```toml
[[model_routes]]
hint = "research_agent"
provider = "anthropic"
model = "claude-opus-4-20250514"

[[model_routes]]
hint = "fast_agent"
provider = "openrouter"
model = "anthropic/claude-haiku-4-5-20251001"
```

The agent classifies each incoming message and selects the matching route hint, falling back to the default model if no match.

---

## Tools

Every tool implements the `Tool` trait:

```rust
pub trait Tool: Send + Sync {
    fn name(&self) -> &str;
    fn description(&self) -> &str;
    fn parameters_schema(&self) -> serde_json::Value;  // JSON Schema
    async fn execute(&self, args: serde_json::Value) -> Result<ToolResult>;
    fn spec(&self) -> ToolSpec;  // auto-derived from above
}
```

Tools return a `ToolResult { success, output, error }`. The framework never panics on tool failure; errors are fed back to the LLM as context for self-correction.

### Built-In Tools

| Category | Tools | Notes |
|---|---|---|
| **System** | `shell`, `file_read`, `file_write` | Gated by SecurityPolicy and RuntimeAdapter |
| **Web** | `http_request`, `web_search`, `browser`, `screenshot` | Configurable timeouts and URL allowlists |
| **Memory** | `memory_store`, `memory_recall`, `memory_forget` | Direct access to the Memory trait |
| **Git** | `git_operations` | Clone, commit, push, diff, etc. |
| **Scheduling** | `cron_add`, `cron_list`, `cron_remove`, `cron_run` | Persistent task scheduling |
| **Hardware** | `hardware_board_info`, `hardware_memory_read`, `hardware_memory_map` | Peripheral delegation |
| **Integration** | `composio` | Third-party tool aggregation (when enabled) |
| **Multi-agent** | `delegate` | Routes subtasks to named sub-agents |
| **Media** | `image_info` | Image metadata extraction |
| **Notification** | `pushover` | External push notifications |

### Security Gating

Every tool execution passes through `SecurityPolicy`:
- **AutonomyLevel**: `ReadOnly` (observe only) / `Supervised` (default, approval for risky ops) / `Full` (autonomous within policy).
- **ToolOperation**: Each call is classified as `Read` or `Act`. In `ReadOnly` mode, `Act` operations are blocked.
- **Rate limiting**: Sliding-window tracker (actions per hour, default 20). Exceeding the limit blocks further `Act` operations.

---

## Multi-Agent Delegation

The `delegate` tool enables hierarchical multi-agent workflows. A primary agent can hand off specialized subtasks to purpose-built sub-agents, each with independent provider/model/prompt configurations.

### Architecture

```
  Primary Agent (e.g. claude-sonnet on OpenRouter)
      │
      ├── delegate("researcher", "Find papers on X")
      │       │
      │       └── Sub-Agent (claude-opus on Anthropic)
      │               └── single-turn response
      │
      ├── delegate("coder", "Implement function Y", context="...")
      │       │
      │       └── Sub-Agent (codellama on Ollama)
      │               └── single-turn response
      │
      └── Synthesize results → final answer
```

### Configuration

```toml
[agents.researcher]
provider = "anthropic"
model = "claude-opus-4-20250514"
system_prompt = "You are a research specialist. Provide thorough, cited analysis."
temperature = 0.3
max_depth = 3

[agents.coder]
provider = "ollama"
model = "codellama"
temperature = 0.2
max_depth = 2

[agents.summarizer]
provider = "openrouter"
model = "anthropic/claude-haiku-4-5-20251001"
system_prompt = "Summarize concisely. No fluff."
max_depth = 1
```

### Parameters

The delegate tool accepts:

| Parameter | Required | Description |
|---|---|---|
| `agent` | yes | Name of the configured sub-agent |
| `prompt` | yes | The task/prompt to send |
| `context` | no | Additional context prepended to the prompt |

### Safety Constraints

- **Depth limiting**: Each `DelegateTool` instance carries an immutable `depth` counter. When `depth >= agent.max_depth`, delegation is refused. This prevents infinite delegation loops.
- **Security enforcement**: Delegation is classified as `ToolOperation::Act` and is blocked in `ReadOnly` mode or when rate-limited.
- **Timeout**: Each sub-agent call is wrapped in a 120-second timeout.
- **Single-turn execution**: Sub-agents run one prompt and return. They do not get their own tool loop or persistent memory, keeping the blast radius contained.
- **Credential isolation**: Each sub-agent can have its own API key, or fall back to the global credential. Credentials do not leak across agent boundaries.

---

## Skills

Skills are user-defined or community-built capability extensions that augment agent behavior at the prompt level.

### What Skills Do

Skills are loaded at agent construction and injected into the system prompt. They add:
- **Custom instructions** (prompt fragments that shape agent behavior)
- **Custom tools** (shell commands, HTTP calls, or scripts exposed as tool definitions)
- **Domain knowledge** (specialized context the LLM can draw on)

### Skill Formats

**SKILL.toml** (structured):

```toml
[skill]
name = "kubernetes-ops"
description = "Kubernetes cluster management commands"
version = "1.0.0"
author = "zeroclaw_user"
tags = ["devops", "k8s"]

[[tools]]
name = "kubectl_apply"
description = "Apply a Kubernetes manifest"
kind = "shell"
command = "kubectl apply -f"

[tools.args]
file = "Path to the manifest file"

prompts = [
  "When managing Kubernetes resources, always check current state before applying changes.",
  "Use dry-run mode for destructive operations unless explicitly told otherwise."
]
```

**SKILL.md** (simple):

A markdown file parsed for name, description, and prompt content. Lighter-weight than TOML, useful for instruction-only skills without tool definitions.

### Skill Sources

1. **Workspace skills**: `~/.zeroclaw/workspace/skills/<name>/` — user-installed skills.
2. **Open Skills repo**: Auto-cloned from `github.com/besoeasy/open-skills` and synced weekly. Controlled by `ZEROCLAW_OPEN_SKILLS_ENABLED` and `ZEROCLAW_OPEN_SKILLS_DIR`.
3. **Manual install**: `zeroclaw skills install <url-or-path>` copies a skill into the workspace.

### Skill Management CLI

```
zeroclaw skills list       # Show installed skills with metadata
zeroclaw skills install <url>  # Install from GitHub URL or local path
zeroclaw skills remove <name>  # Remove a skill from workspace
```

---

## SkillForge: Automated Skill Discovery

SkillForge is a three-stage pipeline for discovering, evaluating, and integrating skills from external sources.

### Pipeline

```
  Scout                    Evaluate                 Integrate
  ─────                    ────────                 ─────────
  Discover candidates  →   Score each candidate  →  Generate SKILL.toml
  from GitHub/ClawHub      (quality, docs,          and write to skills/
                            security, popularity)
                                  │
                                  ├── auto_integrate  → install directly
                                  ├── manual_review   → flag for human
                                  └── skip            → discard
```

### Configuration

```toml
[skillforge]
enabled = false            # opt-in (default: off)
auto_integrate = true      # auto-install high-scoring skills
sources = ["github", "clawhub"]
scan_interval_hours = 24
min_score = 0.7            # minimum quality threshold (0.0–1.0)
output_dir = "./skills"
```

### Stages

**Scout** (`src/skillforge/scout.rs`): Queries configured sources (GitHub trending/starred, ClawHub registry) for candidate skill repositories. Returns scored `ScoutResult` entries.

**Evaluate** (`src/skillforge/evaluate.rs`): Scores each candidate on code quality, documentation completeness, security posture, and community signals. Produces an `EvalResult` with a `Recommendation`: `AutoIntegrate`, `ManualReview`, or `Skip`.

**Integrate** (`src/skillforge/integrate.rs`): For approved candidates, generates a ZeroClaw-compatible `SKILL.toml` manifest and writes it to the output directory. If `auto_integrate` is enabled, the skill becomes available on the next agent construction.

---

## Memory

The `Memory` trait provides persistent storage and recall across sessions.

### Trait Interface

```rust
pub trait Memory: Send + Sync {
    async fn store(&self, key, content, category, session_id) -> Result<()>;
    async fn recall(&self, query, limit, session_id) -> Result<Vec<MemoryEntry>>;
    async fn get(&self, key) -> Result<Option<MemoryEntry>>;
    async fn list(&self, category, session_id) -> Result<Vec<MemoryEntry>>;
    async fn forget(&self, key) -> Result<bool>;
    async fn count(&self) -> Result<usize>;
    async fn health_check(&self) -> bool;
}
```

### Categories

| Category | Semantics |
|---|---|
| `Core` | Long-term facts, preferences, decisions |
| `Daily` | Session-scoped logs |
| `Conversation` | Current-turn context |
| `Custom(name)` | User-defined (arbitrary string) |

### Backends

| Backend | Key trait | Use case |
|---|---|---|
| **SQLite** | File-based, embeddings support, hybrid search | Default. Good for single-node deployments. |
| **Markdown** | Human-readable flat files, git-friendly | Useful for version-controlled memory. |
| **Lucid** | Local SQLite with upstream mirror | Sync-on-access for distributed setups. |
| **PostgreSQL** | Centralized relational store | Shared memory across multiple agents. |
| **None** | No-op | Testing, stateless mode. |

### Hybrid Search

SQLite and Lucid backends support hybrid search combining:
- **Vector similarity** (semantic, via embeddings) — default weight: 0.7
- **Keyword matching** — default weight: 0.3

Weights are configurable in `[memory]`. Embeddings are computed by a configurable provider (OpenAI, Ollama, etc.) with an LRU cache.

### Memory in the Agent Loop

1. On each turn, `MemoryLoader` recalls the top-5 entries relevant to the user message (above a configurable minimum relevance score).
2. Recalled context is prepended to the user message before sending to the LLM.
3. If `auto_save` is enabled, user messages are stored as `Conversation` entries and assistant responses as `Daily` summaries.
4. Tools (`memory_store`, `memory_recall`, `memory_forget`) give the LLM direct access to memory operations within the agentic loop.

---

## Observability

The `Observer` trait records events and metrics emitted by the agent runtime.

### Events

| Event | When emitted |
|---|---|
| `AgentStart` | Agent session begins (provider + model logged) |
| `LlmRequest` | Immediately before a provider call |
| `LlmResponse` | After provider returns (duration, success, error) |
| `ToolCallStart` | Before tool execution begins |
| `ToolCall` | After tool execution (duration, success) |
| `TurnComplete` | Agent produced a final answer for the turn |
| `ChannelMessage` | Message received/sent on a channel |
| `HeartbeatTick` | Periodic liveness signal |
| `Error` | Component-level error |

### Metrics

- `RequestLatency` — LLM call duration
- `TokensUsed` — Token consumption per call
- `ActiveSessions` — Concurrent sessions gauge
- `QueueDepth` — Pending message queue depth

### Backends

Observers are composable via `MultiObserver`. Available backends: stdout logger, JSON file logger, OTEL exporter, Prometheus metrics, NOOP.

---

## Security Model

Security is enforced at multiple layers, all deny-by-default.

### Layers

```
  User message
      │
      ▼
  SecurityPolicy
    ├── AutonomyLevel (ReadOnly / Supervised / Full)
    ├── ToolOperation gate (Read vs Act)
    ├── Rate limiter (actions/hour, sliding window)
    └── Filesystem scope (workspace-relative paths)
          │
          ▼
  Tool execution
    ├── Input validation (parameter schemas)
    ├── Path traversal prevention
    └── Credential scrubbing on output
          │
          ▼
  Provider call
    ├── Per-agent credential isolation
    └── No secrets in prompts or logs
```

### Autonomy Levels

| Level | Behavior |
|---|---|
| `ReadOnly` | Can observe (memory recall, file read) but all `Act` operations are blocked |
| `Supervised` | Default. Acts are allowed but risky operations require approval |
| `Full` | Autonomous execution within policy bounds |

---

## Data Flow Summary

### Single-Agent Turn

```
User → Channel → Agent.turn()
  → MemoryLoader.recall(query)
  → SystemPromptBuilder.build(tools, skills, identity)
  → Provider.chat(messages, tools)
  → ToolDispatcher.parse(response)
  → [Tool.execute() → scrub → feed back to LLM] × N
  → Final text → Channel → User
  → Auto-save to Memory (if enabled)
```

### Multi-Agent Delegation

```
User → Primary Agent
  → LLM decides to delegate
  → DelegateTool.execute(agent="researcher", prompt="...")
    → create_provider(agent_config)
    → provider.chat_with_system(system_prompt, full_prompt, model, temp)
    → timeout(120s)
    → return ToolResult to primary
  → Primary LLM continues with result
  → Final answer → User
```

---

## Extension Points

To add new capabilities, implement the relevant trait and register in the corresponding factory:

| I want to... | Implement | Register in |
|---|---|---|
| Add an LLM backend | `Provider` | `src/providers/mod.rs` |
| Add a tool | `Tool` | `src/tools/mod.rs` |
| Add a memory backend | `Memory` | `src/memory/mod.rs` |
| Add a channel | `Channel` | `src/channels/mod.rs` |
| Add an observer | `Observer` | `src/observability/mod.rs` |
| Add a runtime | `RuntimeAdapter` | `src/runtime/mod.rs` |
| Add a peripheral | `Peripheral` | `src/peripherals/mod.rs` |
| Add a skill | Write `SKILL.toml` | `~/.zeroclaw/workspace/skills/<name>/` |
| Add a delegate agent | Config entry | `[agents.<name>]` in `config.toml` |

See also:
- [Providers Reference](providers-reference.md)
- [Channels Reference](channels-reference.md)
- [Config Reference](config-reference.md)
- [Hardware Peripherals Design](hardware-peripherals-design.md)
- [Adding Boards and Tools](adding-boards-and-tools.md)
