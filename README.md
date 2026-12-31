# `@toolvetai` Sponsor Board & Arena Leaderboard

Single-file static webpage (`index.html`) — zero build step, zero paid hosting required.

## Preview Locally
Double-click `index.html` or open it in Chrome.

## Host Free (For Your Instagram Bio Link)
1. **GitHub Pages (free — connected repo):**
   - Repo: `https://github.com/shubhamnanekar7807/toolvetai-sponser-board`
   - Go to **Settings → Pages → Build and deployment → Deploy from a branch (`main`, `/ (root)`) → Save**.
   - Live URL once enabled: `https://shubhamnanekar7807.github.io/toolvetai-sponser-board/`
2. **Cloudflare Pages / Netlify Drop (optional):** Connect the same GitHub repo or drag `09_Sponsor_Board` onto [app.netlify.com/drop](https://app.netlify.com/drop).

## Updating Weekly
- **Swap a Sponsor into the Spotlight:** Edit the `.spotlight` card and `.queue-row` lines in `index.html` (always keep the `#ad` / `Sponsored` badge visible).
- **Add a New Arena Match:** Duplicate any `<article class="card" data-cat="...">` block with the new verified scores and catches.
- **Note on Payment:** Confirm terms by email (`toolvetai@gmail.com`), then send a manual **Stripe / PayPal / Razorpay** payment link.
