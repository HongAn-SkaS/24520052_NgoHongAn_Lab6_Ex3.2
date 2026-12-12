# Exercise 3.2: Job-Winning Web Developer Skills in 2026

## 1. What AI has commoditized

Basic CRUD boilerplate, untyped JavaScript endpoints, simple CSS clones and plain `useEffect` data fetching are now generated in seconds, so producing them no longer distinguishes a candidate.

**Market signal.** A Stanford Digital Economy Lab working paper (Brynjolfsson, Chandar and Chen, August 2025) found a 13% relative employment decline for workers aged 22–25 in the most AI-exposed occupations, and about a 20% fall for young software developers between late 2022 and July 2025. It measures employment from payroll data, not hiring, and the authors note the findings are early. The decline is concentrated where AI automates work, while jobs where AI augments workers did not show the same drop.

**The verification gap.** In the Stack Overflow 2025 survey, 66% of developers named "almost right, but not quite" AI solutions as a top frustration. In the 2026 survey, 48.0% said they trust AI output when they can easily verify it. The value therefore shifts from producing code to proving that code is correct.

*Limits of this evidence:* both sources are surveys or observational studies; they show association, not causation.

## 2. Six differentiators mapped to my own work

| # | Differentiator | Why it matters | Proof in my repositories | Status |
|---|----------------|----------------|--------------------------|--------|
| 1 | Strict typing and runtime schemas | AI code compiles but fails at runtime boundaries | Group A: `tsconfig` strict mode and `src/schemas/*.ts` (Zod for credentials, posts, uploads). Group B: Zod validation in `src/config/env.ts`, `src/routes/sign.ts`, `src/routes/posts.ts` | Strong |
| 2 | Modern component architecture | Effects, keys and cleanup are where generated React code breaks | Group A: `useAuth` with a single `onAuthStateChanged` subscription, `useSocialFeed` with dedupe and full Pusher cleanup, stable `key={post._id}` | Partial: no Next.js or server/client component boundaries yet |
| 3 | Robust backend and security | Generated backends tend to ship insecure defaults | Group B: Firebase bearer-token middleware (`8c4fa22`), presigned upload with Content-Type bound to the signature (`9f18ce6`), magic-byte validation and Multer 2.5.0 (`4b135ef`), ownership check on `mediaUrl` (`fd3b92d`) | Strong for API security; gaps: PostgreSQL, OAuth 2.1, CSRF/XSS review |
| 4 | CI/CD and observability | Automated gates are the antidote to unverified AI changes | Group B: 39 Vitest tests across auth, signing, avatar and posts. Group C: CI gates (pending Group C) | Partial: no Playwright E2E or Sentry yet |
| 5 | AI verification discipline | The core skill the market now rewards | Group A and B `AI_AUDIT.md`: for example, a failing test proved that the reference presign code did not sign Content-Type (`expected 'host' to contain 'content-type'`), then the fix turned it green | Strong |
| 6 | MCP tooling and accessibility | Custom agents and WCAG compliance are scarce skills | Group A: native `<dialog>`, `useId` labels, `aria-invalid` and `role="alert"` on form errors. Group C: custom MCP server (pending Group C) | Partial: no automated WCAG audit yet |

## 3. Gap analysis and 30-day plan

Gaps taken from the Status column above:

1. **Relational database skills.** My projects use MongoDB; the market data in the course slides emphasizes PostgreSQL.
2. **End-to-end testing and observability.** Unit and integration tests exist, but no Playwright flows or error tracing.
3. **Framework architecture.** No Next.js project with explicit server/client component boundaries.
4. **Automated accessibility auditing.** Manual a11y practices are in place; no axe or Lighthouse gate.

| Week | Goal | Deliverable I can show |
|------|------|------------------------|
| 1 | PostgreSQL basics | Re-implement the posts model with a migration and a typed query layer |
| 2 | Playwright E2E | One test for sign-in → upload → post, running in CI |
| 3 | Observability + a11y gate | Sentry or OpenTelemetry on the API; axe or Lighthouse check in CI |
| 4 | Next.js boundaries | Small app separating server and client components, with Zod at the boundary |

## 4. Interview defense cheat-sheet (60-second lines)

1. **Typing and schemas:** "Types disappear at runtime, so I parse every boundary with Zod; for example `signRequestSchema` rejects a 5MB+1 file before any URL is signed."
2. **Components:** "My auth hook subscribes once with an empty dependency array and returns the unsubscribe function, so typing never re-subscribes."
3. **Security:** "The upload key comes from the verified uid, the URL expires in 120 seconds, and Content-Type is part of the signature."
4. **Verification:** "39 tests, including malformed tokens, disguised executables and path-traversal URLs, run before anything is merged."
5. **AI discipline:** "I wrote a test first, watched it fail on the reference code, then fixed it, and logged that in AI_AUDIT.md."
6. **Accessibility:** "Dialogs use the native element, inputs have programmatic labels, and errors are announced with `role="alert"`."

## 5. Sources and fact-check of the course slide

| Slide claim | What I found | Source |
|-------------|--------------|--------|
| 69.3% encounter plausible but incorrect AI code (Stack Overflow 2026) | Not confirmed as stated. The 2026 data table lists 69.3% for "generating code in a familiar area", which reads as usage. The related "almost right" frustration was 66% in the 2025 survey. | https://survey.stackoverflow.co/2026/ai/data ; https://the-decoder.com/developers-rely-on-ai-tools-more-than-ever-but-trust-is-slipping/ |
| −19% entry-level hiring, Stanford, August 2026 | The paper is from August 2025. Reported figures: 13% relative employment decline (ages 22–25, most AI-exposed jobs) and about 20% for young software developers since late 2022. It measures employment, not hiring. | https://www.cbsnews.com/news/ai-artificial-intelligence-jobs-workers ; https://www.fortune.com/2025/08/26/stanford-ai-entry-level-jobs-gen-z-erik-brynjolfsson |
| 48% of tech leads trust AI PRs only with automated tests | The 2026 survey reports 48.0% who "trust it when I can easily verify the output", across respondents in general, not tech leads or PRs. | https://survey.stackoverflow.co/2026/ai/data |
| Zod 78%, Vite 92% satisfaction, PostgreSQL 57.9%, TypeScript #1 on Octoverse, DORA "Instability Tax" | Not independently verified; cited per Lab 6 slide. | Lab 6 slide 16 |