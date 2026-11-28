# First-Contact Language Builder

A two-seat tool for discovering what expressions mean when two people share no common language. Each person records evidence, holds multiple competing interpretations open, designs experiments to discriminate between them, and locks answers independently before seeing the other person's response. A meaning reaches *session-verified* only when the session's own checks pass — not when someone accepts a suggestion.

This repository is an independent development copy for future hackathon work. The original Global AI Builder's Challenge submission is at [sharmao07/first-contact-language-builder](https://github.com/sharmao07/first-contact-language-builder). That repository's Vercel deployment is not connected here.

**Live demo (original submission):** [first-contact-language-builder.vercel.app](https://first-contact-language-builder.vercel.app) — runs in demo mode, no model inspects uploaded files.

---

## Screenshots

Landing page and session workspace:

![Landing page showing the hero and protocol overview](docs/screenshots/01-landing.png)

Competing hypotheses screen — Seat A's view before the other participant has locked:

![Discovery workspace showing three competing meaning hypotheses in the unverified state](docs/screenshots/03-discovery-hypotheses.png)

Blinded experiment responses (each seat's answer is hidden until both lock):

![Experiment screen showing blinded response state before reveal](docs/screenshots/04-experiments-blinded.png)

After both seats lock — responses revealed:

![Experiment screen after reveal, showing both participants' locked responses](docs/screenshots/05-experiments-revealed.png)

---

## How it works

One person opens the app and chooses *Start a session*. The app returns a code like `TREE-4821`. The other person goes to the same URL, enters the code, and joins as Seat A or B. Each seat gets a recovery key stored in that browser. If the browser closes, the recovery key reopens the same seat; the code alone does not.

**Recording evidence.** Either seat records what they want to explore: a camera photo, a file upload, a drawing, a microphone recording, an audio file, a live demonstration description, a short video, or a written note. The session stores the file. Media is served only to participants in that session.

**Hypotheses.** After evidence is recorded, the AI assistant (see below) or either participant proposes readings. The app keeps all of them open — "the container", "the liquid inside", "the act of drinking" — without deciding between them. Accepting a reading marks it *tentative*, not verified.

**Designing experiments.** Either seat creates a check that names what each outcome would mean. The app offers five experiment types: visual discrimination, context testing, reverse demonstration, contrast testing, and repeated trials. Each experiment targets a specific hypothesis.

**Blinded locking.** Both participants answer the experiment independently. Each seat's response is hidden from the other until both have locked. The app enforces this at the API level — a response from Seat A is not returned to Seat B before Seat B locks. After both lock, the responses are revealed together.

**Session verification.** A concept reaches *session-verified* when:

- two participants both responded,
- two distinct stimuli were used,
- two different experiment methods were used,
- there were no disagreements, and
- at least 75% of responses matched.

One person's matches alone — or checks using a single stimulus or a single method — do not meet this threshold. Verification is scoped to the session. It is the session's own record, not a linguistic claim that the meaning is true in general. A verified entry can be reopened.

**Vocabulary.** Verified entries appear on the shared vocabulary board. Tentative entries are labeled as such. The board can be searched, filtered, and exported as JSON, CSV, or Markdown.

**Expression trials and practice.** Once a session has verified entries, the app can build expression trials that combine known concepts, noting grammar-related hypotheses as tentative. Practice activities ask participants to interpret a gesture using only entries that session has actually verified. The app does not watch the response — it asks for a self-report.

---

## AI functionality

**Demo mode (default).** When `AI_PROVIDER` is `demo` (or not set), the assistant generates readings from the written description, the evidence type, and the action label. It does not receive file bytes. The session workspace says explicitly that the file was not analyzed. This is what the production deployment at the original submission URL uses.

**Live mode (optional).** Setting `AI_PROVIDER=openai` and `OPENAI_API_KEY` switches to an OpenAI-compatible endpoint. The key stays server-side and is never sent to the browser.

A file is sent to the model only when:

1. the participant explicitly checks the per-item consent checkbox,
2. the file is an image (JPEG, PNG, GIF, or WebP under 4 MB), or audio (wav or mp3) when `OPENAI_AUDIO_MODEL` is also set, and
3. the AI is planning an experiment — not just describing a hypothesis.

Browser recordings are typically webm. Unless someone uploads a wav or mp3 file separately, audio stays stored without being sent. Full video files are not sent. A participant can capture one frame from a video and submit that as a still.

If the provider returns an error, times out, or returns an unexpected response shape, the app reports the failure. It does not fall back to a simulated analysis.

**What AI cannot do.** The assistant can propose readings and suggest a follow-up check. It cannot accept a hypothesis on behalf of a participant, mark a concept session-verified, or override the blinded-lock rule. Session verification requires the two-participant, two-stimulus, two-method check to pass in the actual session data.

The production deployment used demo mode throughout the submission period. No live provider results are cited in the submission.

---

## Technology stack

| Layer | Choice |
| --- | --- |
| Framework | Next.js 14 App Router |
| Language | TypeScript |
| Styling | Tailwind CSS v4, custom design system in `app/globals.css` |
| Components | Lucide icons, Framer Motion, shadcn-style button primitives |
| Data | Prisma ORM — SQLite locally, PostgreSQL in production |
| Graph layout | d3-force |
| Validation | Zod |
| Testing | Vitest |
| Storage (production) | Supabase private storage bucket |
| Hosting (production) | Vercel |

---

## Architecture

```
app/                  Next.js pages and API route handlers
├── api/sessions/     session lifecycle, evidence, hypotheses, experiments, vocab
├── api/media/        signed media delivery
├── api/health/       database, storage, and signing checks
└── api/research/     session export

components/           React components
├── session/          workspace shell, navigation, blinded reveal
├── vocabulary/       board, cards, filters
├── landing/          hero, walkthrough, specimen card
└── ui/               shared primitives

lib/
├── ai/               provider interface — demo and OpenAI-compatible
├── domain/           session rules, evidence, checks, verification
├── verification/     session-verified rule and experiment prompts
├── experiments/      experiment types, state machine, outcome checking
├── community/        guided community access scenarios
├── learning/         practice activity generation
├── storage/          local vs Supabase upload paths
├── security/         rate limiting
└── media/            signed URL generation

prisma/
├── schema.prisma     SQLite schema (development)
├── schema.postgresql.prisma  PostgreSQL schema (production)
├── seed.ts           creates the SHORE-1001 illustrative sample
└── migrations/       PostgreSQL migration history

tests/                Vitest unit tests
scripts/              smoke test, env validation, migration, copy scripts
data/                 local SQLite database and uploads (gitignored)
```

**Request path.** A page or component calls a route handler in `app/api`. The handler validates input with Zod and calls `lib/domain`. Domain functions are the only writers of session data. Queries are always scoped by session ID. The session's participant token is validated before any write.

**Presence.** The session view polls `/api/sessions/[code]/sync` about every 2.5 seconds on Vercel (function time limits prevent holding a stream open). On a local Node server, the same endpoint can serve server-sent events, closing after 45 seconds.

**Media.** Uploads go to `data/uploads/<sessionId>/` locally, or a private Supabase bucket in production. `GET /api/media/[id]` requires either a server-signed URL (`?exp=...&sig=...`) or a matching `x-participant-token` header. SVG uploads from participants are rejected. Media responses include a `Content-Security-Policy: sandbox` header.

---

## Local installation

**Requirements:** Node 20+, npm.

```bash
git clone https://github.com/sharmao07/first-contact-language-builder-hackathons.git
cd first-contact-language-builder-hackathons
npm install
```

Copy the environment file:

```bash
cp .env.example .env
```

The defaults in `.env.example` work for local development. `DATABASE_URL` points to `data/first-contact.db` relative to the `prisma/` directory. You do not need any cloud credentials to run locally.

Set up the database and seed the illustrative sample session:

```bash
npm run db:setup
```

This runs `prisma generate`, `prisma db push` (creates `data/first-contact.db`), and `tsx prisma/seed.ts` (seeds `SHORE-1001`). The sample session includes water/container/drinking evidence splits, a rejected river reading, a disputed movement gesture, verified and unresolved entries, completed checks, practice activities, an expression trial, and research notes. It is labeled as sample data throughout the app.

Start the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). The `/demo` page shows how to open and reset the sample session.

**Other useful commands:**

```bash
npm test           # run Vitest unit tests
npm run typecheck  # tsc --noEmit
npm run lint       # ESLint
npm run build      # production build (runs prepare-prisma.mjs first)
npm run smoke      # HTTP smoke test against a running server
```

`npm run smoke` creates a fresh session, joins a second seat, uploads an image, checks that the hypothesis stays unverified, runs two checks, builds practice and an expression trial, exports Markdown, verifies the other session cannot read the media file, and deletes the session. It needs the dev server or a build running on port 3000.

**Schema changes (local only):**

```bash
npm run db:push    # apply schema.prisma changes to the local SQLite file
npm run db:seed    # re-seed SHORE-1001 (overwrites, do not run after a data copy)
```

---

## Environment variables

Variables for local development:

| Variable | Default | Notes |
| --- | --- | --- |
| `DATABASE_URL` | `file:../data/first-contact.db` | SQLite path relative to `prisma/` |
| `AI_PROVIDER` | `demo` | `demo` or `openai` |
| `OPENAI_API_KEY` | empty | Server-only. Empty keeps demo mode. |
| `OPENAI_BASE_URL` | `https://api.openai.com/v1` | Any OpenAI-compatible endpoint |
| `OPENAI_MODEL` | `gpt-4o-mini` | Chat model name |
| `OPENAI_AUDIO_MODEL` | empty | Optional. Audio stays stored unless set. |
| `AI_TIMEOUT_MS` | `25000` | Provider timeout in milliseconds |
| `MAX_IMAGE_BYTES` | `8000000` | Image and drawing upload limit |
| `MAX_AUDIO_BYTES` | `10000000` | Audio upload limit |
| `MAX_VIDEO_BYTES` | `25000000` | Video upload limit |

Variables only needed for hosted deployments (Vercel + Supabase):

| Variable | Notes |
| --- | --- |
| `DIRECT_URL` | Supabase direct connection (port 5432). Prisma migrate uses this, not the pooler. |
| `STORAGE_PROVIDER` | `local` or `supabase` |
| `SUPABASE_URL` | Project URL. Server-only. |
| `SUPABASE_SERVICE_ROLE_KEY` | Server-only. Never put in a `NEXT_PUBLIC_` variable. |
| `SUPABASE_STORAGE_BUCKET` | Name of a private bucket. A public bucket fails the health check. |
| `MEDIA_SIGNING_SECRET` | At least 16 characters. Required for production signed URLs. |
| `MEDIA_URL_TTL_SECONDS` | Link expiry in seconds. Default 900 (15 minutes). |
| `RATE_LIMIT_STORE` | `auto` uses the PostgreSQL `RateLimitBucket` table. |
| `OPERATOR_SECRET` | Server-only. Used to open and reset the sample session. |

`npm run env:check` validates the configuration without printing values.

---

## Security and privacy

**Session isolation.** Every read and write in `lib/domain` is scoped by session ID and validated against the participant's token. A session code alone does not grant write access to a seat that is already taken.

**Participant credentials.** Each seat gets a random token stored in browser local storage. The server hashes the token into `AccessCredential`. If the token is lost, that seat cannot be reclaimed. Recovery from a different device is not possible.

**Media access.** Files are served only through signed URLs or a matching participant token. A bare session code is not enough. URLs expire (default 15 minutes). The signing secret stays server-side.

**Rate limiting.** API endpoints use `lib/security/rate-limit.ts`. Locally this is in-memory. In production it uses the `RateLimitBucket` table in PostgreSQL, so limits apply across function instances.

**Blinded responses.** The API does not return Seat B's locked response to Seat A until Seat A has also locked. This is enforced in `lib/experiments/privacy.ts`, not by a UI flag.

**Consent.** Sending a file to a live AI provider requires the participant to check a per-item consent checkbox. The app does not send anything to the provider without it. The checkbox is per-evidence-item, not a global setting.

**RLS and Data API.** The production Supabase project has row-level security enabled on all public tables and the Supabase Data API disabled. The application connects through Prisma using the database URL directly.

---

## Current limitations

**Demo AI.** The hosted deployment and the default local setup use a simulated hypothesis generator. It reads the written description and evidence type. It does not inspect the image, drawing, or audio. The workspace makes this explicit. No live-provider results are included in the submission.

**No completed participant study.** `SHORE-1001` is sample data built for the demo. No real users have been tested. The app has not been evaluated with people who truly share no common language.

**Session-scoped verification.** A concept marked session-verified is only verified within that session. It is not a claim about the word or gesture in general, and it does not transfer across sessions.

**Two seats only.** Sessions support exactly two participants. There is no observer role.

**Polling on Vercel.** Server-sent events work on a local Node server. On Vercel, the session view falls back to polling every 2.5 seconds. A quiet seat appears quiet after about 12 seconds without a heartbeat.

**No encryption at rest.** The SQLite database and local upload files are not encrypted. Session data on Supabase is protected by RLS and storage access controls, but Supabase itself manages encryption at rest.

**No account system.** There are no user accounts. Access to a seat requires either the participant token in that browser's local storage, or the original recovery key.

---

## Repository structure

```
.
├── app/              Next.js App Router pages and route handlers
├── components/       React components
├── lib/              domain logic, AI interface, storage, security
├── prisma/           schema, migrations, seed script
├── tests/            Vitest unit tests
├── scripts/          smoke test, env validation, DB migration and copy
├── docs/screenshots/ project screenshots
├── types/            ambient type declarations
├── public/           (only the favicon; Next.js default SVGs removed)
├── .env.example      environment variable template
├── vitest.config.ts
├── tsconfig.json
└── vercel.json
```

---

## Contributing

This repository is for future hackathon development, forked from the original submission. To work on it:

```bash
git clone https://github.com/sharmao07/first-contact-language-builder-hackathons.git
cd first-contact-language-builder-hackathons
npm install
cp .env.example .env
npm run db:setup
npm run dev
```

Run `npm test && npm run typecheck && npm run lint` before committing. The smoke test (`npm run smoke`) needs the dev server running.

Do not connect this repository to the original submission's Vercel project or Supabase database. Use separate cloud resources for any hosted preview environments.

---

## What the record is for

An image can support more than one meaning. Pointing does not settle a word. A gesture can mean different things in different communities. Similar sounds are not similar meanings. Agreement is stored with the situation it came from. Checks should use different examples. A model confidence number is an estimate. The record can hold a disagreement, and the people in the session can reject what the software suggested.
