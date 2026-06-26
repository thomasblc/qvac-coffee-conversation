# Coffee Demo v2 - Status (2026-06-18)

App dir: `qvac-coffee-assistant/`. Shipped runtime = the shim `server.js` → launches
`coffee-shop-api/server.ts` (:3457, menu/orders/payment API) + `examples/agent-ui-server.ts`
(:3458, the agent UI + QVAC SDK voice chain). Bun runtime.

## DONE
- **SDK 0.12.2 migration** (per-language Whisper STT, Bergamot NMT, Chatterbox TTS, Qwen3-4B). Committed `6397bb7`.
- **Correctness pass** (triple review): Spanish no longer double-translated (agent always reasons in English, translate once around it); concurrency `busy` guard covers text AND voice; anti-double-voice generation guard (tool-ack can never play over the response); quote-quote race fixed; reset blocked mid-turn. Committed `6397bb7`.
- **Safety**: servers bind `127.0.0.1`; static path-traversal hardened; soft hardware warning (<16/<8GB RAM); wallet-secret backup gitignored; dead crashing entrypoints removed. Committed `6397bb7`.
- **UNCOMMITTED (this session)** - need a commit:
  - Full **redesign to Voice Relay level**: Geist font (self-hosted, no Google CDN), neutral dark palette + teal accent, ambient bg, clean header (removed cyber tab/teal frame), pixelized Q hero logo, Voice Relay cards. Chat rebuilt: rounded bubbles (user right / assistant left), bare avatar with breathing room, input pill, conversation centered (scrollbar at the far right, not mid-layout), centered status pills.
  - **Suggestion chips** (per chosen language, en/es/fr/it/de/pt) above the input; hide after first message.
  - **One-drink rule** in the agent prompt (politely declines a 2nd drink instead of silently dropping it).
  - **USDT pronunciation**: `USDT`→"U S D T" (and USDC/BTC/ETH) in the audio only.
  - **Currency aligned to USDT everywhere**: config-panel BTC→USDT, summary tool default + fallback no longer force "sats". Fixes the "zero sats" vs "3.00 USDT" conflict.
  - **Option pricing fixed**: `getOptionById` is now case-insensitive + name/alias fallback (so "Chocolate" gets its +$0.50; sidebar total was wrong before).
  - **Prompt**: forces the EXACT total + currency from `state.summary` (removed the misleading "dollars"/"3500 sats" examples that made the LLM invent the total).
  - Fast STT kept (per-language base models, ~5s load) - reverted away from large-v3-turbo (too slow to load for an event).

## WHAT YOU NEED TO DO / TEST
1. **RESTART the server** (the changes above are server-side; a page reload is NOT enough):
   - stop the running `node test/09-coffee-demo-v2/server.js` (Ctrl-C)
   - relaunch it
   - click "Start A New Conversation" in the UI (fresh agent state)
2. **Re-test the flow** (the bugs you hit were on stale pre-fix code):
   - Menu shows; pick a drink + name → summary shows the **correct total in USDT** (matches the right sidebar), option priced (+$0.50 for chocolate etc.).
   - Ask for a 2nd drink ("a latte too") → agent says "one drink per order", does not silently drop.
   - Currency is **USDT** consistently (no "sats", no "zero").
   - No double/overlapping voice; the tool-ack never cuts off the response.
   - FR/ES work end to end (first use of a language downloads its models - give it time).
   - Pronunciation says "U S D T".
3. **Voice truncation** (you saw the voice say only "Your order is an americano for Thomas" without the total): re-test after restart; if it persists, tell me and I'll dig with the server logs.
4. **Payment test (LAST, as agreed)**: not done. The wallet generator script is MISSING (`npm run generate:wallet` → `scripts/generate-wallet.ts` does not exist). Needs: create the script, regenerate a fresh testnet wallet (gitignored, never commit), one e2e testnet USDT payment.

## KNOWN LIMITATIONS / DECISIONS
- **One drink per order** (chosen: option A). The order model is single-drink + options; multi-drink cart is a separate feature (not built).
- **FR/ES STT accuracy vs load speed**: per-language base/tiny models load fast but can mis-hear (e.g. "capocinant"). `WHISPER_LARGE_V3_TURBO` is far more accurate but ~1.5GB → slow load; `WHISPER_SMALL_Q8_0` is the middle option if accuracy matters more than speed.
- **`verifyPaymentProof` is a stub on testnet** (accepts any well-formed proof, no on-chain check) - known demo limitation.
- **Secrets in git history**: the upstream private repo `ogad-tether/qvac-runtime-experminents@a39572b` committed a real testnet private key + seed. Flagged to the team. Any PUBLIC publish must be a FRESH git init (no a39572b history), and the wallet treated as compromised.
- **`.envUSDT_ERC20` ships mainnet + USE_REAL_PAYMENTS=true** + `data/wallet-network-config.json` all-mainnet → neutralize before any public publish.

## TEST HARNESS NOTES
- Fresh-boot the shim per test run; repeated WS connect/disconnect degrades the single SDK worker (a later loadModel hangs). Kill stray `bare-runtime*/bin/bare` workers between runs.
- Headless smoke test: bun has a global `WebSocket`; a paced WS client against :3458 exercises the whole chain. `bun build <file> --target=bun --outfile=/tmp/x` = fast parse check.
