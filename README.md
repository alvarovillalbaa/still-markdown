# Still

<!-- project-family:start -->
> **Project family:** [Web & Creative Apps](https://github.com/alvarovillalbaa#web-and-creative-apps) · **Area:** Writing
<!-- project-family:end -->

**Write on a quiet page. Keep the Markdown.**

[Open Still](https://still-markdown.vercel.app/) · [Watch the 30-second walkthrough](docs/launch/demo.mp4) · [Five ways to write](docs/launch/use-cases.md) · [Contribute](CONTRIBUTING.md)

[![Still offline demo showing the same travel journal as Markdown source and a typeset page](docs/launch/preview.png)](docs/launch/demo.mp4)

### Start writing

Open [the editor](https://still-markdown.vercel.app/) and write as a guest. No login or API key is needed. Select a phrase to format it or use **Markdown source** to edit the text directly. Choose **Page options → Export Markdown** to take the file with you.

| Try the portable demo | Run the full editor |
| --- | --- |
| Download [this HTML file](docs/launch/index.html) with **Download raw file**, then open it in a browser. | From a checkout on Node.js 22+, run `npm run dev` and open [localhost](http://127.0.0.1:3210). |
| Edit three sample pages, compare source with the rendered page, and export a copy. Works offline. Changes last only in this tab. | Write in rich text, reopen device drafts, search pages and import existing notes. There are no packages to install. |

The film shows the offline sample. Its side-by-side layout makes the source and result easy to compare. The full editor switches between them. Both use Still’s [first-party renderer](public/markdown.js).

### Where your words live

Guest drafts in the full editor stay in this browser profile. Export a copy before clearing site data. Still uses native HTML, CSS, JavaScript, Selection/Range and Node APIs. Markdown remains the document source throughout.

[MIT license](LICENSE) · [Architecture](docs/architecture.md) · [MCP guide](docs/mcp.md)

### Current release boundaries

Device editing has desktop and mobile browser evidence. New account signup and
password recovery remain gated until email delivery is verified. Existing
confirmed accounts can sign in; account-backed MCP still needs live verification.
See the [historical release receipt](docs/deployment-verification.json) and
[confirmed-email policy update](docs/results/2026-10-26-confirmed-email-policy.md).

## What you can do

- Write headings, paragraphs, lists, tasks, quotes, links, images, code, and tables.
- Format selected text with the floating toolbar and use keyboard shortcuts.
- Import UTF-8 `.md`, `.markdown`, or `.txt` files by choosing files or dropping them
  onto the page. Export pages as Markdown. Imports are limited to 50 files per
  batch and 1 MiB per page; titles are limited to 240 characters.
- Keep guest pages on the device. Existing account holders can explicitly copy
  guest pages to their accounts. Device originals remain available.
- Give external AI apps scoped access through MCP. See [connection instructions](docs/mcp.md).

Imported Markdown retains its exact source until the first edit in the rich
editor. Rich editing serializes the displayed document into the supported
Markdown subset and can normalize formatting. Use source mode to preserve and
edit unsupported extensions, such as footnotes or custom HTML. The renderer
escapes raw HTML.

Imports stop applying when the workspace changes or reloads. Overlapping batches
can both add pages to the same workspace; the newest batch owns the final import
message. Device-save warnings retain their export action. See the [focused import
receipt](docs/results/2026/10-28/import-ownership.md) for checks and limits.

## Run locally

Use Node.js 22 or newer. No package installation or build is needed.

```sh
npm run dev
```

Open `http://127.0.0.1:3210`. Set `PORT` to change the port.

The public project settings in [lib/project.js](lib/project.js) are the default.
Optional `SUPABASE_URL` and `SUPABASE_PUBLISHABLE_KEY` environment variables
override them. Both are public client settings; the app never needs a service
role or secret key. To use a local environment file:

```sh
cp .env.example .env
# Edit .env with your project's public settings.
node --env-file=.env scripts/dev.mjs
```

`APP_ORIGIN` optionally permits one additional browser origin for MCP requests.
Without it, browser requests must match the endpoint's origin.

For another Supabase project, apply [supabase/schema.sql](supabase/schema.sql) to
that project, configure its auth site URL and allowed redirect URLs,
then set the public environment variables. Vercel serves `public/` and the two
HTTP functions using [vercel.json](vercel.json); install and build commands are
empty.

The current policy requires confirmed email. Keep email confirmation enabled; do not enable
autoconfirm. The signup form checks the live confirmation policy and requires
`EMAIL_DELIVERY_VERIFIED=true`, set only after custom SMTP, allowed redirects and
real confirmation delivery are verified. A successful signup remains signed out
until the email is confirmed; guest pages stay on the device. Password-reset
handlers also require verified delivery and `PASSWORD_RECOVERY_ENABLED=true`.
Neither flag configures SMTP or proves delivery by itself.

Still and Kickoff share one email/password identity in the existing Still
Supabase project under the approved free-project consolidation. A password change
affects both apps; app sessions and app data stay separate. Still signs out only
its current session, leaving Kickoff signed in. Still owns its page/MCP SQL in
[supabase/schema.sql](supabase/schema.sql); Kickoff owns its sports SQL in
[its own repository](https://github.com/alvarovillalbaa/kickoff/blob/main/supabase/schema.sql).
Provider migration and authenticated cross-app checks require their own receipts;
these source changes do not establish that consolidation or delivery is complete.

## Persistence and connections

Device workspaces use IndexedDB, separated by guest/account owner. A bounded
localStorage fallback supports browsers without IndexedDB before migration;
storage failures are surfaced so the open draft can be exported. Clearing browser
data removes device-only pages. Signed-in saves use Supabase Auth and database
row level security. Version checks reject conflicting browser or MCP edits, and
the UI offers to preserve the local draft as a separate page.

If a saved workspace contains unreadable or duplicate pages, device saving pauses
without replacing its saved copy. Recovery controls export the available saved
rows and current tab pages as JSON, or retry a complete read. New tab work remains
unsaved until that read succeeds. The JSON file is a manual recovery archive;
ordinary import still accepts Markdown/text files. See the [recovery receipt and
limits](docs/results/2026/10-27/draft-recovery.md).

The [native recovery checks](docs/results/2026/11-12/device-recovery.md) pass
desktop and narrow touch-emulated Chromium: damaged IndexedDB records remain
unchanged, real recovery downloads preserve tab edits and imported CRLF text,
and an explicitly corrected fixture merges all pages and survives reload. These
checks also repaired a local-server path error that rejected normal static
files. They use a local server and disposable guest data; real account recovery,
email delivery, physical devices and hosted recovery remain unverified.

MCP uses manually issued bearer tokens, with read access by default and optional
read/write access. Token digests are stored, tokens expire, and connections can
be revoked. OAuth and dynamic client registration are not implemented. Native
HTTP configuration and the included dependency-free stdio bridge are documented
in [docs/mcp.md](docs/mcp.md).

## Checks and evidence

```sh
npm run check
node --test scripts/*.test.mjs
git diff --check
```

The earlier release recorded 67 passing local tests; two real HTTP bridge tests skipped because
this sandbox cannot listen on a loopback socket. The bridge checks exercise real
subprocess stdio with a mocked HTTP boundary. Earlier hosted CI recorded all 69 tests passing,
including both native HTTP/stdio bridge cases. Those hosted browser checks verified
desktop/mobile writing, selection formatting, source preservation, CRLF imports/exports, reload
persistence, search, focus mode, safe rich rendering, and modal focus.
The [hosted run](https://github.com/alvarovillalbaa/still-markdown/actions/runs/39558387109)
remains failed at the intentionally visible cloud-readiness gate. Its original
immediate-signup expectation predates the confirmed-email policy. The browser
verifier now uses explicitly supplied `STILL_CONFIRMED_EMAIL` and
`STILL_CONFIRMED_PASSWORD` credentials for an authorized, already-confirmed fixture
account; provide them only through a private environment when running approved
checks. It creates a new synthetic page and records data cleanup IDs without
requesting account deletion. It does not prove signup or SMTP delivery. Never
disable confirmation to make a check pass. New confirmation delivery, account
sessions and authenticated MCP need fresh proof.
Separately, [the rollback-only database harness](scripts/verify-database.sql)
passed 26 assertion groups against the installed database: owner isolation,
role grants, token scopes/expiry/revocation, and sequential version conflicts.
It simulates transaction-local claims, leaves no fixture rows, and does not prove
signup, JWT validation, HTTP transport, or browser account sync. Run it only as a
database administrator in the Still project; it makes no schema changes.
See the [release receipt](docs/deployment-verification.json) and
[architecture and boundaries](docs/architecture.md).
