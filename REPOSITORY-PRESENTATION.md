# GitHub Presentation Review

Audit date: 28 December 2026  
Account reviewed: [@Shivraj098](https://github.com/Shivraj098)

This document accompanies the README refresh branch `docs/professional-readme-refresh`. It records the recommended repository positioning, descriptions, topics, homepage URLs, profile pin order, and follow-up work.

## Recommended profile position

**Full Stack Engineer | Backend Architecture | System Design**

Lead with full-stack product delivery. Use backend architecture, application security, realtime systems, and deterministic domain logic as proof points—not as a reason to present as backend-only.

## Recommended pinned repositories

GitHub pin slots are limited. Recommended order:

1. **[Realtime-Canvas](https://github.com/Shivraj098/Realtime-Canvas)** — strongest engineering differentiator: server ordering, Hybrid Logical Clocks, field-level reconciliation, idempotent persistence, and resumable reconnect.
2. **[Inferrio](https://github.com/Shivraj098/Inferrio)** — complete product narrative with deterministic optimization, schema-validated AI intake, persistence, shareable reports, and explicit operational caveats.
3. **[dealroom](https://github.com/Shivraj098/dealroom)** — broad full-stack product with role-scoped founder/investor workflows, due diligence, persistent messaging, and WebSocket delivery.
4. **[JoinEazy-Task01](https://github.com/Shivraj098/JoinEazy-Task01)** — useful workflow and data-modelling example with course roles, group membership, assignment targeting, and acknowledgement semantics.
5. **[hirepilot](https://github.com/Shivraj098/hirepilot)** — AI-assisted career workflow spanning document ingestion, resume versions, job tracking, deterministic scoring, and Gemini analysis. Promote only after the security and quality gaps below are addressed.
6. **[AuthStack](https://github.com/Shivraj098/AuthStack)** — identity and access workflows: refresh-token lifecycle, OAuth, MFA, role assignment, audit events, and infrastructure-backed rate limiting.

Keep **[RoundQuanta](https://github.com/Shivraj098/RoundQuanta)** and **[task-manager](https://github.com/Shivraj098/task-manager)** as strong secondary projects. RoundQuanta has a stronger visible CI and testing story; TaskFlow is a familiar full-stack collaboration example.

## Repository descriptions and topics

The following are proposed GitHub repository metadata values. They are recommendations; the branch changes in this review update README files only.

| Repository | Recommended description | Topics |
|---|---|---|
| Inferrio | Deterministic LLM workload cost analysis with schema-validated Gemini intake, model routing, caching, batch pricing, and shareable reports. | `llm`, `cost-optimization`, `nextjs`, `typescript`, `supabase`, `gemini`, `vitest` |
| JoinEazy-Task01 | Coursework coordination platform with professor/student roles, group submissions, PostgreSQL, Prisma, and OneDrive-linked assignment acknowledgements. | `full-stack`, `react`, `express`, `postgresql`, `prisma`, `typescript`, `course-management` |
| Realtime-Canvas | Collaborative whiteboard using WebSockets, Hybrid Logical Clock ordering, field-level conflict resolution, idempotent SQLite logs, and resumable sync. | `realtime`, `websockets`, `distributed-systems`, `typescript`, `sqlite`, `collaborative-editing`, `system-design` |
| AuthStack | Full-stack identity and access management with JWT refresh-token rotation, OAuth, TOTP MFA, RBAC, PostgreSQL, Redis, and audit logging. | `authentication`, `authorization`, `oauth2`, `mfa`, `jwt`, `postgresql`, `redis`, `typescript` |
| task-manager | Collaborative project and task management with membership-scoped access, task lifecycle workflows, Prisma/PostgreSQL, and Pusher realtime updates. | `full-stack`, `nextjs`, `typescript`, `postgresql`, `prisma`, `pusher`, `task-management` |
| dealroom | Founder-investor collaboration platform for startup discovery, introduction workflows, private due-diligence rooms, and persistent WebSocket messaging. | `full-stack`, `react`, `nodejs`, `express`, `mongodb`, `websockets`, `startup-platform` |
| RoundQuanta | Transparent system-design workload estimator for traffic, throughput, bandwidth, storage growth, cache impact, and shareable growth scenarios. | `system-design`, `capacity-planning`, `workload-estimation`, `react`, `typescript`, `vite` |
| hirepilot | AI-assisted resume analysis and job application management with PDF/DOCX parsing, versioned resumes, job tracking, ATS-style scoring, and Gemini analysis. | `nextjs`, `typescript`, `resume-analysis`, `job-tracking`, `gemini`, `prisma`, `postgresql` |
| Portfolio | Next.js engineering portfolio with feature-based project showcases, Framer Motion interactions, and Velite-powered MDX technical writing. | `nextjs`, `react`, `typescript`, `portfolio`, `mdx`, `velite`, `framer-motion` |

### Homepage URLs

- Inferrio: https://inferrio.vercel.app
- JoinEazy: https://joineazy-task01.vercel.app
- Realtime-Canvas: no verified public demo URL was present in repository metadata or README.
- AuthStack: https://auth-stack-client.vercel.app (frontend URL; the API endpoint should also be documented clearly).
- TaskFlow: https://task-manager-ten-lac-95.vercel.app
- DealRoom: https://dealroom-rr7h.onrender.com
- RoundQuanta: https://round-quanta.vercel.app
- HirePilot: no verified deployment URL was present in repository metadata.
- Portfolio: no verified deployment URL was present in repository metadata.

These are the URLs recorded in repository metadata or source documentation, not a live uptime guarantee.

## Repository ranking

| Rank | Repository | Assessment | Pin? |
|---:|---|---|---|
| 1 | Realtime-Canvas | Highest technical differentiation. Strong documented consistency, ordering, retry, persistence, reconnect, and shutdown decisions. Strong CI/Docker checks. No public demo URL currently documented. | Yes |
| 2 | Inferrio | Strongest product narrative and decision quality: deterministic engine, AI as a constrained intake interface, schema validation, fallback, anti-abuse accounting, and shareable reports. Third-party production flows still need live verification. | Yes |
| 3 | DealRoom | Broad and coherent full-stack domain workflow; includes authorization, CSRF, MongoDB transactions for sequencing, durable messaging, and realtime catch-up. Root scripts are absent and CI/testing visibility is more limited than the top two. | Yes |
| 4 | JoinEazy | Strong relational domain model with explicit course/group/assignment boundaries, role-based workflows, and group acknowledgement rules. Tests mock persistence, so database integration should be tested separately. | Yes |
| 5 | HirePilot | Broad AI-assisted career product with document parsing, versioned resume records, job tracking, deterministic scoring, and Gemini analysis. The current repository lacks a test/CI script and has security hardening work, so it should not be presented as production-ready. | Yes, after hardening |
| 6 | AuthStack | Valuable security-oriented breadth with explicit identity records, refresh/recovery tokens, OAuth identities, MFA, RBAC, audit logs, PostgreSQL, Redis, and CI services. Security claims should remain carefully qualified. | Yes |
| 7 | RoundQuanta | Smaller scope, but very clear model assumptions, deterministic domain logic, validation, scenario comparisons, unit/component coverage, E2E tests, and CI quality gates. | Secondary |
| 8 | task-manager | Familiar full-stack product with project membership, tasks, authentication, Pusher updates, and Vitest/Playwright tooling. Its README previously overstated quality and deployment readiness; the Prisma schema is relatively simple compared with the top projects. | Secondary |

## Other public repositories

These remain accessible, but should not compete with the main six pinned projects unless they are expanded and documented:

- **Portfolio** — this is a real Next.js portfolio site with feature-based project showcases and Velite/MDX writing. Its panels are illustrative mockups with hard-coded sample metrics, and the GitHub activity area is static; do not present these as live product telemetry. The visible Email Me and Resume buttons currently have no link target or click handler in the inspected components. No live homepage URL, test script, or CI workflow was found.
- **product-engineer-ps** — looks like a problem-statement / take-home challenge repository. Keep it clearly labelled as a challenge context and avoid presenting the evaluator's brief as your own implementation.
- **Namoza-Developer-Assignment** — a multi-task assignment repository. Keep as supporting application evidence, not a core flagship.
- **Ebook-Library** — README says only that it is a basic e-book library; package scripts and description are minimal. Improve or archive.
- **Youtube-Backend**, **Coursera-Backend**, **Second-brain**, **LMS-gateway**, **Basecampy** — currently look like learning exercises or small backend prototypes from visible manifests and structure. Improve tests/docs and give each a distinct purpose, or archive if no longer maintained.
- **Leetcode-Project**, **leetcode-solutions** — keep separate as algorithm-practice history; don't use a flagship pin slot.
- **Password-Generator** — small React practice project; keep unpinned unless it is developed into a documented security-conscious utility.

Do not delete repositories merely to make the profile look cleaner. Archive only projects that are intentionally abandoned and no longer need active updates.

## Audit observations and follow-up work

1. **Profile README:** now leads with Full Stack Engineer, includes the current strongest projects, and avoids the typing animation and unverified experience claims.
2. **Stale profile links:** the old profile README linked `DealRoom` with different capitalization and omitted newer projects. The refreshed version uses the current lowercase repository URL.
3. **New HirePilot review:** the project has meaningful full-stack workflows, but its Prisma client logs the first 50 characters of `PRISMA_ACCELERATE_URL`. Remove this log immediately because the URL may contain credentials. The job import flow fetches a user-provided URL without visible private/reserved-IP, redirect, scheme, or response-size controls; add SSRF protection before exposing it to untrusted users. The AI guard also fails open on database errors. The package has no test script or CI workflow, so add tests around ownership, upload, URL import, AI fallback, and version lifecycle before describing it as hardened.
4. **Portfolio UI truthfulness:** the visible project dashboards use hard-coded example values and the GitHub area is static. The README now calls these illustrations, not live stats. Wire the Email Me and Resume controls to actual destinations before sharing the site.
5. **TaskFlow README:** avoid phrases such as “production-grade architecture” unless supported with measurable operational evidence. A repository config does not prove production reliability.
4. **TaskFlow README:** avoid phrases such as “production-grade architecture” unless supported with measurable operational evidence. A repository config does not prove production reliability.
5. **Demo URLs:** confirm every deployment is accessible and seeded with safe demo data before promoting it. Free-tier services may sleep or be unavailable.
6. **Test evidence:** this was a source/repository audit, not a local execution of all project commands. Do not claim that CI currently passes based on configuration alone. JoinEazy CI on the first README attempts failed only at `format:check` because Prettier flagged the README; install, type-check and lint passed, with tests/build skipped. A simplified list-based README was pushed afterward; the latest CI run then passed install, type-check, lint, formatting, tests, and build.
7. **Repository metadata:** apply the descriptions and topics in the table through GitHub repository settings after review. This integration can commit file contents and create branches, but does not expose a repository-description/topics update action here.
8. **Screenshots:** Realtime Canvas would benefit from a clear UI screenshot or short GIF. Inferrio and JoinEazy already reference screenshot assets in their repositories. Keep visuals current and ensure each image renders from the branch.

## Review branches

Each README and the profile README is on `docs/professional-readme-refresh`. The default branches were not modified.

- https://github.com/Shivraj098/Inferrio/tree/docs/professional-readme-refresh
- https://github.com/Shivraj098/JoinEazy-Task01/tree/docs/professional-readme-refresh
- https://github.com/Shivraj098/Realtime-Canvas/tree/docs/professional-readme-refresh
- https://github.com/Shivraj098/AuthStack/tree/docs/professional-readme-refresh
- https://github.com/Shivraj098/task-manager/tree/docs/professional-readme-refresh
- https://github.com/Shivraj098/dealroom/tree/docs/professional-readme-refresh
- https://github.com/Shivraj098/RoundQuanta/tree/docs/professional-readme-refresh
- https://github.com/Shivraj098/hirepilot/tree/docs/professional-readme-refresh
- https://github.com/Shivraj098/Portfolio/tree/docs/professional-readme-refresh
- https://github.com/Shivraj098/Shivraj098/tree/docs/professional-readme-refresh

## Review boundary

Only README documentation was changed. Application source code, dependencies, CI configuration, deployment configuration, repository metadata, pinned repositories, releases, and default branches were not changed. No test suite was executed as part of this documentation-only pass.
