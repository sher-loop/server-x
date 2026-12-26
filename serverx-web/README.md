# server-x landing page (Vercel)

A small, static, cyberpunk-styled landing page for **server-x**. Vercel hosts this
page; your **phone** runs the actual server. The page just links to your phone over
a public tunnel and shows whether it's reachable.

> **Why it works this way:** Vercel cannot host or reach a server running on your
> phone. The phone is made reachable by a tunnel (Cloudflare Tunnel or Tailscale
> Funnel, both built into the server-x app). This page simply points at that tunnel URL.

## Files
- `index.html` — the page (self-contained, no build step).
- `config.js` — **the only file you edit**: set `SERVER_URL` to your tunnel URL.
- `vercel.json` — static hosting config.

## 1. Get your phone's public URL
In the server-x app, enable **Cloudflare Tunnel** or **Tailscale Funnel**. It gives
you a public `https://…` address. Copy it.

## 2. Set it in `config.js`
```js
var SERVER_URL = "https://your-tunnel-url";
```

## 3. Deploy to Vercel
**Option A — Vercel dashboard (easiest):**
1. Push your repo to GitHub.
2. In Vercel, *Add New → Project*, import the repo.
3. Set **Root Directory** to `serverx-web`.
4. Framework preset: **Other**. Deploy.

**Option B — Vercel CLI:**
```sh
npm i -g vercel
cd serverx-web
vercel        # first run links/creates the project
vercel --prod # deploy to production
```

## Notes
- The status indicator is best-effort. Because the request is cross-origin
  (`no-cors`), the page only learns *reachable vs not* — never any data from the
  phone. If the phone is asleep or the tunnel is down, it shows "unreachable".
- No analytics, no third-party scripts, nothing phones home.
