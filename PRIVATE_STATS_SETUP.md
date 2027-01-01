# Private contributions on profile cards — setup

Goal: GitHub Activity cards (stats + streak) should count **public + private**
contributions, so Total Contributions matches the profile graph (~1,170
in the last year) instead of the public-only number (210).

Why: the public hosted instances (shion.dev / demolab) use someone else's
token, so GitHub only returns public data for them. With **your own token** on
**your own deployments**, GitHub returns your private contributions to you.

> ⚠️ Never share the token, never commit it, never paste it in chat.
> It goes only into Vercel environment variables.

## Step 1 — Create the token (classic, repo + read:user)

Open: https://github.com/settings/tokens/new?scopes=repo,read:user&description=Profile%20stats%20self-host

- Note: `profile-stats`
- Expiration: 1 year (recommended; rotate before it expires)
- Scopes prefilled: `repo`, `read:user` — private counting needs `repo`
- Generate token → copy it once (screen closes = gone). Keep it in a safe place.

## Step 2 — Deploy stats card service (github-readme-stats)

1. Fork https://github.com/anuraghazra/github-readme-stats to your account (Fork button).
2. Open https://vercel.com/new → login with GitHub → Import your fork of `github-readme-stats`.
3. Environment Variables:
   | Key | Value |
   |---|---|
   | `PAT_1` | your token |
   | `WHITELIST` | `Chauhan2023` |
4. Deploy. You get a domain like `https://<name>.vercel.app`.
5. Test: `https://<name>.vercel.app/api?username=Chauhan2023&include_all_commits=true&count_private=true`

## Step 3 — Deploy streak card service (github-readme-streak-stats)

1. Fork https://github.com/DenverCoder1/github-readme-streak-stats to your account.
2. https://vercel.com/new → Import your fork.
3. Environment Variables:
   | Key | Value |
   |---|---|
   | `TOKEN` | same token |
   | `WHITELIST` | `Chauhan2023` |
4. Deploy → domain like `https://<name>.vercel.app`.
5. Test: `https://<name>.vercel.app/?user=Chauhan2023&count_private=true`

## Step 4 — Give me the 2 domains (NOT the token)

Reply with:

```
stats: https://<name>.vercel.app
streak: https://<name>.vercel.app
```

I will update README.md URLs to your deployments (adding `count_private=true`)
and verify the numbers match the profile graph.

## Notes

- Same token is used in both projects, but the env var name differs:
  stats = `PAT_1`, streak = `TOKEN`.
- `WHITELIST=Chauhan2023` stops strangers from spending your API quota.
- If the token expires/regenerated, update the env vars in Vercel and redeploy.
- Snake animation stays public-only; its squares do not include private repos.
