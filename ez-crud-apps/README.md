# ez-crud-apps

A Claude Code skill for building internal fullstack CRUD and dashboard tools — fast, predictable, and maintainable by non-developers.

## What it does

Guides you (and Claude) through building internal business tools end-to-end: database schema, auth, backend logic, and UI. Every decision is locked to a proven stack so you never bikeshed on tooling.

**Best for:** ops dashboards, data entry forms, internal trackers, admin panels, reporting tools — anything used by a small team (<100 users) that needs to be reliable and easy to maintain.

## Stack

| Layer | Choice |
|---|---|
| Frontend | React + Vite + TypeScript |
| Styling | Tailwind CSS |
| UI components | shadcn/ui (added on demand) |
| Forms | react-hook-form + zod |
| Data fetching | TanStack Query v5 |
| Backend + DB | Supabase (Postgres, Auth, Storage, Realtime) |
| Server logic | Supabase Edge Functions (Deno) |
| Auth | Supabase Auth (Google OAuth + magic link) |
| Hosting | Cloudflare Pages |
| Linting | ESLint + Prettier + TypeScript strict |

No traditional server. No Next.js SSR. Supabase is the backend — PostgREST auto-generates a REST API from your schema, RLS enforces security at the database layer.

## Install

```bash
git clone https://github.com/cheesetosht/ez-crud-apps ~/.claude/skills/ez-crud-apps
```

Or manually: download this repo and place the `ez-crud-apps/` folder inside `~/.claude/skills/`.

## Usage

In any Claude Code session, type:

```
/ez-crud-apps
```

Claude will ask you a structured set of questions about your tool before writing any code.

## What the skill enforces

- Asks clarifying questions before writing code — never assumes or speculates
- Designs schema first, then queries, then UI
- RLS enabled on every table, no exceptions
- End-to-end TypeScript types generated from the DB schema (`supabase gen types`)
- Zod schemas as the single source of truth for form validation and types
- Industrial, function-first UI — no animations, no excess whitespace, dense layouts
- Mobile-responsive by default
- Step-by-step guidance written for non-coders (Supabase setup, Cloudflare Pages deploy, what's safe to change)

## License

MIT — see [LICENSE](./LICENSE)
