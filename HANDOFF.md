# JLPT Level Estimator handoff - 2026-11-07

## What this project is and where things live
Adaptive Japanese kanji/vocabulary quiz estimating N5-N1 knowledge and tracking progress.
- Repo: https://github.com/fishfin05/jlpt-estimator (main); Next.js/TypeScript app intended for Vercel.
- src/app/ has quiz, login, dashboard, export and auth/cron routes; src/components/ has quiz UI and charts.
- src/lib/quiz-engine.ts, romaji.ts and proficiency.ts handle adaptive sampling, grading and item knowledge.
- data/ holds dictionaries; scripts/seed-dictionary.mjs and fetch-data.js are data tools; legacy/ is the old prototype.

## Current state
- Package 1.0.0; latest pre-handoff commit b4535e0 (June 7) removes remaining Supabase code after migration.
- Current backend is Neon with custom password/session auth in src/lib/auth-server.ts; DATABASE_URL supplies the connection.
- README still describes Supabase, magic links and a deleted supabase/schema.sql. Those setup instructions are obsolete.
- Git history records guest quizzes, saving after sign-in, navigation guards, progress charts and per-item Kill Lists.
- vercel.json schedules a Monday dictionary refresh. Current deployment, database health and cron success were not checked.
- Working tree was clean before these notes. No app tests/build run for this documentation-only change.

## User preferences and decisions
- Typed meanings/readings, adaptive sampling and progress over time are the documented product goals.
- Preserve guest use and the distinction between trying a quiz and saving it to an account.
- No additional pending user decision found in the shared logbook.

## Gotchas / do-not-touch
- Do not recreate Supabase or rerun old migration/setup steps from README; Git history says migration is complete.
- Protect real accounts, quiz attempts and sessions; do not seed/reset the live database for a check.
- npm test runs test/run-tests.ts, including an optional live database section; inspect it before running against real credentials. Its opening Supabase comments are stale too.
- Keep environment values and account details private; do not run reset-password.mjs during routine verification.
- Vocabulary JLPT levels are inferred from kanji difficulty, not an official published JLPT word list.

## Next steps the user mentioned
- No explicit unfinished user request found in reviewed source/history/logbook.
- Known documentation loose end: README and test-header setup descriptions need reconciling with Neon/custom auth; recorded here without changing them overnight.
