# JobSane

> **Stay sane in the job hunt.**
> An open-source stack that filters the noise, drafts the paperwork,
> and leaves you only the decisions worth making.

## The stack

```
NAV / FINN ──► JobData ──► JobPipe ──► JobDesk ──► JobSane ──► Reactive Resume
              (substrate)  (triage)   (desk)     (authoring)   (rendering)
```

| Repo | Role | License |
|---|---|---|
| [**JobData**](https://github.com/jobsane/JobData) | Supabase schema + intake edge functions | MIT |
| [**JobPipe**](https://github.com/jobsane/JobPipe) | Triage pipeline — embedding cull, LLM scoring, per-user calibration | MIT |
| [**JobDesk**](https://github.com/jobsane/JobDesk) | Next.js dashboard — only the decisions that need you | MIT |
| [**JobSane**](https://github.com/jobsane/JobSane) | CrewAI authoring crew — CV patches + cover letters via Reactive Resume MCP | MIT |
| [**JobpipeData**](https://github.com/jobsane/JobpipeData) | Specs, contracts, roadmap | MIT |

## Quick start

The whole stack runs on your laptop. You need: Docker, a Supabase
project (free tier works), a [Reactive Resume](https://github.com/AmruthPillai/Reactive-Resume)
instance, and an OpenAI or Anthropic API key.

Start with [JobData/OSS_STACK.md](https://github.com/jobsane/JobData/blob/main/OSS_STACK.md)
for the full setup.

## Designed for

- **One tinkerer at a time** — single-user setup, runs locally
- **Norwegian job feeds first** (NAV + FINN), pluggable for other markets
- **Hosting-agnostic** — Docker everywhere, no vendor lock-in
- **BYOK** — bring your own LLM key

## License

All five repos MIT. Build whatever you want on top.
