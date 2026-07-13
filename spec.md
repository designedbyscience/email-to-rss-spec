# Email-to-RSS — Design Spec

A self-hosted service that turns an email inbox into per-sender RSS
feeds. Point an MX record at it; each unique sender automatically
becomes a feed you can subscribe to in any RSS reader.

This document is the spec, not the source. It is detailed enough to
hand to an AI coding assistant and rebuild a working clone.

---

## 1. What this is

Mental model: "Newsletter inbox, but it's RSS, not email."

- Single SMTP listener accepts mail to one configured address.
- Every distinct `From:` address becomes its own RSS feed.
- HTML bodies are stored, images are cached locally at ingest, and
  the HTML is rewritten on the way out for mobile-friendly display in
  RSS readers.
- A small admin web UI (basic-auth) shows feeds, entries, stats, and
  per-sender purge.

## 2. Why the design (the hook)

Two non-obvious choices make this pleasant to use:

1. **A "new senders" meta feed.** You subscribe to one URL in your
   reader and never paste a feed URL again. Each new sender appears as
   an item containing a clickable link to that sender's per-sender
   feed. Detailed in §5.
2. **HTML responsive transform happens at RSS-render time, not at
   ingest.** Storage holds a lightly-rewritten HTML (image src
   rewrites only). The mobile-friendly transform runs every time the
   feed is requested. This lets you iterate on the transform later
   without reprocessing history.

## 3. Reference stack (callout)

> The reference implementation uses Node + Express, SQLite via
> `better-sqlite3`, `mailparser` for MIME parsing, and `cheerio` for
> HTML manipulation. Any equivalent stack is fine, but two strong
> recommendations regardless of stack:
>
> - **Do not hand-roll MIME parsing.** Use a battle-tested library.
> - **Use a real HTML parser** (cheerio, BeautifulSoup, etc.) for the
>   image-cache rewrite and the responsive transform. Regex will fail
>   on real newsletter HTML.

## 4. Inbound mail

- SMTP listener on port 25 (configurable). Single accepted recipient
  (e.g. `newsletters@mail.yourdomain.com`); reject all other recipients
  at RCPT TO time.
- Parse the message with a MIME library. Extract the sender from the
  `From:` header, strip any display name, lowercase the address. That
  normalized address is the feed's identity.
- Feed token = first 16 hex chars of `sha256(normalized_sender)`. Short,
  stable, unguessable enough for a personal service. Used in public
  URLs in place of the email address (avoids leaking sender addresses
  to anyone with the RSS URL).
- Plain-text-only emails (no HTML part): wrap body in a `<pre>` block,
  store identically as both `html_original` and `html_rewritten`.

## 5. The new-senders meta feed ★

This is the discovery UX and the single most important UI in the
system.

- Served at `/feeds/new-senders.xml`. The user subscribes to this URL
  **once** in their RSS reader.
- Each RSS item represents one feed (one sender), in reverse-
  chronological order of first receipt.
