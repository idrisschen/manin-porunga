# Current Porunga architecture

> **Verified 2026-11-15** against the live scheduler and service manager, not against
> source files; operator access updated 2026-12-07. Porunga runs on one VPS, its only
> execution host. The public-facing term in this repository is **VPS**; provider, host
> identity, addresses, ports, private paths, and credentials are omitted.

## What changed since the 2026-11-01 snapshot

| Area | Before | Now |
|---|---|---|
| Operator entry point | Remote terminal sessions | **Orca** desktop and mobile clients (agent sessions, bots, workers, automations), plus a private Telegram DM to Leo |
| Agents | One assistant on the VPS | **Two peer majordomos** on the same VPS with separate identities: Jarvis (Claude lineage) and Leo (GPT lineage, Hermes agent) |
| Execution engines | Claude ran scheduled work | **Claude orchestrates only.** Execution runs on DeepSeek Flash, falls back to Codex on quota exhaustion, never silently back to Claude |
| Notifications | Telegram | **Discord**, one channel per organ (brief, production health, runtime watchdog) |
| Scheduled work | Six user timers | **Nine** user timers (memory maintenance added November 2026; see below) |
| Memory recall | Lexical indexes only | Jarvis memory database with **pgvector** and a local multilingual embedding model, recalled on every prompt; Leo keeps a separate memory service |

## Topology

```mermaid
flowchart LR
  subgraph Operator["Operator access"]
    Orca["Orca desktop · mobile"]
    TG["Private Telegram DM"]
    RC["Claude remote sessions"]
    Mac["Workstation<br/>interactive only"]
  end

  subgraph VPS["VPS · sole Porunga runtime"]
    direction TB
    OrcaRT["Orca runtime<br/>sessions · bots · workers · automations"]
    subgraph Agents["Peer majordomos (separate identities)"]
      Jarvis["Jarvis<br/>Claude lineage"]
      Leo["Leo<br/>GPT lineage · Hermes"]
    end
    Engines["Execution engines<br/>DeepSeek Flash → Codex on quota"]
    Timers["9 systemd user timers"]
    subgraph Mem["Memory (not shared)"]
      JMem["Jarvis: PostgreSQL + pgvector<br/>local embeddings"]
      LMem["Leo: own memory service"]
    end
    Browsers["Isolated browser per agent"]
  end

  subgraph Canon["Private sources of truth"]
    Git["Private Porunga Git repo<br/>code · config · doctrine archive"]
    Vault["Knowledge vault<br/>(synced, shared by both agents)"]
  end

  Orca --> OrcaRT
  OrcaRT --> Jarvis
  OrcaRT --> Leo
  TG --> Leo
  RC --> Jarvis
  Mac -. "edits vault, drives computer use" .-> Vault
  Jarvis -. "local consult · shared vault" .-> Leo
  Jarvis --> Engines
  Jarvis <--> JMem
  Leo <--> LMem
  Timers --> Engines
  Git -->|"pull on each run"| Timers
  Vault <-->|"nightly mirror"| Git
  Timers --> Discord["Discord channels<br/>brief · prod health · watchdog"]
  Timers --> Prods["Client productions (read-only checks)"]
  Public["manin-porunga<br/>public mirror"] -. "not deployed" .-> VPS
```

A static rendering of the same map lives in [`assets/setup-map.html`](assets/setup-map.html)
([PNG](assets/setup-map.png)).

## Operator access

- **Orca.** The operator talks to Jarvis and Leo through Orca, a multi-agent IDE:
  desktop and mobile clients drive agent sessions, bots, workers, and automations whose
  runtime is on the VPS. Code work runs in workers on their own worktrees.
- **Telegram.** A private Telegram DM remains the operator's channel to Leo.
- **Between agents.** Jarvis consults Leo locally through a command-line call and the
  shared knowledge vault; there is no relay between them.
- **External actions.** Third-party messages, pushes, deployments, and deletions stay
  with the operator under the agents' doctrine.

**History.** A private PWA hub, Hublot, used to carry a shared thread, a Claude Router,
leased workers, relays, and approval cards. It was retired on 2026-12-06 with its
services, database, and watchdog.

## Engine routing

| Work | Engine | Fallback |
|---|---|---|
| Replies to the operator, routing, reports | Claude (orchestration) | — |
| Scheduled routines, delegated tasks, code sessions | DeepSeek Flash | Codex, once, on HTTP 402/429 or exhausted balance |
| Memory extraction | DeepSeek Flash | Codex |
| Explicit operator override | Engine named by the operator | none |

