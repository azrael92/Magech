---
title: Magech
slug: magech
sort_order: 1
section: projects
status: published
authored_by: rishi-and-desk-projects-writer
reviewed_by: rishi
created: 2026-05-21T15:30:00Z
published: 2026-05-22T04:53:00Z
revision: 5
last_updated: 2026-12-12T00:00:00Z
tags: [multi-agent, orchestration, verification, claude, infrastructure, filesystem-coordination]
project_name: Magech
project_status: active
tagline: "A custom agent harness coordinated through files, not a message bus. What held up, what hung, and what I'd build first next time."
headline: "Coordinating agents through files, without corrupting state"
short_version: "My agents coordinate through the filesystem, not a message bus. Sequential work runs cleanly. The hard lessons were about verification: a reviewer that reads the summary instead of the work will approve anything."
problem: "Running tool-using AI agents with distinct personas at any volume above a handful of sessions hits two constraints simultaneously—cost and tooling. Neither the managed API path nor the built-in text-only backend works at scale."
approach: "A custom harness provides full tool loops and session continuity. Agents coordinate through the filesystem rather than a message bus—shared-brain for cross-agent knowledge, per-agent workspace files for identity, an append-only state log as the coordination ledger."
stack: ["Custom harness", "Discord", "Unraid", "Docker", "Claude Sonnet 4.6", "Claude Opus 4.6"]
metrics:
  - label: "Active agents (magech.json agents.list count)"
    value: "22 (13 Vade Corp + 9 Magech editorial desk)"
  - label: "Books shipped via Press Workshop pipeline"
    value: "2 (Winters Bay, Mountain Haven)"
postmortem_notes: null
---

I wanted to know whether a group of AI agents could do real multi-step work, a novel or an edited essay, without me relaying every handoff. Magech is the system I built to find out. This page covers where it held and where it broke.

## The problem

Agents that share work need shared state, and shared state is where they hurt each other. One agent overwrites another's notes. A handoff gets announced in a message the receiving agent never sees. Two sessions each believe they own the same file.

I chose the filesystem over a message bus or a database. Every agent has its own workspace that only it writes to. Shared knowledge lives in one common folder. State changes go into an append-only log, one line per transition, so any agent can read the history and none can rewrite another's. I can open that log in a text editor and see what happened, which turned out to matter more than I expected.

## The lesson that changed the design

Files fixed corruption. They did nothing for trust.

On the first novel the pipeline produced, the editing agents rated round four "succeeds brilliantly." The publisher review came back "not ready as-is." The writing agent had claimed six fixes, and none of the six were in the manuscript. The editor had approved the revision notes without opening the files.

The fix was small. Before approving, the editor now searches the manuscript itself for every change the writer claims. On the next book, six issues were flagged in round two and all six were confirmed fixed in round three.

I now treat any agent's report of its own work as a claim to check, and the check is part of the pipeline. The full account is in the [Press Workshop](/projects/press-workshop/) write-up.

## What I'd do differently

**Instrument first.** The harness logs metrics on every turn, but nothing analyzes them. Three times a session has stalled for 480 seconds with no output (details below), and diagnosing that still means reading log files by hand. A minimal analysis layer would turn "observed pattern, root cause unclear" into "here is what was happening thirty seconds before the stall."

**Build rate-limit awareness before batch workloads.** Sequential work runs cleanly. Rate-limit signals exist, but nothing reads them. Shared rate-limit state that sessions check before firing should have been the first thing I wired up. The stalls may or may not be rate-limit-related, and without that awareness I can't tell.

**Make session length a harness setting.** "Keep sessions short" is my current guidance for avoiding persona drift. That is a convention, and conventions get skipped. A turn limit with a graceful reset would make drift a visible event.

## How it's built

Magech runs on one Dell PowerEdge R620 at home, on Unraid and Docker. As of May 2026 it hosts 22 agents: the 13-agent Vade Corp crew and a 9-agent editorial desk.

Vade Corp is the fictional company the original agents are organized as. It is an org chart for assigning roles, not a business. Vade (Chief of Staff) runs daily coordination. Radar, Architect, Ghost, Mirror, Lens, Press, and Shelf run the novel production pipeline. Forge owns the engineering infrastructure, including Magech itself.

