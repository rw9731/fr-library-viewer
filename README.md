# fr-library-viewer

FR Creations' internal viewer for the UGC library.

- Static page (`index.html`), served by GitHub Pages.
- Reads the Supabase project `fr-library` with the public publishable key. No data lives in this repo.
- Access is enforced in the database: only signed-in emails on `viewer_allowlist` can read (see `002_viewer.sql` in the data-infra repo). Everyone else gets nothing back.
- Sign-in: email magic link (Supabase Auth).

## Coach tab (added 2026-12-14; replaces the Coach interviews block on the Creators tab from 2026-12-13)

- A tab next to Creators with one card per UGC coach candidate. The cards come from `coach_candidates`, a copy of the outreach tracker (Google Sheet "FR UGC coach outreach list", tab "UGC coaches"). The sheet stays the master for outreach status; Claude re-syncs the copy.
- Interviewed candidates carry a scorecard square on the card: per area, the interviewer's 1-5 ("You") next to the score read from the call transcript ("T"). "Full card" opens everything: evidence per area with the quote behind each transcript score, red flags, gaps, and the tracker facts and notes.
- "Score interview" opens the after-call form: 1-5 per area, Yes / Maybe / No, the candidate's phone number and a note. It saves through `set_coach_scores` (security definer; allowlisted logins only; inputs checked; every save stamped with who and when). The transcript layer is written by Claude after each interview.
- A collapsed "Compare scorecards" table above the cards lines up all interviews.
- The full card shows the call transcript from `coach_transcripts` (one per interview, loaded when the card opens). The header's Transcript link and each evidence timestamp jump to that moment in it. Table columns are ready for the coming upload workflow (`source`, `uploaded_by`, `processed_at`).
- Decisions (2026-12-14): Trial / Junior trial / Follow up / Pass buttons on each card and in the full card save through `set_coach_decision`; clicking the active one clears it. A decision against the trial rule needs one line on why (the function refuses it otherwise). Every change is logged in `coach_decisions` and shown as history in the full card. The next sheet sync writes Pass → "Pass", Trial and Junior trial → "Trial", Follow up → "Interviewed".
- Blind scoring (2026-12-14): until the interviewer has saved their own scores, the transcript scores, the transcript verdict, the bottom line, red flags and the memo link stay hidden on cards, in the compare table and in the full card. "Show anyway" reveals one candidate in that browser (localStorage `coReveal:<slug>`). The raw transcript stays visible.
- Transcript upload (2026-12-14): "Upload transcript" takes a .txt, .vtt, .srt, .md, .json or .docx file (read in the browser) or pasted text, plus interviewer and call date, and saves through `upload_coach_transcript` with `processed_at` empty. An agent can send one with its key through `submit_coach_transcript`. Claude's hourly intake reads `coach_inbox`, writes the memo and the transcript layer (`coach_intake_save`), and never touches the interviewer's layer or the decision. Cards show "Transcript in · waiting for Claude" until then, and a failed chip after three failed tries.
- Scorecard areas (2026-12-14): "Founder-ready comms" became "Comms with us" (coaches never talk to clients), and "Incentive fit" became "Culture fit" (key `culture_fit`). Scores saved earlier under `incentive_fit` stay in the JSON but are no longer shown.
- Trial rule, computed in the page: Trial = proven volume 4+ and coaching skill 4+ on both layers; Junior trial = coaching skill 4+ and format instinct 4+ on both layers with proven volume 3+. Both need zero red flags.
- Database: migrations `coach_interviews_v1`, `coach_interviews_note_you`, `coach_tab_v1`, `coach_transcripts_v1`, `coach_tab_v2_decisions_inbox`.

### Restore points and rollback

These went live without a staging review, so each previous state is kept on its own branch.

