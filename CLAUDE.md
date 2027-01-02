# Ripees website

The company website with an admin workspace, a chat helper and app downloads.
Next.js on vinext, Cloudflare Workers, D1 database, R2 files.

This file is a map. Keep it under 80 lines. Details belong in the files below.

## Start and end of each session

- Start: read `PRO-UPDATES.md` and `DEPLOYMENT-READINESS.md`. Then say what is next.
- End: if the state changed, update that list in the same commit.
  Mark a thing as done only when its test ran or a person tried it.
- "Where were we?" means: the last 5 commits, plus that list.

## Where things are

| Part | Look in |
|---|---|
| Public page (text and layout) | `site/index.html`, filled in by `app/website/route.ts` |
| Public styles and scripts | `public/` (`style.css`, `app.js`, `chat.js`) |
| Admin workspace | `app/admin/` |
| Server routes | `app/api/` |
| Shared logic | `lib/` |
| Database | `db/schema.ts`, `drizzle/` |
| Run it and make an admin | `LOCAL-README.md` |
| App downloads | `README.md`, "App downloads" |
| Chat helper | `CHATBOT-RELEASE.md` |

## Checks before a push

- Use Node 24. Node 22 fails on `npm ci`.
- `npx tsc --noEmit && npm run lint && npm run build`
- Then the `node tests/...` lines in `.github/workflows/checks.yml`, in that order

## Rules that must not break

- The public brand name is only "Ripees". The brand colour is blue.
- No claims that we cannot prove, and no invented numbers. Do not name the hosting company on the site.
- `README.md` is mostly the starter kit's text. Trust the code when they differ.
- Most `site/*.mjs` files are old one-time edit scripts. Do not run them again.
- Changing `RIPEES_AUTH_PEPPER` breaks open setup links and recovery codes.
- Never edit an old file in `drizzle/`. Change `db/schema.ts`, then run `npm run db:generate`.
- Apply new database files before the new version goes live.
- Secret keys go in the Cloudflare or GitHub settings. Never in code or chat.

## How we work

- Proper shared solutions. No patches.
- Simple English: short sentences, one instruction at a time.
- Several people work here. Commit under your own git name, with no AI credit lines.
- Say what is unfinished or waits for a person.
