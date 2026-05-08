# Landing page

Single-file static landing page for Mikael — Claude Code / MCP integration specialist. No build step.

## Local preview

Open `index.html` in a browser, or:

```bash
npx serve .
```

## Deploy to Vercel

```bash
npx vercel
```

Or via Vercel dashboard: import the repo, no build settings needed (it's static).

## Things to fill in before launch

1. **Twitter / LinkedIn URLs** — footer links currently point to twitter.com/ and linkedin.com/ as placeholders. Replace once handles are decided.
2. **Domain** — Vercel will give you a `*.vercel.app` URL by default. Once a custom domain is connected, add it in Vercel project → Settings → Domains.
3. **GitHub link verification** — confirm the three MCP repos (mcp-stripe, mcp-notion, mcp-linear) are public on github.com/Mikael661 before going live.