- Item shape:
  - `<title>`: the sender's email address.
  - `<pubDate>`: the feed's `created_at` (first time we saw them).
  - `<description>`: a small HTML fragment containing
    `New sender: <sender> — <a href="<BASE_URL>/feeds/<token>.xml">RSS
    Feed</a>`. Wrap it in CDATA so the `<a>` survives.
  - `<guid>`: the per-sender feed URL (stable, idempotent so the
    reader doesn't re-notify on every poll).

**Implementer note (this is the trick that makes it work):** do not
put the per-sender feed URL *only* in `<link>`. Many RSS readers
de-emphasize `<link>`. Embedding it as an `<a>` inside the rendered
description means a single tap from inside the reader subscribes to
the new sender's feed. The new-sender notification *is* the subscribe
action.

## 6. Per-sender feeds

- Served at `/feeds/<token>.xml`, RSS 2.0.
- `<title>` = sender address. `<link>` = the feed URL itself.
- Each item:
  - `<title>` = email subject.
  - `<description>` = `html_rewritten` **after** running the responsive
    transform (§9), wrapped in CDATA.
  - `<pubDate>` = received date (UTC).
  - `<guid>` = a stable per-entry URL (e.g. `<BASE_URL>/entry/<id>`).
  - `<author>` = sender address.
- No pruning — entries accumulate.

## 7. Staging / "all senders" feed

Served at `/feeds/staging.xml`. Returns the N most recent entries
(e.g. 50) across all senders, also run through the responsive
transform. Useful for previewing transform changes against recent real
mail without subscribing to every individual feed.

## 8. Image caching at ingest

On email receipt, after MIME parsing, walk the HTML body with cheerio
and rewrite `<img src="…">`:

- For each remote URL (skip `data:` URIs — leave them as-is):
  - Download with a realistic browser User-Agent, follow redirects,
    10-second per-image timeout, 10 MB max size.
  - **SSRF guard (required).** The URLs come from attacker-controlled
    email, so this fetcher must not become a server-side request proxy
    into your own network. Restrict schemes to `http`/`https`. Resolve
    the target host and refuse any request that resolves to a private,
    loopback, link-local, or unique-local address (e.g. `127.0.0.0/8`,
    `10/8`, `172.16/12`, `192.168/16`, `169.254/16`, `::1`, `fc00::/7`,
    `169.254.169.254`). Re-check **after every redirect**, not just the
    first URL, to close DNS-rebinding and redirect-to-internal tricks.
    Remember the fetched bytes are re-served publicly at `/images/<hash>`,
    so an un-guarded fetcher is also an internal-data exfiltration channel.
  - On success: store the bytes at `DATA_DIR/images/<sha256-of-content>`,
    insert a row in `images` (hash, original URL, content type, size,
    timestamp), and rewrite the `src` attribute to `/images/<hash>` in
    the rewritten HTML.
  - On any failure (timeout, 4xx/5xx, size cap, etc.): leave the
    original `src` unchanged in the rewritten HTML. Never block entry
    creation on image fetch.
- If the *entire* image pass throws unexpectedly: set
  `html_rewritten = html_original` so the entry is still created.
- Public, unauthenticated `/images/<hash>` endpoint serves the bytes
  with the recorded content type.

Why: newsletter images decay (CDN auth expires, signed URLs lapse,
tracking pixels go offline). Caching at ingest preserves the entry
visually for years and incidentally strips remote tracking on the
read path.

## 9. Responsive HTML transform (run at RSS-render time)

Goal: emails authored for fixed-width (~600px) desktop tables should
render acceptably in a narrow mobile RSS reader pane.

> **Security note — this transform is not a security boundary.** The
> steps below are cosmetic (widths, spacers, MSO cruft). Email HTML is
> fully attacker-controlled — anyone can send mail to an open MX — and
> the output here is rendered by RSS readers (often WebViews) and by the
> admin UI. Run a **separate, mandatory sanitization pass** with an
> allowlist-based sanitizer (e.g. DOMPurify / `sanitize-html`) on the way
> out, before the cosmetic transform. It must drop `<script>`, `on*`
> event-handler attributes, `javascript:`/`data:text/html` URLs,
> `<iframe>`, `<object>`/`<embed>`, and `<form>`. Do not rely on stripping
> `<style>` (below) to make the HTML safe — that is a layout step, not a
> sanitizer.

### Goals
- Strip MSO conditional comments (Outlook-only fixed-width wrappers).
- Strip `<style>` blocks entirely. Strip `mso-*`, `-ms-*`, and CSS
  custom properties (`--foo`) from inline styles — most are
  unsupported in RSS readers, and the custom-property ones reference
  rules that no longer exist after stripping `<style>`.
- Replace large fixed widths (`width="600"`, `style="width:600px"`,
  `style="max-width:600px"`) with fluid widths on `<table>`, `<td>`,
  `<th>`, `<div>`. The threshold of "> 300px" works well in practice.
- Collapse three-cell `spacer | content | spacer` rows where the outer
  `<td>`s are empty and the middle has `class~="content"` or
  `class~="container"`. This is a ubiquitous Substack/MailChimp
  pattern that otherwise prevents full-width rendering on mobile.
- Force every `<img>` to `max-width: 100%; height: auto;` and remove
  any large `width="…"`/`height="…"` HTML attributes that would
  override the CSS.

### Non-obvious gotchas — call these out explicitly

Anyone reimplementing will hit each of these. Stating them up front
saves a debugging session per item.

1. **Output a fragment, not a full HTML document.** Many RSS readers
   (NetNewsWire is the canonical example) inject feed item HTML
   directly into their own page. A nested `<html>`/`<head>`/`<body>`
   causes attribute merging and `<style>` leakage onto the reader's
   chrome. Extract the body's inner HTML and wrap it in a single
   container `<div>` with a unique class (e.g. `emailToRSS-content`).
2. **Scope all your safety CSS under that container class.** Bare
   selectors like `body { … }` or `table { … }` will override the
   reader's own UI. Use `.emailToRSS-content table { … }`, etc.
3. **Force `table-layout: fixed` as an inline style on every
   `<table>`.** RSS readers strip `<style>` blocks. Without inline
   `table-layout: fixed`, tables size to their content's intrinsic
   width and your `max-width: 100%` on images is defeated.
4. **Transform at RSS-render time, not at ingest.** Store
   `html_original` plus an `html_rewritten` that only differs from the
   original by image-src rewrites. Run the responsive transform on
   the way out. Iterating on the transform then doesn't require
   replaying history.

### Recommended scoped safety stylesheet

Emit this once at the top of the rewritten fragment (inside a single
`<style>` that lives inside the wrapper div):

```css
.emailToRSS-content, .emailToRSS-content *,
.emailToRSS-content *::before, .emailToRSS-content *::after {
  box-sizing: border-box !important;
}
.emailToRSS-content { overflow-x: hidden !important; max-width: 100% !important; }
.emailToRSS-content table { max-width: 100% !important; table-layout: fixed !important; }
.emailToRSS-content img   { max-width: 100% !important; height: auto !important; }
.emailToRSS-content td,
.emailToRSS-content th    { max-width: 100% !important; overflow-wrap: break-word !important; }
.emailToRSS-content div   { max-width: 100% !important; overflow-wrap: break-word !important; }
```

## 10. Web admin UI (basic-auth protected)

Public endpoints (no auth): `/feeds/*.xml`, `/images/<hash>`.
Everything else requires HTTP basic auth.

- **`/` — dashboard.** Shows DB file size, total entry count, total
  cached image count, image cache size on disk, and a table of all
  feeds (sender address, entry count, link to detail, link to RSS
  feed URL, **purge** button).
- **`/feed/<token>` — feed detail.** Lists all entries for one
  sender (subject + received date, each linked to the entry view).
  Displays the public RSS URL prominently for copy-paste.
- **`/entry/<id>` — entry view.** Renders both `html_original` and
  `html_rewritten` inside `<iframe srcdoc="…">` elements (one
  visible, one hidden) with a client-side toggle and an explicit
  label of which is showing. Iframe isolation is non-negotiable:
  newsletter HTML and CSS otherwise destroy the surrounding admin
  UI. **Add the `sandbox` attribute** (`sandbox=""` — empty, so no
  scripts and no same-origin). A `srcdoc` iframe *without* `sandbox`
  is same-origin and runs scripts, so hostile newsletter JS would
  execute in the authenticated admin origin and could read the page or
  call destructive endpoints like `/purge`. `html_original` is raw,
  unsanitized email — the sandbox is what makes viewing it safe.

## 11. Purge + orphan-image GC

Per-sender purge button on the dashboard (POST `/purge/<feedId>`):

1. Delete all rows in `entries` where `feed_id = ?`.
2. Delete the `feeds` row.
3. Run the orphan-image sweep.

Orphan-image sweep:

- Collect every `/images/<hash>` reference appearing in any remaining
  `html_rewritten` body across all entries (regex over the 64-char
  hex hash is fine).
- For every row in `images` whose hash is not in that set: unlink the
  file from disk and delete the row.

Why purge belongs in the admin UI: spam and one-off senders happen.
Without an in-UI purge, the only recovery is editing SQLite by hand.

## 12. Data model

Three tables. No FK between entries and images — image references
live as URL substrings inside the HTML, and the orphan sweep
reconciles them.

```sql
CREATE TABLE feeds (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  token TEXT UNIQUE NOT NULL,
  sender_address TEXT UNIQUE NOT NULL,
  created_at TEXT NOT NULL DEFAULT (datetime('now'))
);

CREATE TABLE entries (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  feed_id INTEGER NOT NULL REFERENCES feeds(id),
  subject TEXT NOT NULL DEFAULT '',
  html_original TEXT NOT NULL,
  html_rewritten TEXT NOT NULL,
  received_at TEXT NOT NULL DEFAULT (datetime('now'))
);

CREATE TABLE images (
  hash TEXT PRIMARY KEY,
  original_url TEXT NOT NULL,
  content_type TEXT NOT NULL,
  file_size INTEGER NOT NULL,
  downloaded_at TEXT NOT NULL DEFAULT (datetime('now'))
);
```

SQLite-specific niceties used in the reference: `PRAGMA journal_mode =
WAL`, `PRAGMA foreign_keys = ON`.

## 13. Configuration

Single `config.env` (or environment variables):

| Variable           | Purpose                                       |
|--------------------|-----------------------------------------------|
| `SMTP_PORT`        | SMTP listen port (default 25)                 |
| `HTTP_PORT`        | HTTP listen port (default 3000)               |
| `ACCEPTED_ADDRESS` | The one mailbox we accept mail for            |
| `BASE_URL`         | Public URL of the server (used in feed XML)   |
| `DATA_DIR`         | Holds SQLite DB and image cache               |
| `ADMIN_USER`       | Basic auth username                           |
| `ADMIN_PASSWORD`   | Basic auth password                           |

## 14. Deployment

- Ship a Dockerfile. Mount `DATA_DIR` as a single volume to persist
  both the SQLite DB and the image cache across container restarts.
- DNS: an MX record on the subdomain you use for `ACCEPTED_ADDRESS`,
  pointing at the server's hostname or IP. Port 25 open inbound.
- The service does not send mail. No SPF/DKIM concerns on the receive
  side beyond what the upstream sending server demands of itself.

## 15. Explicit non-goals

- Not multi-tenant.
- Single admin only; no per-user accounts.
- No retention policy or auto-pruning.
- No full-text search.
- No reply/send capability.
- No on-demand image proxying — only what was cached at ingest is
  available later.
