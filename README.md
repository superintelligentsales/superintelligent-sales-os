# Superintelligent Sales OS

A free, open-source sales operating system. It puts one sales method behind every role on a B2B sales team, as AI skills that work from your own pipeline, calls, and calendar.

The OS is organized by role. Each role gets its own set of skills, and every skill reads the same setup, so all of them work from the same picture of your company, buyers, and sales process. Manager skills are live now. Leader and rep skills have started. RevOps skills come next. One install gets every skill released so far.

Every skill follows one rule: **verified, not vibes.** When the evidence isn't there, the skill asks for it instead of guessing.

## The OS at a glance

| Role | Who it's for | Status | Skills today |
|---|---|---|---|
| **Set up the OS** | Every role. Run it first. | Live | 1 |
| **Manager** | Frontline sales managers | Live | 10 |
| **Leader** | CROs and VPs of Sales | Started | 1 |
| **Rep** | AEs, SDRs, and CSMs | Started | 1 |
| **RevOps** | Heads of RevOps | Planned | Planned |

## Set up the OS (every role)

| Skill | What it does | Try asking |
|---|---|---|
| **Customization onboarding** | Learns your company, buyers, sales process and team before anything else runs. Run it first. | "Set up the OS" |

## Manager skills (live)

Ten skills for the questions a frontline sales manager asks every week.

### Forecast and deals

| Skill | What it does | Try asking |
|---|---|---|
| **Forecast triangulation** | Builds your team forecast as a range by comparing three methods (rep commit, stage-weighted pipeline, historical run rate) and treats the gap between them as the warning sign. | "Is my commit real?" |
| **Deal review** | Scores one deal from its call transcripts against SPICED or MEDDPICC, with a buyer quote behind every point, the gaps that put the deal at risk, and the questions to ask on the next call. | "Is this deal real?" |

### Coaching

Most coaching starts with whatever felt wrong on the last call a manager heard. Sometimes that is the right place to start. Often the rep had a volume problem, not a skill problem, and weeks of call coaching change nothing. These skills put a method under that decision: check the evidence, find the real constraint, coach one thing, and track whether it happened.

| Skill | What it does | Try asking |
|---|---|---|
| **TASK diagnostic** | Checks a rep's Target, Activities, Skill and Knowledge so you look at volume before you coach conversion. | "Diagnose this rep" |
| **Development plan generator** | Turns an accepted diagnosis into a 30-60-90 day plan focused on one skill. | "Build this rep's development plan" |
| **Five-step coaching conversation** | Prepares an evidence-based coaching conversation that ends in a commitment the rep owns. | "Help me coach this rep" |
| **AI roleplay partner** | Plays the buyer so a rep can practice before the call that matters, then debriefs against evidence. | "Role-play the CFO" |
| **Action tracking** | Records coaching commitments and keeps what was agreed separate from what was actually done. | "What is open from last week's coaching?" |
| **Coaching orchestrator** | Looks across your team and picks each rep's next coaching action. | "What should I coach across my team?" |

### Weekly rhythm

| Skill | What it does | Try asking |
|---|---|---|
| **Weekly 1:1 prep** | Prepares you for one rep's weekly 60-minute 1:1 from the evidence you have, with an agenda and the follow-up to send by the next day. | "Prep my 1:1 with this rep" |
| **Meeting rhythm analysis** | Reads your calendar and shows where your week goes, how 1:1 time is spread across reps, and which meetings are missing. | "Analyze my calendar" |

## Leader skills (started)

| Skill | What it does | Try asking |
|---|---|---|
| **Funnel check** | Calculates each stage's conversion rate from your own numbers, compares it with cited benchmarks, and ranks the top three revenue issues in dollars. | "Where is my funnel leaking?" |

Planned next for leaders: go-to-market strategy, target setting, forecast reconciliation, capacity planning, and board narrative.

## Rep skills (started)

| Skill | What it does | Try asking |
|---|---|---|
| **Proposal generator** | Turns one deal's calls, emails and notes into a proposal in the buyer's own words, with a source for every quote, number and promise, and a plan for the proposal meeting. | "Write the proposal for this deal" |

## Coming next: Rep and RevOps

- **Rep** (AEs, SDRs, and CSMs): prospecting, discovery, demo, solutioning, business case, negotiation and contracts, and close and handoff.
- **RevOps** (Heads of RevOps): CRM data quality, lead and account scoring, quota and territory design, tech stack review, and AI change management.

Planned roles and skills describe the roadmap. Scope and order may change. Everything is built in public in this repository: click **Watch** at the top of this page to follow along.

## Install

Each skill is a plain `SKILL.md` file, the open format for AI skills, so the OS is not tied to one AI. Use it in any AI tool that reads `SKILL.md` skills, such as Codex, ChatGPT, or Claude.

### Any tool that reads SKILL.md files

Every skill is a folder under `skills/` with a `SKILL.md` file inside. Download this repository (the green **Code** button, then **Download ZIP**) and add the skill folders you want to the place your tool loads skills from. Include `skills/rep/customization-onboarding`, the setup skill every other skill relies on. Your tool's own documentation says where skills go.

These steps have not been tested in every tool yet. If you try one, [open an issue](https://github.com/superintelligentsales/superintelligent-sales-os/issues) and say what worked, and the exact steps will be posted here.

### Claude Code (tested)

Claude Code installs the whole OS with two commands. In a Claude Code session, run:

```
/plugin marketplace add superintelligentsales/superintelligent-sales-os
/plugin install superintelligent-sales-os@superintelligent-sales
```

Or run the same steps from your terminal:

```bash
claude plugin marketplace add superintelligentsales/superintelligent-sales-os
claude plugin install superintelligent-sales-os@superintelligent-sales
```

To check that it worked, run `claude plugin details superintelligent-sales-os`. The list should show `Skills (13)`. Steps for the Claude apps (claude.ai, desktop, and Cowork) are being tested and will be posted here.

## Quick start

1. **Set up the OS.** Ask "Set up the OS." The onboarding skill asks about your company, buyers, sales process and team one section at a time, shows you what it will save, and writes your answers to `context/user-context.yaml`. Every other skill reads that file first.
2. **Ask your role's first question.** Managers: "Is my commit real?" Leaders: "Where is my funnel leaking?" Give the skill what you have. If something is missing, it will tell you what and why it matters.
3. **Coach the one thing.** Managers: ask "Diagnose this rep," then "Help me coach this rep." The coaching conversation builds on the diagnosis, and Action tracking keeps the commitment from getting lost.

In Claude Code you can also call a skill by name, for example `/superintelligent-sales-os:task-diagnostic`.

**Keep your company context private.** `context/user-context.yaml` in this repository is a blank template. Run onboarding in your own private copy and never push filled-in company details to a public repository.

## How it's organized

```
skills/       the installable skills, grouped by role (manager, leader, rep) and suite; the setup skill sits under rep/ and serves every role
context/      the template your onboarding answers are saved to
docs/         the methodology behind the skills (TASK, the five-step coaching conversation, the operating rhythm, forecast triangulation)
```

The methodology in `docs/reference/` is free to read and use on its own, with or without the skills.

## Feedback

The most useful thing you can send is a specific miss: what you asked, what the skill said, and what it should have said. [Open an issue](https://github.com/superintelligentsales/superintelligent-sales-os/issues) with that and it goes straight into the next build.

## Want help with your team?

Want this tailored to your team by a human? Dana Consulting runs a short sales diagnostic. Contact us at https://dana-consulting.com/contact.

## License

[MIT](LICENSE). Built by [Dana Consulting](https://dana-consulting.com). [Privacy](PRIVACY.md).
