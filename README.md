# fr-library-viewer

FR Creations' internal viewer for the UGC library.

- Static page (`index.html`), served by GitHub Pages.
- Reads the Supabase project `fr-library` with the public publishable key. No data lives in this repo.
- Access is enforced in the database: only signed-in emails on `viewer_allowlist` can read (see `002_viewer.sql` in the data-infra repo). Everyone else gets nothing back.
- Sign-in: email magic link (Supabase Auth).
