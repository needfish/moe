## scripts
```bash
    pnpm install
    pnpm run new "Post Title"           — create a new blog post with YYMMDD prefix
    pnpm run publish                    — build + deploy to Cloudflare Workers
```

Runs `astro build` then `npx wrangler deploy`. Requires `npx wrangler login` first.
