# fr-library-viewer

FR Creations' internal viewer for the UGC library.

- Static page (`index.html`), served by GitHub Pages.
- Reads the Supabase project `fr-library` with the public publishable key. No data lives in this repo.
- Access is enforced in the database: only signed-in emails on `viewer_allowlist` can read (see `002_viewer.sql` in the data-infra repo). Everyone else gets nothing back.
- Sign-in: email magic link (Supabase Auth).

## Creators tab: Coach interviews (added 2026-12-13)

- A block on top of the Creators tab with one row per UGC coach interview: the interviewer's 1-5 scores ("You") and the scores read from the call transcript ("T") side by side for the eight scorecard areas, with the quote behind each transcript score one click away.
- Reads `coach_interviews` and `coach_rubric` (migrations `coach_interviews_v1`, `coach_interviews_note_you`). Read-only in the viewer; rows are written after each interview. If either table is missing or empty, the block does not render and the rest of the tab is unchanged.
- Trial rule, computed in the page: Trial = proven volume 4+ and coaching skill 4+ on both layers; Junior trial = coaching skill 4+ and format instinct 4+ on both layers with proven volume 3+. Both need zero red flags.

### Restore point and rollback

This went live without a staging review, so the previous state is tagged.

- Restore point: tag `pre-coach-interviews-20261213` (commit `af4fb65`), the page as it was before the block.
- Roll back the page: `git revert` the commit titled "Creators: add Coach interviews block (coach_interviews / coach_rubric)" and push `main`. One commit added the block, so one revert removes it.
- The two tables can stay; nothing else reads them. To remove them as well: `drop table public.coach_interviews; drop table public.coach_rubric;`
