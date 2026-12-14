# JobSane

**Job hunting without the noise.**

JobSane pulls job listings from public feeds (NAV and FINN in Norway first),
ranks them against your profile, and helps you write a CV and cover letter
in your own voice. You only make the decisions that need you.

```mermaid
flowchart LR
    F[Job feeds<br/>NAV and FINN] --> T[Triage<br/>rules and scores in code]
    P[Your profile<br/>and writing rules] --> T
    T --> S[Shortlist<br/>you decide]
    S --> W[CV and cover letter<br/>in your own voice]
    P --> W
    W --> R[Reactive Resume<br/>edit and render]
    R --> K[Tracking<br/>status from your inbox]
    A[Your AI assistant via MCP<br/>or built-in agents] -.-> T
    A -.-> W
```

- **JobSane Cloud:** hosted service at jobsane.com. Coming soon.
- **JobSane self-hosted:** run it yourself in one container, with a ready
  database that the job feed streams into. In planning.

Want to follow along? Watch this organization.
