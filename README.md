# AI Center

A central platform to oversee, control and manage projects with AI agents. This repository holds the project plan and the website design, plus a work log of every session.

## Contents

| Path | What it is |
|------|------------|
| `docs/AI_Center_Project_Plan.pdf` | Full project plan (68 pages): background, theory, analysis and design diagrams, test plan, deployment, planned results, risks, appendices |
| `docs/AI_Center_Logic_Specification.pdf` | Logic specification (14 pages): auto-resume after limits, oversight, model router, credential pools, always-on service with login |
| `website/Main.dc.html` | Website start frame (landing screen), a Design canvas artboard |
| `website/canvas.json` | Canvas index for the start frame (artboard size and layout) |

## Status

Planning stage. Nothing is built yet; the plan defines a 16-week, 5-phase build (Foundation, Visibility, Intelligence, Action and control, Pilot and launch).

## Open questions

1. Who will use it (one person, a team, a company)?
2. What kinds and how many projects?
3. Which tools hold the project data today?
4. Custom build or existing tools plus AI?
5. Which LLM provider and data policy are acceptable?
6. Who builds it, and how many people?
7. Which languages for the interface and reports (English, Thai)?
8. Is the website start frame a public landing page or the screen after sign-in?
9. Which AI providers and models go in the first catalog, and which data may go to which provider?
10. Which accounts or keys exist already, who owns them, and what are the monthly budget caps?
11. How long may a job wait for a limit reset before it should fail and alert?

## Work log

Newest first. Add one entry per work session.

### 2026-12-21 (answers from owner)
- First providers: Gemini, Claude and ChatGPT (OpenAI). Budget caps: set per account, to be decided when each account is added.
- Code lives on GitHub. GitHub stores the code and can run build and deploy steps, but it cannot host the always-on login site, database and workers; a separate server is still needed (open decision).
- Findings: API access is billed separately from chat subscriptions. Claude confirms this (some paid plans include monthly API credits). Gemini has a free API tier whose content may be used to improve Google products, so restricted data must only go to paid tiers.

### 2026-12-21
- Wrote the logic specification (`docs/AI_Center_Logic_Specification.pdf`) covering five requirements: (R1) jobs that resume automatically after a limit, from checkpoints; (R2) a Process board and job timeline for oversight; (R3) a model router that picks the model per task type; (R4) credential pools with several accounts per model; (R5) always-on service behind a login.
- Design decisions: accounts in a pool must be ones the organization owns and the provider's terms allow (admin records a terms check); when capacity runs out the job waits for the reset instead of looking for a workaround. Actions that change data still need approval; a budget cap stops spending.
- Pushed the plan PDF, website start frame and README to this repo (GitHub repo `Center`).
- Next: choose first AI providers and models, list existing accounts and owners, set budget caps, decide where the server runs.

### 2026-12-20
- Created the website start frame: nav, headline, dashboard preview with sample data, approval card, and a three-point control strip. Colors match the PDF (navy `#1B2A41`, teal `#0E7C86`, amber `#F5B942`).
- Set up this repository with a README and work log.
- Next: confirm whether the start frame is the public landing page or the post-sign-in screen; decide on Thai version.

### 2026-12-19
- Drafted the first AI Center plan in chat: vision, core modules, five phases, key principles.
- Built the full project plan PDF (68 pages) in the structure of the reference report, without the university parts: Chapters 1 to 5, references and Appendices A to F.
- Produced the diagrams: use case, data flow (levels 0 to 2), flowcharts, hierarchical task analysis, sequence, state, architecture, deployment, CI/CD and ER, plus two UI wireframes.
- Checked layout page by page and fixed figure and table cross-references.
