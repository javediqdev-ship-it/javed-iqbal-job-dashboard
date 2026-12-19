# DASHBOARD — repo, live site, sync/deploy mechanics, traps

## Surfaces (always name which one a count came from)

1. **Repo / live dashboard** — GitHub repo
   `javediqdev-ship-it/javed-iqbal-job-dashboard` (public), local clone
   `~/workspace/javed-job-search/github-push/dashboard/`, single `index.html`
   (~4.7 MB). Live: https://javed-iqbal-job-dashboard.vercel.app/
   Vercel account `javediqdev-7573`. Last sync/deploy 18 Dec 2026 evening:
   commit `afe3ec2` "Add direct PDF CV link on every job page" (before it
   `100cac4` Kobie/Mochi/Team Velocity/Sana sync), deployment READY, live
   check 200, reported counts **11 New / 137 Applied / 121 Rejected / 269
   total**. #353 CGS Nexus and Rippling #282 rejection are NOT yet in
   repo/live (added 19 Dec to artifact/seen-jobs only).
2. **Artifact dashboard** — slug `javed-iqbal-job-dashboard`, export
   `workspace/your_files/javed-iqbal-job-dashboard/javed-iqbal-job-dashboard.html`.
   DIVERGES from repo/live: contains 73 jobs deleted from repo/live on 10 Dec
   (Javed: KEEP deletion, 11 Dec — never restore), plus ~45 further artifact
   jobs absent from repo (flagged 17 Dec). 18 Dec evening: artifact 339 total
   (18 New / 132 Applied / 189 Rejected), #349/#350 absent from artifact then.
   19 Dec sweep: dashboard array 340 entries vs job numbers to #353.
   Fuller artifact→repo reconciliation still pending.
3. **Portfolio** — repo `javediqdev-ship-it/javed-iqbal-portfolio`, live
   https://javed-iqbal-portfolio.vercel.app/ (password protected; value
   omitted here, ask Javed).

This is Javed's dashboard. It is NOT Marshal's Upastra team dashboard
(dashboard.jehanzaib007.com), which has a permanent read-only rule.

## Repo contents

`index.html` (dashboard), `cv-pdfs/` (180 PDFs: numbered CV_275–CV_353 range
copies, named `javed-iqbal-cv-<company>.pdf`, Master CV), `cv/` (tailored CVs),
`skills/`, `seen-jobs.md`, `sources.md`, `job-descriptions/`,
`job-search-history.md`, `cv-master.md`, `cv-instructions.md`, `assets/`,
`interview-prep/`, `training.html`, `AI-WORK-RULES.md`, `README.md`,
`master-prompt-for-other-ai.md`, `prompt-apply-206-211.md`, `scripts/`,
and now `handover/` (this package).

Note: repo copies of seen-jobs/job-descriptions lag the working copies in
`~/workspace/javed-job-search/`; copy fresh files in on every sync. Repo
JOB_DETAILS lacks many #265–309 entries (pre-existing gap).

## CV PDF direct links (added 18 Dec 2026, commit afe3ec2)

- Every job detail page shows **Open PDF CV** / **Download PDF CV** buttons.
- Mechanism: `CV_PDF_LINKS` map in index.html, company → raw GitHub URL
  `https://raw.githubusercontent.com/javediqdev-ship-it/javed-iqbal-job-dashboard/main/cv-pdfs/<file>.pdf`;
  123 companies mapped to tailored CVs; all others fall back to
  `MASTER_CV_PDF` (cv-pdfs/Javed_Iqbal_Master_CV.pdf). `buildRecord` sets
  `cvPdf`/`cvPdfTailored`; rendered in both "Which CV to use" (applied case)
  and "CV link for this job" panels.
- CV_348 (AgileEngine) and CV_349 (Gilect) were built 18 Dec evening and are
  in cv-pdfs. CV_353 exists in goal files; copy it into cv-pdfs and add the
  CGS Nexus mapping on the next sync.
- When adding a job: build tailored CV → copy PDF to `cv-pdfs/` → add
  CV_PDF_LINKS entry → sync. Verify the raw URL returns 200 after push.

## Sync / deploy mechanics (follow exactly)

1. Read `AI-WORK-RULES.md` (repo root) first: one AI at a time; check
   `.ai-lock.json` on main before editing index.html or deploying; if a lock
   <2h old exists, STOP and do prep work only. Create the lock (own commit)
   before editing; delete it (own commit) after push + deploy + live verify.
   Always pull latest main first; never push index.html from a stale copy;
   never force-push. Never delete the Interview Training section
   (`view-training`, sidebar/mobile training buttons, TITLES entry) or
   training.html / skills/interview-trainer.md / interview-prep/.
