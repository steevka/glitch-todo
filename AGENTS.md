# glitch-todo

Steve's shopping userscripts (Tampermonkey, Chrome on his Mac) plus a deflab container: a Walmart restock watcher (alert only), a Discord → Amazon RTX 5080 auto-buy, and `monitor/` (the `gpu-monitor` stock checker). Plain JS, no build; Node tests. `README.md` is the user manual for all three.

State: Walmart watcher dormant since its goal was met (2026-09-28). Monitor stopped 2026-11-16 (see Never). Auto-buy last changed 2026-11-16.

## Commands

- Unit tests: `npm test` (all three parts; Node 18+)
- Browser tests (Walmart watcher only): `npx playwright install chromium` once, then `npm run test:e2e`
- Ship a userscript change: push to `glitch` (default branch; Tampermonkey auto-updates from its raw URL) and bump `@version` in the header, `VERSION` in the script, and `package.json`. Tampermonkey only updates when `@version` goes up.
- Auto-buy browser harness (Playwright MCP) lives outside this repo: `~/github/unraid/.playwright-mcp/autobuy/` (`build.py` → `harness.js`).
- Monitor deploy: `monitor/deploy.sh` from agent-lab (needs `ssh unraid`). Don't run it now: see Never.

## Gotchas

- The auto-buy places real orders. It ships in dry run with a one-order lock; buy rules (models, sellers, caps) live in the script so updates reach Steve, and Settings rules only apply with `"customRules": true`.
- The monitor `require`s `amazon-autobuy.user.js` for its rules, so rule changes affect both; `deploy.sh` copies the userscript into the container.
- Amazon flags the home IP fast: all ~20 listings 2 s apart → captcha in 6 min; even 3–4 raw requests/min got blocked. The Mac shares that IP, so never speed the monitor up from home.
- Walmart page data lives in `__NEXT_DATA__` at `props.pageProps.initialData.data.product`; there's no JSON-LD (test fixtures still model JSON-LD). Condition: use `gradingLabel` / `conditionV2.groupCode`, not `conditionType` (says "New" on Open Box). Seller: match the name "Walmart"; `sellerType` is `EXTERNAL` even on Walmart-sold Restored listings. `buyBoxSuppression: true` means not buyable even if the data says in stock.
- Amazon checkout parsing was only tested against a mock; the Resale/cart path has never run live (a real Buy Now test order worked 2026-11-16).
- Newegg: no Newegg code exists in any repo. Its `/api/ItemBase` never showed doorbuster price or stock (the 2026-11-03 attempt missed); `/api/Add2CartV2` is signed, don't forge it. If Newegg comes back: a Newegg-sold item has an empty `Seller.SellerId`/`SellerName` (marketplace sellers have IDs such as `A2W0`); the plain link `https://secure.newegg.com/Shopping/AddtoCart.aspx?Submit=ADD&ItemList=<item>` adds to the cart (on top of what's there); curl gets 403, so it only runs in Steve's signed-in Chrome.

## Never

- Restart `gpu-monitor`, re-run `monitor/deploy.sh`, or click through Amazon's "unauthorized AI agent" page without Steve deciding to, knowing Amazon blocked it.
- Arm full auto, change buy caps, or place a test order without Steve's OK.
- Solve or bypass captchas or bot checks.
- Commit Pushover keys, healthcheck URLs or cookies (Pushover keys for the monitor live in `/mnt/user/appdata/gpu-monitor/monitor.env` on the Unraid host, mode 600).
- Push to `glitch` without Steve's OK: it updates the installed scripts.

## Session routine

- Work that will span sessions gets `docs/plans/NNNN-slug.md` and a `docs/STATUS.md` item.
- If a change makes `README.md` wrong, fix it in the same commit.