- Sheet statuses Call booked, Hired, Talent pool (2026-12-14): restore point `restore/pre-coach-v3-1-20261214` (commit `85886b6`). Roll back with `git revert 7378da9` and push `main` (touches `index.html` only; tested clean).
- Outreach status buttons (2026-12-15): restore point `restore/pre-coach-v4-0954a2b` (commit `0954a2b`). Roll back with `git revert 2ae4288` and push `main` (touches `index.html` only; tested clean). The database part (migration `coach_tab_v4_outreach_status_hooks`: status columns on `coach_candidates`, `coach_status_log`, `set_coach_status`, `coach_sync_save` with `p_status_done`, `private.coach_hooks` and the transcript trigger) can stay: without the page, nothing calls it, and the hourly sheet sync works with it either way. The buttons only show when `coach_candidates` has `status_pending`.
- Decisions, blind scoring and upload (2026-12-14): restore point `restore/pre-coach-v3-20261214` (commit `fc8d78e`). Roll back with `git revert df817a0` and push `main` (touches `index.html` only; tested clean). Decisions and uploads saved in the meantime stay in the database; the old page simply doesn't show them.
- Transcript in the full card (2026-12-14): restore point `restore/pre-coach-transcript-20261214` (commit `410182c`). Roll back with `git revert 5bedbeb` and push `main` (touches `index.html` only). The table `coach_transcripts` can stay; to remove it: `drop table public.coach_transcripts;`.
- Coach tab (2026-12-14): restore point `restore/pre-coach-tab-20261214` (commit `1dd3dfd`). Roll back with `git revert ccd367d` and push `main`. That commit touches `index.html` only, so the revert is clean; it brings back the block on the Creators tab. Scores saved in the meantime stay in the database.
- Coach interviews block (2026-12-13): restore point `restore/pre-coach-interviews-20261213` (commit `af4fb65`). To remove the block as well, after the tab rollback: `git revert -n 908a0d8`, then `git checkout HEAD -- README.md` (a plain revert stops on a README conflict), commit and push.
- Never reset `main` to a restore branch: other sessions push to `main` too, and a reset would wipe their work.
- The tables can stay; nothing else reads them. To remove the tab's database side: `drop function public.set_coach_scores(text, jsonb, text, text, text); drop table public.coach_candidates; alter table public.coach_interviews drop column phone, drop column scored_by, drop column scored_by_email, drop column scored_at;`. To remove everything: also `drop table public.coach_interviews; drop table public.coach_rubric;`.

## Inspo tab (added 2026-12-14)

- Organic viral videos with no product in them, added by hand by Reina or Felix with a product judgment. FR copies the opening and puts the product in the middle. Kept apart from `ugc` so no-product videos never enter cross_templates, playbooks or outlier stats.
- Tables `organic_refs` (one row per video; `added_by` comes from `viewer_allowlist.name`) and `organic_ref_links` (video to client, and to the client template it created or was added to). Read through the view `organic_refs_view` (adds `app_account`: the account also posts app UGC in our library). Migrations `inspo_v1`, `inspo_v2_ig_via_pgnet`, `inspo_v3_ig_stats_monid`.
- Writes only through RPCs: `inspo_add(url, note, value_prop, links)`, `inspo_link`, `inspo_unlink`, `inspo_update`, `inspo_delete`, `add_prospect_client(name)` (new client row with status `pitch`). A "new template" link creates a `client_templates` row (status backlog, decision pending) with `examples = ['inspo|<id>']`; the note goes to `borrowed` (internal), never to `why`. The title is client-visible once accepted: run the portal leak check before accepting.
- After adding, the page calls Edge Function `inspo-enrich`. TikTok: stats, caption, sound, cover (archived to Storage), auto-captions as transcript plus the first 6 seconds. Instagram: queued for `inspo_tick` (cron `inspo-tick-1m`), which reads the embed page through pg_net (Edge fetches get an empty page) and Monid's free `/free/instagram/reels` for stats; an older reel falls back to one paid `/instagram.post` call. The account's usual views: TikTok via Monid litescrape profile videos ($0.00015 a call), latest 30 posts, no pinned, not the video itself, not under 3 days old.
- Bars are hints only, never gates: TikTok 100K+ likes, 5x the account's usual views.
- Client boards show inspo videos among a template's references (Clients tab and template modal).
- Rollback: `git revert` the commit that added the tab; the tables can stay.
