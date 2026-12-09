# agent-timeline-stack

> **Status: v0.1 overview only.** This repository is a documentation-only overview. The common-package hub is private / not yet published. The IDE panel is now public: [session-summary-display](https://github.com/RCP-DNA/session-summary-display).

A personal **"system of systems"** for running many AI coding agents (Cursor, Grok Build, Claude Code, Codex, and others) across many repositories, while keeping a reliable, timestamped history of what was done, when, and by which agent.

It is made of five small layers that fit together: one shared package of rules and scripts, a per-project timeline, a time-and-history MCP server, an in-editor view of each project's recent history, and a web dashboard that looks across all projects.

## Architecture

```mermaid
flowchart TB
    subgraph AG["AI coding agents"]
        A["Cursor / Grok Build · Claude Code · Codex · …"]
    end

    subgraph L1["1 · Common package distribution (private hub repo)"]
        PKG["package/ — single source of truth<br/>shared .cursor/rules · docs · scripts · templates"]
    end

    subgraph P1["Each dev repository"]
        direction TB
        L2["2 · Timeline logging rules<br/>docs/project/timeline.md"]
        L3["3 · DevTime MCP server<br/>real time · task duration · timeline_append"]
        LOGS["Project logs<br/>timeline.md + task log"]
        SS["Session summary<br/>(last 5 timeline entries)"]
        L4["4 · Per-project IDE panel<br/>Cursor / VS Code extension"]
    end

    L5["5 · All Projects web dashboard<br/>all projects' timelines in one view"]

    PKG -->|"init / overlay distribution"| L2
    PKG -.->|ships extension and scripts| L4
    A -->|follows shared rules| L2
    A <-->|MCP tools| L3
    L3 -->|timestamped entries| LOGS
    L2 -.->|defines format and rules| LOGS
    LOGS -->|summarized| SS
    SS -->|shown in editor| L4
    SS -->|injected at session start| A
    LOGS -->|collected from registered projects| L5
```

ASCII fallback:

```
[1] Common package (private hub: package/)
        |  distributed to every dev repo (rules, docs, scripts, templates)
        v
[2] Timeline rules ──> agents write docs/project/timeline.md
        ^                         ^
        |                         | via MCP tools
   AI agents <──────────── [3] DevTime MCP server
        ^                         |
        |                         v
        |                  project logs (timeline.md + task log)
        |                    |                    |
        |  session summary   v                    v
        +────────────  [4] IDE panel        [5] All Projects
                       (per project,          web dashboard
                        in the editor)        (across projects)
```

### The five layers

1. **Common package distribution** — A private hub repository ("my-first-repo") keeps a `package/` folder that is the single source of truth for the shared `.cursor/rules`, docs, scripts and templates. New projects are initialized from it, and existing projects receive non-destructive overlay updates, so every dev repository follows the same rules.
2. **`timeline.md` per-project logging rules** — Each project keeps `docs/project/timeline.md`. The shared dev-log rule asks agents to record substantive changes, important decisions, verification results, deploys, incidents and handoffs as timestamped entries, including what was requested, what was done, the result, which agent did it, and references to the original agent thread or answer when available.
Each `timeline.md` entry records not only the timestamp and a summary of what was done, but also which AI agent performed the task (e.g., Grok Build, Claude Code, Codex, Cursor), so the dashboard can show per-agent attribution within a single project.
3. **[DevTime MCP server](https://github.com/RCP-DNA/devtime)** — A local MCP server that gives agents the real current date/time, records predicted vs. actual task durations, appends timestamped entries to the project timeline (`timeline_append`), and checks that an agent actually displayed the timestamp it fetched.
4. **Per-project IDE panel** — A small Cursor / VS Code extension (built on the VS Code extension API, extension v0.1.1) distributed with the common package. When a project is opened in the editor, it shows that project's session summary — the last 5 timeline entries — in an editor tab, and regenerates and reloads it whenever the project's `timeline.md` changes. Now public: [session-summary-display](https://github.com/RCP-DNA/session-summary-display).
5. **[All Projects web dashboard](https://github.com/RCP-DNA/all-projects-dashboard)** — A local web dashboard that patrols the registered projects, reads each project's timeline, and shows the latest entries across all projects in one view, with a "stale" view for projects with no recent updates and links from entries back to the original agent answers.

## How the layers connect

```
shared rules (1)
   └─> agents write timeline entries / task records via DevTime (3), following the timeline rules (2)
         └─> logs in each repository (docs/project/timeline.md, task log)
               ├─> session summary (last 5 entries) ─> IDE panel (4), per project
               │                                   └─> fed into the next agent session at start
               └─> All Projects web dashboard (5), across projects
```

- The **hub (1)** distributes the rules, scripts and the IDE extension to every dev repository, so all projects log in the same format.
- **Agents** follow those rules and use **DevTime (3)** to get the real time and to write timestamped timeline and task records into **each repository's logs (2)**.
- A session-summary script turns the latest timeline entries into a short summary. The **IDE panel (4)** shows it inside the editor for that project, and the same summary is injected when a new agent session starts, so the next agent knows what happened before.
- The **dashboard (5)** reads the timelines of all registered projects and gives one cross-project view of what the agents did.

## Public repositories

| Repository | What it is |
| --- | --- |
| [devtime](https://github.com/RCP-DNA/devtime) | **Layer 3.** Local MCP server giving AI coding agents real time, predicted vs. actual task durations, timeline appends and timestamp verification. |
| [session-summary-display](https://github.com/RCP-DNA/session-summary-display) | **Layer 4.** Session Summary Display (v0.1.1): Cursor / VS Code extension that opens the project's session summary (last 5 timeline entries) in an editor tab and refreshes it when the timeline changes. |
| [all-projects-dashboard](https://github.com/RCP-DNA/all-projects-dashboard) | **Layer 5.** Local web dashboard that aggregates every registered project's timeline and links entries to the original agent answers. |
| [multi-site-ranking-engine](https://github.com/RCP-DNA/multi-site-ranking-engine) | Built with this workflow. TypeScript engine for running many comparison/ranking sites from per-site config and evidence, with Grok-assisted research drafts, auditable scoring and static ranking pages. |
| [crowd-level-web](https://github.com/RCP-DNA/crowd-level-web) | Built with this workflow. PHP web tier of a camera-based crowd monitoring system: crowd levels, people counts, anonymized frames, trend graphs and data-feed health monitoring. |
| [mac-remote-controller](https://github.com/RCP-DNA/mac-remote-controller) | Built with this workflow. Documentation-only showcase of an iPhone app that turns the phone into a wireless trackpad and keyboard for a Mac (source not public). |

## Original work and status

The architecture and design of this system of systems are Kady's (RCP-DNA's) original work.

**Status: v0.1 — overview only.** The common-package hub repository is private and not yet published. The per-project IDE panel is now public: [session-summary-display](https://github.com/RCP-DNA/session-summary-display) (v0.1.1).

## License

MIT — see [LICENSE](LICENSE).