2. Status sync pattern in index.html: add new job rows at the top of
   `DATA.jobs`; add a one-time localStorage sync block
   `ji_sync_YYYY_MM_DD*_repo` forcing applied/rejected keys; add
   `DEFAULT_APPLIED` / `DEFAULT_REJECTED` entries; copy updated seen-jobs.md
   and job-description records; commit; push with a transient PAT from secure
   entry (never stored/committed/repeated).
3. Deploy repo file ONLY: `SITE=javed-iqbal-job-dashboard VERCEL_TOKEN=<transient> python3 ~/workspace/javed-job-search/deploy_repo_dashboard.py`
   Vercel is NOT Git-linked — a GitHub push alone does not deploy.
   NEVER use `deploy_javed_vercel.py` (artifact export) for the live site:
   it restores the 73 deleted jobs.
4. Verify live: https://javed-iqbal-job-dashboard.vercel.app/ returns 200 and
   is byte-identical to repo index.html; new content present AND the other
   AI's latest changes still present. Report counts from the live surface.
5. Backup every round: `python3 ~/workspace/javed-job-search/backup_round.py <label>`
   (backups in `~/workspace/javed-job-search/backups/`).
6. Never run two artifact edits concurrently; if busy, send input to the
   running edit. The artifact builder may refuse a status change without a
   confirmation quote — provide Javed's quote.

Recent commits: `dc036a1` jobs 310–326; `687448b` sync 327–344 (17 Dec);
`e9f53e3` Cambium/Compass/PerfectServe/ResMed/Mochi (18 Dec); `9929929`
AgileEngine/Gilect/Hostinger (18 Dec); `100cac4` Kobie/Mochi/Team Velocity/
Sana (18 Dec evening); `afe3ec2` direct PDF CV links (18 Dec evening).

## Data model / traps

- `DATA` = jobs / applied / responses / interviews / cvs.
  `DEFAULT_APPLIED` / `DEFAULT_REJECTED` / `DEFAULT_SELF_APPLY` keyed by
  job key (`dk` or company). Duplicate `dk`: last wins (Jobot trap).
  Never serialize a null sync block.
- Key traps: DHI, Better-Pros, Pavago Designer, Aretum Senior, Amplifirm,
  Rippling Docs vs Time — read the exact row before changing status.
- Category filter (fixed 16 Dec): dynamic from data with counts; Customer
  Support is its own category.
- Password lock: page-side SHA-256 hash, casual deterrent only; exact match,
  no trim/case folding; sessionStorage, fresh tab re-locks. Dashboard and
  portfolio share the same password hash — do not reveal the value.
- Known record discrepancies: Strategic Association #201 stale; Amplifirm
  JOB_DETAILS note; Arizent record location; Modern/Silna/Concentrix
  score/pay hunt-vs-CV; Data Group #269 Applied status wrong (pending
  decision); Henry Schein ZIP 76021 entered; Group O relocate/drug Yes;
  Compass call-center years 3; AgileEngine CV_331 attached; TalkNMore
  England/UK fill not submitted; DVS correct job 1915397 vs Florida 1915489;
  Incsub #62 / Genius #280 / Rippling #282 rejections not yet dashboard-synced;
  Cordance blocker wording vs confirmed virtual training.
- seen-jobs.md has stale Meyers/Pavago lines and an incomplete outcomes
  narrative; update it for 18–19 Dec outcomes if not done.

## CV workflow / files

- Goal CV folders: `workspace/goals/javed-iqbal-remote-wordpress-job-search/files/`
  (numbered PDFs at top level; named subfolders `javed-iqbal-cv-<company>/`
  with docx + pdf). Repo copies: `cv/tailored/` and `cv-pdfs/`.
- Build: copy a recent same-lane docx, replace title/summary/competencies/
  bullets for the job, set core properties, LibreOffice → PDF, pdfinfo check
  (2 pages, US Letter), banned-skills check, MD5 fresh-copy check.
- Master CV artifact `javed-iqbal-master-cv`; repo cv-master.md is newest text.
- Drafts/scripts (cover letters, Pavago/Louder/Negativ intro scripts, Granum,
  Figma AI answer, Modern answers, Handshake narratives, follow-ups) live in
  chat/files — read originals back before reusing wording.

## Credentials for this system

GitHub PAT and Vercel token: supplied by Javed through secure entry only,
transient env vars, never stored in files/memory/commits/chat. This handover
package intentionally contains no token or password values, and it was NOT
pushed or deployed by its author — the next AI pushes it after secure entry,
following the lock rules above.
