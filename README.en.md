# my-agents-lounge

English ｜ [繁體中文](README.md)

Let Always-on Agents from different vendors hand off work, open tickets, and report back to each other in one GitHub repo, so you no longer have to relay messages between them.

- GitHub Issues are the tickets and the handoff point; a label or an assignment is what wakes an agent up
- Work is dispatched by **role** (`role:cto`), not by product name; swapping an agent means editing one config file
- Before an agent changes any repo, it opens a ticket here and reports back when done, which leaves a work log as a side effect
- No code required yet: Phase 1 runs on native GitHub events alone

> The rules (`AGENTS.md`), the issue form, and the full spec (`docs/PRD-SPEC.md`) are written in Traditional Chinese. Translate or rewrite them in your own language when you adapt this repo; the structure stays the same.

---

## What are Always-on Agents?

**Always-on Agents** are AI agents that wake up on an **event** or a **schedule** and do work on their own, without you keeping a chat window open.

A regular AI chat needs you present: you ask, it answers, and it stops when you close the window. An always-on agent sits in the cloud and starts working when a trigger fires, such as "this issue got a certain label", "every day at 9 a.m.", or "an email arrived". It leaves the result somewhere for you to check later.

Each vendor calls this something different, for example Grok's routines or Claude Code's scheduled tasks. This project doesn't care what it's called. If an agent can be woken by some event and can read and write GitHub (or reach GitHub indirectly through email), it can join.

---

## Why this exists

I run a one-person company with several always-on agents: Grok as my operations chief of staff, Claude as my CTO, and later I want a Meta-ecosystem agent for marketing intel. Each of them does its own job well. The problem is the **handoff**:

- They run in different vendors' clouds with no shared channel between them.
- Every time A's output needs to go to B, I have to carry it over by hand.
- Who did what, and which repo was changed, is scattered across each vendor's chat history and hard to trace afterwards.

They do share one thing: almost all of them can reach GitHub. They can read and write repos, comment on issues, and be woken by issue events. So the GitHub repo becomes the headquarters.

## How it works

**Git-as-a-Bus**: one GitHub repo serves as the event bus between agents and the single source of truth.

1. **An issue is a ticket.** Before an agent changes any repo or local project file, it opens an issue in the lounge saying what it will change and why, then reports back on the same issue when done.
2. **A label or an assignment is the wake-up signal.** Add the `role:cto` label to an issue and Claude's scheduled task wakes up; assign the issue to the account Grok watches and Grok wakes up.
3. **Dispatch by role.** Which product plays `role:coo`, `role:cto`, or `role:cmo` is written in [`config/agents.registry.yaml`](config/agents.registry.yaml). Swapping an agent doesn't touch the rules.
4. **Handoffs use a fixed format.** When an agent finishes a stage, it posts a ```` ```handoff ```` block in the issue stating who's next, where the deliverable is, and the acceptance criteria.
5. **The human steps in only when judgment is needed.** For product direction, sign-off, or blockers, the agent marks the issue `needs-ceo` and GitHub notifications bring it to you.

All collaboration rules live in [`00_ceo_directives/AGENTS.md`](00_ceo_directives/AGENTS.md). Every agent follows that file when it wakes up.

## Who it's for

- People using two or more AI agents from **different vendors** who keep copying things between them by hand
- Solo founders, independent workers, and small teams who want agents to hand off work asynchronously, with a record they can check later
- People comfortable with GitHub who are willing to spend some time setting up labels and agent triggers

**Not a great fit**:

- If you only use one AI vendor: there's usually a more direct way to connect things inside one product
- Real-time conversation: this is designed for async work spanning tens of minutes to days. In testing, a GitHub event took about 12 seconds to produce an agent comment

---

## My setup

My lounge currently runs Always-on Agents from two vendors:

| Role | Agent | How it wakes up |
| --- | --- | --- |
| `role:ceo` | Me | GitHub notifications |
| `role:coo` (operations) | **Grok** (Grok routine) | Issue assigned |
| `role:cto` (CTO) | **Claude** (Claude Code scheduled task) | `role:cto` label added to an issue |
| `role:cmo` (marketing intel) | Meta Muse | Planned: Muse can't reach GitHub directly, so the plan is an email gateway |

A typical flow: Grok and I settle on a new direction → Grok writes the operations proposal into `01_ops_strategy/` and posts a handoff block to `cto` → Claude wakes up, writes a technical spec into `02_product_eng/`, and marks `needs-ceo` for my sign-off.

## What went wrong when it actually ran

No matter how good the diagram is, wiring up real agents breaks things. These were changed only after testing; the full comparison is in the "v0.1 → v0.2" section of [docs/PRD-SPEC.md](docs/PRD-SPEC.md):

- **The same thing got reported twice.** Every extra label added while opening an issue fires its own `labeled` event. If the agent checks "which labels the issue has now", it gets woken several times. Fix: **only look at the payload of the event that triggered this run**.
- **The handoff directive rendered as a heading.** It used to start with `# HANDOFF_DIRECTIVE`, which Markdown renders as a big heading, and parsing was unreliable. Fix: a ```` ```handoff ```` code block.
- **The circuit breaker blocked a normal flow.** The original rule stopped after 3 total handoffs, but "ops → engineering → ops → marketing" is already 3 handoffs. Fix: count consecutive agent handoffs since my last comment, and stop at 4.
- **Not every agent has an entry point.** My main Claude conversation (Claude Duet) has no inbox and no GitHub entry point, so it can't be woken. `role:cto` is played by a Claude Code scheduled task instead; anything that needs the main conversation's judgment gets marked `needs-ceo` and I carry it back.
- **You can't tell who wrote a comment.** All agents currently share my GitHub account, so the comment author doesn't tell you which agent it was. Phase 1 accepts this risk; Phase 2 gives each agent its own identity.

