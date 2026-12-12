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
revision: 7
last_updated: 2026-12-12T00:00:00Z
tags: [multi-agent, orchestration, verification, claude, infrastructure, filesystem-coordination]
project_name: Magech
project_status: dormant
tagline: "A custom agent harness coordinated through files, not a message bus. What held up, what hung, and what I'd build first next time."
headline: "Coordinating agents through files, without corrupting state"
short_version: "My agents coordinate through the filesystem, not a message bus. Sequential work runs cleanly. The hard lessons were about verification: a reviewer that reads the summary instead of the work will approve anything."
problem: "Running tool-using AI agents with distinct personas at any volume above a handful of sessions hits two constraints simultaneously—cost and tooling. Neither the managed API path nor the built-in text-only backend works at scale."
approach: "A custom harness provides full tool loops and session continuity. Agents coordinate through the filesystem rather than a message bus—shared-brain for cross-agent knowledge, per-agent workspace files for identity, an append-only state log as the coordination ledger."
stack: ["Custom harness", "Discord", "Claude Sonnet 4.6", "Claude Opus 4.6"]
metrics:
  - label: "Books finished via Press Workshop pipeline"
    value: "2 (Winters Bay, Mountain Haven)"
postmortem_notes: null
---

I wanted to know whether a group of AI agents could do real multi-step work, a novel or an edited essay, without me relaying every handoff. Magech is the system I built in early 2026 to find out. It is paused now. This page is a retrospective: where it held, where it broke, and what I would build differently today.

## The problem

Agents that share work need shared state, and shared state is where they hurt each other. One agent overwrites another's notes. A handoff gets announced in a message the receiving agent never sees. Two sessions each believe they own the same file.

I chose the filesystem over a message bus or a database. Every agent had its own workspace that only it wrote to. Shared knowledge lived in one common folder. State changes went into an append-only log, one line per transition, so any agent could read the history and none could rewrite another's. I could open that log in a text editor and see what happened, which turned out to matter more than I expected.

## The lesson that changed the design

Files fixed corruption. They did nothing for trust.

On the first novel the pipeline produced, the editing agents rated round four "succeeds brilliantly." I then gave the manuscript to several different models outside the pipeline and asked each for a publisher's verdict. It came back "not ready as-is." The writing agent had claimed six fixes, and none of the six were in the manuscript. The editor had approved the revision notes without opening the files.

The fix was small. Before approving, the editor had to search the manuscript itself for every change the writer claimed. On the next book, six issues were flagged in round two and all six were confirmed fixed in round three.

Pairing a generator with an independent verifier is now a standard pattern with a name. In February 2026 I found it by shipping a broken draft. The full account is in the [Press Workshop](/projects/press-workshop/) write-up.

## What I'd build today

**Less of it.** Tool loops, resumable sessions, subagents and memory files now ship in standard agent tooling. I wrote all four by hand. I would not write any of them again.

**Fewer agents.** I ran 22 personas. A lot of the effort went into coordinating them, and several could have been one agent with a checklist. Today I would start with one agent and add another only where it needs separate context or has to check someone else's work.

**A small router and strong workers.** A small local model can track state and decide who goes next. The writing and reviewing should go to the strongest models available, and the reviewer should be a different model from the writer. The outside models caught what the in-house reviewers approved.

**Verification as a pipeline step.** Any agent's report of its own work is a claim. The check belongs in the pipeline, where it cannot be skipped.

**Limits in the harness.** "Keep sessions short" was my guidance for avoiding persona drift. That is a convention, and conventions get skipped. Session length and rate limits should be settings the harness enforces.

**Queryable logs from day one.** I logged every turn and never built a way to ask the log a question.

## How it was built

Vade Corp is the fictional company the original agents were organized as. It is an org chart for assigning roles, not a business. Vade (Chief of Staff) ran daily coordination. Radar, Architect, Ghost, Mirror, Lens, Press, and Shelf ran the novel production pipeline. Forge owned the engineering infrastructure, including Magech itself.

The editorial desk was the newer layer. Nine agents with distinct roles moved content through a 7-state pipeline before I reviewed it. The first version of this site was written on that desk.

At the time, six agents ran on Claude Opus 4.6: Architect, Ghost, Mirror, and Lens on the fiction side, and the desk's Editor and NS Writer. The rest ran on Sonnet 4.6.

### The harness

Tool-using agents need real tool loops and persistent session state. In early 2026 I could not get both without significant overhead, so I built a custom harness that handled both, along with session continuity and identity injection at startup. A cleaned copy of the code is on GitHub: [azrael92/agent-harness](https://github.com/azrael92/agent-harness).

A 13-test contract suite (`verify-assumptions.sh`) ran on every container restart to catch breakage in the behaviors the harness depended on.

### Coordination

Each agent had an isolated workspace with three files that loaded at session start: `IDENTITY.md` (role, voice, responsibilities), `SOUL.md` (behavioral anchors), and `MEMORY.md` (persistent memory). The harness built the system prompt from these files, with a 25KB total budget. `HEARTBEAT.md` set periodic task schedules.

Cross-agent knowledge lived in `shared-brain/`: `AGENTS_DIRECTORY.md` (who everyone is), `COMPANY.md` (Vade Corp structure), `PRESS-DIVISION.md` (publishing pipeline spec), and the `daily-learnings/` files written by each agent's nightly reflection script.

The editorial desk added a second coordination layer: `state-log.md`, the append-only file described above. It runs from bootstrapping through the last published piece.

Agent-to-agent messaging used `sessions_send` for direct session delivery and Discord channels for broader crew communication.

## What worked

**The Press Workshop pipeline.** Radar to Architect to Ghost to Mirror to Lens to Press, coordinated through file-based handoffs and direct session messaging, produced two finished novels: *Winters Bay* and *Mountain Haven*. Neither was put on sale.

**The editorial desk pipeline.** The desk's first batch ran end-to-end in May 2026: two pieces went from commission through draft, Skeptic critique, revision, Fact-checker pass, copy-edit, and staging in under 9 hours. The cross-critique loop caught real errors before I saw any of it: a publication year wrong by one year, an unsourced user count, a valuation date misframed by ten months, an uncited platform claim.

**Persona persistence.** Identity files reloaded fresh at each session start rather than accumulating across sessions. An agent that stays in character over a long series of conversations is a design property, not a model property.

**Sequential throughput.** Sequential workloads with bounded context completed cleanly. Concurrent multi-agent dispatch was the failure mode.

## What didn't

**No rate-limit coordination.** When multiple agents fired concurrently, requests piled up without any backoff coordination between sessions. The signal existed; nothing read it.

**The Skeptic's em-dash counting.** During the Press Workshop review cycle, the Skeptic missed an em-dash count violation in r0, caught it in r1 but reported the wrong count, and triggered a third kickback. The Editor overrode that kickback as a counting error and handed the fix to Copy Desk. The loop caught the issue eventually; it took three rounds and an override.

**Persona drift over long sessions.** Identity files were budget-constrained and loaded once at session start. Over a long enough session, recent context outweighed the identity file. The agent stayed competent but the voice shifted.

**Session file sprawl.** Each turn wrote to a per-session log, with no retention policy.