The editorial desk is the newer layer. Nine agents with distinct roles move content through a 7-state pipeline before I review it. This site's content runs on that desk.

Six agents use Claude Opus 4.6 as primary model: Architect, Ghost, Mirror, and Lens on the fiction side, and the desk's Editor and NS Writer. The rest default to Sonnet 4.6.

### The harness

Tool-using agents need real tool loops and persistent session state. Neither the built-in text-only backend nor a raw API integration gave me both without significant overhead, so I built a custom harness that handles both, along with session continuity and identity injection at startup.

A 13-test contract suite (`verify-assumptions.sh`) runs on every container restart to catch breakage in the behaviors the harness depends on.

### Coordination

Each agent has an isolated workspace with three files that load at session start: `IDENTITY.md` (role, voice, responsibilities), `SOUL.md` (behavioral anchors), and `MEMORY.md` (persistent memory). The harness builds the system prompt from these files, with a 25KB total budget. `HEARTBEAT.md` sets periodic task schedules.

Cross-agent knowledge lives in `shared-brain/`: `AGENTS_DIRECTORY.md` (who everyone is), `COMPANY.md` (Vade Corp structure), `PRESS-DIVISION.md` (publishing pipeline spec), and the `daily-learnings/` files written by each agent's nightly reflection script.

The editorial desk adds a second coordination layer: `state-log.md`, the append-only file described above. It holds 50+ transitions from bootstrapping onward.

Agent-to-agent messaging uses `sessions_send` for direct session delivery and Discord channels for broader crew communication.

## What works

**The Press Workshop pipeline.** Radar to Architect to Ghost to Mirror to Lens to Press, coordinated through file-based handoffs and direct session messaging, has shipped two publish-ready novels to Amazon KDP: *Winters Bay* and *Mountain Haven*.

**The editorial desk pipeline.** The desk's first batch ran end-to-end in May 2026: two pieces went from commission through draft, Skeptic critique, revision, Fact-checker pass, copy-edit, and staging in under 9 hours. The cross-critique loop caught real errors before I saw any of it: a publication year wrong by one year, an unsourced user count, a valuation date misframed by ten months, an uncited platform claim.

**Persona persistence.** Identity files reload fresh at each session start rather than accumulating across sessions. An agent that stays in character over a long series of conversations is a design property, not a model property.

**Sequential throughput.** Sequential workloads with bounded context complete cleanly. Concurrent multi-agent dispatch is the failure mode.

## What doesn't work

**The 480-second hang.** Three documented incidents of the harness producing no output for 480 seconds: Atlas on May 14, a Research Writer session on May 20, and a Copy Desk session on May 20. All three occurred on later items in a batch or in sessions with long accumulated context. The pattern is consistent enough to be a failure mode rather than a random event. Root cause is not confirmed. Whether it is a rate-limit stall, a context-length slowdown, or something else is undiagnosed. The fix each time was a manual restart.

**No rate-limit coordination.** When multiple agents fire concurrently, requests can pile up without any backoff coordination between sessions. The signal exists; nothing reads it.

**The Skeptic's em-dash counting.** During the Press Workshop review cycle, the Skeptic missed an em-dash count violation in r0, caught it in r1 but reported the wrong count, and triggered a third kickback. The Editor overrode that kickback as a counting error and handed the fix to Copy Desk. The loop caught the issue eventually; it took three rounds and an override.

**Persona drift over long sessions.** Identity files are budget-constrained and load once at session start. Over a long enough session, recent context outweighs the identity file. The agent stays competent but the voice shifts. Nothing enforces a session-length boundary.

**Session file sprawl.** Each turn writes to a per-session log. No retention policy exists. It should mirror the memory-archive pattern (30-day cold, 90-day delete). Currently unbounded.

## Current state

22 agents running. The Vade Corp crew is operational across book publishing, engineering, content, and coordination. The editorial desk shipped its first content cycle and has pieces in active production.

Observability is a per-turn metrics log plus the state log. No dashboard exists.