A quota gate is checked before each run (prepaid balance floor for DeepSeek). A gate
that cannot be read counts as closed and the work is postponed, never re-routed to
Claude automatically. One scheduled render still calls Claude Code headless and is
listed below as a known exception. Deterministic organs (watchdog, index rebuild, sync, backup)
use no model at all.

## Scheduled work

Nine systemd user timers were active on the VPS during the 2026-11-15 check:

| Organ | Cadence (UTC) | Engine | Output |
|---|---|---|---|
| Deterministic test suite | daily 02:40 | no LLM; unit suite, doc-drift gate, throwaway PostgreSQL schema | Discord on failure |
| Production health (Watchtower) | daily 03:00 | deterministic; DeepSeek only for 🔴 reports | Discord, production-health channel |
| Memory maintenance | daily 03:05 | extraction model for session deltas; bounded sweep | memory database |
| Memory database backup | daily ~03:15, randomized | `pg_dump`, 14-day retention | local dump, verified |
| Morning brief | daily 03:30 | DeepSeek → Codex | Discord, brief channel |
| Knowledge-vault index rebuild | daily 03:30 and at boot | deterministic | structured index |
| Runtime watchdog | daily 04:45 | deterministic, no LLM | Discord, watchdog channel |
| RAM guard | every 10 min | deterministic | restarts, Discord on host pressure |
| Memory sync to Git archive | daily 19:30 | deterministic | private Git commit |
| Daily content render | daily 23:00 | headless Claude Code — known exception to the engine policy, pending migration | shared folder |

The last one belongs to a sibling project; it is listed so the runtime inventory
stays honest.

Every organ has a reader of its verdict — success, failure, absence, or delay. An
organ without a reader must report each failure itself; silent failure is not allowed.

## Persistent services

| Service | Role |
|---|---|
| Orca remote runtime | Agent sessions, bots, workers, and automations driven from Orca desktop and mobile |
| PostgreSQL 17 + pgvector | Jarvis long-term memory |
| Local embedding service | Multilingual embeddings on CPU for memory recall |
| Leo memory service | Leo's own memory; no shared bank with Jarvis |
| Hermes gateway | Leo's messaging integration |
| Claude remote control | Remote sessions from the mobile/web client |
| Per-agent browser on a virtual display | Real web sessions with isolated profiles, observable over VNC |
| File sync | Bidirectional sync of the knowledge vault with the workstation |

## The workstation

The workstation is a `secondary`, interactive client: knowledge-vault editing,
native-app computer use, a personal browser, and an IDE. It runs **no** Porunga
timer, hook-driven background organ, or persistent store.

## Long-term memory

The memory layer is the part of Porunga that most resembles a production LLMOps
pipeline rather than a chat wrapper.

1. **Ingestion.** Finished sessions from the agent harnesses are read in place.
   A cheap extraction model turns transcript deltas into atomic, dated memories
   (`fact`, `episode`, `preference`, `decision`, `observation`, `procedure`), with
   retry classification for quota versus hard failures.
2. **Storage.** PostgreSQL + `pgvector`, one short connection per operation. Each
   memory carries project, entities, importance, occurrence date, and an optional
   expiry; corrections are superseded, never silently overwritten.
3. **Recall.** Hybrid search: multilingual vector similarity fused with French
   full-text ranking through Reciprocal Rank Fusion. The agent receives ranked
   candidates plus an explicit reminder that a rank is not a confidence score.
4. **Interface.** A local MCP server exposes recall, remember, forget, supersede,
   conflicts, and stats. Writes are validated; forgetting is a soft expiry, never
   a physical delete.
5. **Operations.** A nightly bounded sweep catches sessions with no end hook, a
   nightly dump keeps 14 days of backups, and the watchdog reports ingestion
   coverage per harness.

Leo keeps a separate memory service: the two agents share doctrine and the vault,
not a single memory bank.

## Source of truth

| Concern | Authority |
|---|---|
| Production code, deployment configuration, doctrine archive | Private Porunga Git repository |
| Doctrine editing and project knowledge | Private knowledge vault (mirrored nightly into Git) |
| Production execution and scheduled work | VPS |
| Episodic memory | Jarvis memory database — explicitly non-canonical |
| Selected machine-generated reports | Local artefacts and private Discord channels; never the code or doctrine authority |
| Public examples, documentation, and eval fixtures | This repository |

## Operational checks

Run these on the VPS when checking live state:

```bash
systemctl --user list-timers --all
systemctl --user list-units --type=service --state=running
systemctl list-units --type=service --state=running   # system-level helpers
```

The source tree is not runtime evidence. Confirm the active unit and its latest
verdict before describing a routine as healthy.
