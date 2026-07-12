# AI Recruiting Automation

**An AI powered sourcing system I designed and built to do a night's worth of recruiting research while I sleep.**

I am a senior technical recruiter, not a software engineer. Using AI pair programming, I built a real automation system that finds strong candidates overnight, reads their full professional background the way a recruiter would, and hands me a ranked shortlist with a tailored outreach message by morning. This repository is a case study of how it works. The production code stays private, but the design and the thinking are here.

---

## The problem

Great sourcing is slow. For every role, a recruiter runs searches, opens dozens of profiles one by one, reads each one to judge real fit, and then writes a personal message to the best matches. Done well, that is hours per role, every day. Most of it happens after hours, and most of it is repetitive.

I wanted a system that did the heavy, repetitive part on its own, overnight, and left me the human part: the judgment and the conversation.

## What I built

- **Runs unattended overnight.** A scheduler wakes the machine, runs the full pipeline, and emails me a morning digest. No clicks required.
- **Searches like a specialist, not a keyword matcher.** Each role is broken into must have, preferred, and acceptable adjacent skills, then turned into precise Boolean search strings.
- **Reads the whole profile, not the snippet.** Instead of judging a person on a two line search preview, the system pulls the full profile and evaluates it on real experience, seniority, and recency.
- **Filters honestly.** Weak or off target matches are dropped with a reason. A short honest shortlist beats a long padded one.
- **Writes a first draft of the outreach.** Each strong match comes with a personalized message referencing their actual background, ready for me to review and send myself.
- **Remembers what it has seen.** People already reviewed are not surfaced again, so every morning is fresh.
- **Explains itself.** When a run comes back thin, the report says why (search too narrow, data source degraded, and so on) instead of failing silently.

## How it works

```mermaid
flowchart TD
    A[Scheduler wakes overnight] --> B[Build precise search strings<br/>from the role's skill map]
    B --> C[Web search for matching profiles]
    C --> D[Pull each full profile]
    D --> E[AI reads the full background<br/>scores real fit, drops weak matches]
    E --> F[De-duplicate against<br/>everyone already reviewed]
    F --> G[Draft a personalized message<br/>for each strong match]
    G --> H[Morning email digest:<br/>ranked shortlist + drafts]
    H --> I[I review, decide, and reach out myself]
```

The design principle throughout: **let automation do the searching and reading, keep the judgment and the human contact with me.**

## Tech stack

| Layer | Tools |
| --- | --- |
| Language | Python |
| Interface | Streamlit (an internal dashboard I use daily) |
| AI reasoning | Anthropic Claude API |
| Web data | Apify actors for search and profile collection |
| Storage | SQLite |
| Scheduling | Windows Task Scheduler (overnight and periodic runs) |
| Delivery | Automated email digests |
| Built with | Claude Code as an AI pair programmer |

## What makes this notable

- **Built by a recruiter, from scratch.** I have no formal engineering background. I designed the architecture, made the product decisions, and built it iteratively with AI pair programming, the same way I would want a hiring manager to see a candidate grow into a hard problem.
- **Designed around good judgment, not just automation.** The system is deliberately built to never fake data, never pad a list, and always explain a weak result. Those are recruiting values, encoded in software.
- **It runs in real life, every day.** This is not a tutorial project. It is a working tool that changes how I do my job.

## A note on privacy

The production code and data are intentionally kept private. This system works with real people's information, so no candidate data, contact details, employer or client names, credentials, or data source specifics appear anywhere in this repository. This case study describes the architecture and approach only.

## About me

I am a senior technical recruiter who fell in love with building. I care about honest sourcing, respectful candidate experiences, and using AI to remove the busywork so recruiting can be more human, not less.

- **LinkedIn:** https://linkedin.com/in/olga-kuzmenko-5780426
- **Email:** ljolkarecruiter@gmail.com

---

*This repository is a portfolio case study. The system described here is a personal automation project.*
