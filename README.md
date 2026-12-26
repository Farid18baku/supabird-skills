# SupaBird skills

[![skills.sh](https://skills.sh/b/Farid18baku/supabird-skills)](https://skills.sh/Farid18baku/supabird-skills)

Agent skills for [SupaBird](https://supabird.io), your social media growth agent. SupaBird helps creators and founders find ideas, write posts, schedule them at the right times and cross-post to the networks they have connected (X, LinkedIn, Threads, Bluesky, Instagram, TikTok and Facebook Pages), and learn from the results. App: https://x.supabird.io.

## Skills

| Skill | What it does |
| --- | --- |
| [`supabird-api`](skills/supabird-api/SKILL.md) | Use the SupaBird REST API with an API key: social sets, scheduled, published and draft posts, saving drafts, generating ideas, media, scheduling, async jobs, rate limits and error codes, with curl examples. |

For the **SupaBird MCP server** (find viral posts, write in your style, schedule and cross-post from Claude, Cursor and other MCP clients) there is already a skill in the MCP repo: `npx skills add Farid18baku/supabird-mcp`. Connect the server first: `https://api.supabird.io/mcp` (OAuth, see https://github.com/Farid18baku/supabird-mcp).

## Install

```bash
npx skills add Farid18baku/supabird-skills
```

Pick one skill or one agent: `npx skills add Farid18baku/supabird-skills --skill supabird-api -a claude-code`. List without installing: `npx skills add Farid18baku/supabird-skills --list`. Works with Claude Code, Cursor, Codex, Windsurf and the other agents the [skills CLI](https://github.com/vercel-labs/skills) supports.

## Setup for `supabird-api`

1. You need a SupaBird account. SupaBird is a paid app with a free trial; there is no free plan. Without a plan or trial the API answers `402 plan_required`.
2. In the app, open Profile → API & Apps and create an API key (it starts with `sb_live_` and is shown once).
3. Put it in your environment, never in a file you commit: `export SUPABIRD_API_KEY=sb_live_...`
4. Test it: `curl -s https://api.supabird.io/v1/me -H "Authorization: Bearer $SUPABIRD_API_KEY"`

The skill tells your agent to ask you before it publishes, schedules or cancels anything, and never to print the key.

## Links

- Website: https://supabird.io
- App: https://x.supabird.io
- REST API docs: https://api.supabird.io/v1/docs (spec: https://api.supabird.io/v1/openapi.json)
- MCP server and its docs: https://github.com/Farid18baku/supabird-mcp
- Privacy: https://supabird.io/privacy · Terms: https://supabird.io/terms
- Contact: farid@supabird.io

## License

[MIT](LICENSE)