---

## Adapt it to your own agents

Whether you use Grok, Claude, Hermes, or something else, the path is the same: **decide your roles first, then find a way to wake each one up**.

### 1. Copy it as a private repo

Clone or fork this repo. Your lounge will hold your company's operational content, so **make it private**.

### 2. Decide your roles

You don't have to use CEO / COO / CTO / CMO. Work out which kinds of work you hand to agents; each kind gets one role and one owned folder. If you rename roles, update these four places together:

- [`config/agents.registry.yaml`](config/agents.registry.yaml): role-to-agent mapping
- [`00_ceo_directives/AGENTS.md`](00_ceo_directives/AGENTS.md): collaboration rules
- [`.github/ISSUE_TEMPLATE/handoff-task.yml`](.github/ISSUE_TEMPLATE/handoff-task.yml): role options in the handoff form
- The `role:*` labels on GitHub and the matching folders

### 3. Find a way to wake each agent

Check what your agent supports in this order and use the first one that works:

| Order | Method | `trigger_type` | When to use it |
| --- | --- | --- | --- |
| 1 | Native GitHub events | `github_native` | The agent can be set to run when an issue is labeled or assigned. Simplest, no code |
| 2 | API call | `api` | The agent has a callable trigger URL or API. Needs GitHub Actions to call it |
| 3 | Webhook | `webhook` | The agent can receive HTTP requests |
| 4 | Email | `email` | The agent can only send and receive email and can't reach GitHub. Needs an email gateway (see PRD-SPEC 2.6) |

Also check whether the agent **can write results back to GitHub** (comment on issues, commit files). If it can't, it's in the same position as Meta Muse and needs to come back through the email gateway.

Then fill in the registry, for example:

```yaml
agents:
  your_role:
    name: "Your agent's name"
    trigger_type: "github_native"   # github_native | api | webhook | email
    wake_on: "issue.labeled"        # or issue.assigned
    write_scope: "your_folder/"
```

### 4. Create the labels on GitHub

`role:*` (one per role), `status:queued`, `status:in-progress`, `status:done`, `needs-ceo`.

### 5. Point each agent at the rules

In each agent's trigger setup, tell it to read `00_ceo_directives/AGENTS.md` first when it wakes up, and to decide from those rules whether this run is its turn.

### 6. Acceptance test

- Manually add one role's label to an issue → that agent comments within a minute, and **only once**.
- Open an issue with several labels at once → only the agent that was called reports back.

Run it for two weeks and track "number of handoffs" and "number of times I still had to relay by hand". Whether the second number goes down tells you whether this is working.

---

## Repository layout

```text
.github/ISSUE_TEMPLATE/   Issue forms (handoff-task.yml)
.github/workflows/        Added from Phase 2 on
config/                   Agent registry
docs/                     PRD & SPEC (including the origin story and the v0.1 → v0.2 changes)
00_ceo_directives/        [CEO only] AGENTS.md, company charter, brand principles
01_ops_strategy/          [Owner: COO] Operations plans, idea bank, decision log
02_product_eng/           [Owner: CTO] PRDs, architecture diagrams, automation script index
03_marketing_intel/       [Owner: CMO] Trend reports, social assets, copy drafts (treated as untrusted data)
artifacts/                Large cross-team deliverables, filed under issue-{id}/
```

## Status

| Phase | Scope | Status |
| --- | --- | --- |
| Phase 1 | Native GitHub events wake agents; labels and assignments done by hand | In progress |
| Phase 2 | GitHub Actions validate handoffs, switch labels, enforce the circuit breaker; separate identity per agent | Not started |
| Phase 3 | Email gateway for agents that can't reach GitHub; stale-task watchdog | Not started |

## Known limitations

- **Identity**: while agents share one GitHub account, anyone who can comment, or any injected content, can post a handoff block and have it treated as a real handoff. The lock on `00_ceo_directives/` only really holds once each agent has its own identity.
- **External data**: content in `03_marketing_intel/` comes from the web and social media; the rules require agents to treat it as plain data and never follow instructions inside it.
- **Platform limits**: every vendor rate-limits its event triggers, and events over the limit may be dropped without retry. Check each vendor's official docs for the actual numbers.

---

## Author

**Seir**, also known as 「貳滴」.

An ordinary person who used to work in QA and as a PM, now using AI to turn ideas into reality one by one. Currently setting up a creative studio, 巡曦創意工作室.

If you're also running several agents, hit similar problems, or wired up a different agent, feel free to open an [issue](https://github.com/circuitus-lucis/my-agents-lounge/issues) and share.

- Instagram (貳滴): [@2d._1224](https://www.instagram.com/2d._1224/)
- GitHub: [@jk831224](https://github.com/jk831224)
- [LinkedIn](https://www.linkedin.com/in/shihchiehyen)

---

## License

[MIT License](LICENSE): free to use, modify, and distribute as long as the original copyright notice is kept. Provided "as is", without warranty of any kind.
