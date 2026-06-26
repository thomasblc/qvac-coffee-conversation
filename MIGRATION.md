# Coffee Demo v2 - migration state + map

Spec: `docs/content/recipes/coffee-demo-v2.md` (source of truth). Runtime: **Bun** (standalone, NOT an npm-workspace member). App dir: `qvac-coffee-assistant/`.

## Done + verified (2026-06-12)

- Cloned `ogad-tether/qvac-runtime-experminents@qvac-coffee-assistant` (commit a39572b, 2026-01-31) into `test/09-coffee-demo-v2/`.
- Bun 1.3.14 installed.
- `@qvac/sdk` bumped `^0.5.0` -> `^0.12.2` in `qvac-coffee-assistant/package.json`. `bun install --ignore-scripts` OK (1059 pkgs). Verified under Bun: loadModel/unloadModel/completion/transcribe/translate/textToSpeech + Chatterbox + Qwen + Bergamot constants all resolve.
- TTS language patch ported: `qvac-coffee-assistant/patch-sdk.mjs` (copied from voice-cloner). Applied: `node_modules/@qvac/sdk/dist/schemas/text-to-speech.js` TTS_LANGUAGES -> 18 codes on disk. Idempotent, re-run after any install.
- Security: upstream committed testnet wallet seeds. `.gitignore` added; `data/wallet-keys.json` + `data/tether-wdk-seed.json` untracked + moved to `test/09-coffee-demo-v2/.local-secrets-backup/` (untracked). MUST regenerate fresh before any run, never commit.

## CRITICAL gotcha: Bun resolves OLDER Holepunch storage deps than the shared cache needs

The shared model cache `~/.qvac/models` is written by the workspace SDK using `hypercore-storage 3.0.2` (a "version 2" on-disk corestore format). `bun install` of `@qvac/sdk` resolved OLDER transitive storage deps (hypercore-storage 2.4.1, corestore 7.7.0, hypercore 11.22.2, hyperbee 2.26.5), which CANNOT read that format: any model already in the cache fails to load with `Failed to load model: Unsupported version: 2 - you should probably upgrade your dependencies`. (Observed: FR->EN loaded but EN->FR failed, because their cached blobs were written at different format versions.)

FIX (in `qvac-coffee-assistant/package.json`): pin the Holepunch storage stack to the workspace versions via `overrides`, then `bun install`:
```json
"overrides": { "hypercore-storage": "3.0.2", "corestore": "7.10.0", "hypercore": "11.33.1", "hyperbee": "2.27.3" }
```
Any new bare-SDK-under-Bun project that shares `~/.qvac` must do this. Also: a zombie SDK worker holding the corestore lock surfaces as `File descriptor could not be locked` (kill `*worker.js` processes).

## SDK 0.12.2 migration map (the mechanical part)

The whole SDK surface is 7 files, all already importing the unified `@qvac/sdk`. No modular packages, no hallucinated APIs. Changes needed:

| Concern | Old (0.5.0) | New (0.12.2) |
|---|---|---|
| LLM modelType | `modelType: "llm"` (4 sites) | `modelType: "llamacpp-completion"` |
| LLM model | manual GGUF path in `models/Qwen3-4B-Instruct-2507-Q8_0.gguf` | constant `QWEN3_4B_INST_Q4_K_M` (auto-downloads to ~/.qvac/models) |
| STT model | `WHISPER_LARGE_3` (REMOVED in 0.12.2) | per-source-language base: `WHISPER_BASE_Q8_0` (en), `WHISPER_FRENCH_BASE_Q8_0`, `WHISPER_ITALIAN_BASE_Q8_0`, `WHISPER_SPANISH_TINY_Q8_0`, `WHISPER_GERMAN_BASE_Q8_0`, `WHISPER_PORTUGUESE_BASE_Q8_0`, `WHISPER_RUSSIAN_BASE_Q8_0`, `WHISPER_JAPANESE_BASE_Q8_0`, `WHISPER_NORWEGIAN_TINY` ... (Whisper language is load-time, one model per source language) |
| TTS engine | `TTS_PIPER_*_ONNX` (EN+ES only, REMOVED) | Chatterbox GGML: `TTS_T3_MULTILINGUAL_CHATTERBOX_Q8_0.src` + `s3genModelSrc: TTS_S3GEN_MULTILINGUAL_CHATTERBOX.src`, `ttsEngine:"chatterbox"`, `language`, `referenceAudioSrc`, `useGPU:true` (load-time language+ref) |
| Translate | (EN+ES localized, may bypass NMT) | Bergamot `translate({modelId,text,modelType:"nmt",stream:false})` -> `await .text`, strip `^>>[a-z]{2,3}<<`. Pivot non-EN<->non-EN via `modelConfig.pivotModel` |

Authoritative shapes: `test/07-voice-cloner/server.js` (ensureWhisper / ensureNmt / ensureTts / transcribe / textToSpeech). Validate against `node_modules/@qvac/sdk/dist/examples/`.

### The 7 files to migrate

1. `examples/coffee-voice-control.ts` (CLI) - loadModel x3 (882 whisper, 901 llm, 924 tts), transcribe 612, textToSpeech 348/376
2. `examples/agent-ui-server.ts` (agent UI) - loadModel, transcribe 1008, textToSpeech 318
3. `qvac-agent/qvac-server.ts` (voice-first UI) - transcribe 985
4. `qvac-agent/qvac-agent.ts` - completion 753
5. `agent/index.ts` - FSM ReAct loop (LLM)
6. `examples/filler-speech.ts` - textToSpeech 742
7. `examples/test-harness.ts` - loadModel 34

## VERIFIED on the coffee SDK (2026-06-12, French e2e voice path, no payment code touched)

The whole multilingual voice chain runs on the coffee app's bun-installed SDK 0.12.2 + the TTS patch, all models reused from the shared `~/.qvac` cache:
- **Whisper FR STT**: transcribed a `say`-generated French order correctly ("Je voudrais un grand latte d'avoine...").
- **Bergamot EN<->FR translate**: "...three dollars." -> "...ce seront trois dollars." (after the storage-dep fix).
- **Chatterbox FR TTS**: synthesized French with a default neutral reference clip (macOS `say` -> 16k wav in `assets/default-voice-fr.16k.wav`). Closed-loop: re-transcribing the output returns the correct French sentence. CONFIRMED two known behaviors to handle in the wiring: output is **24 kHz** (createWavHeader default is 22050 -> pass 24000) and Chatterbox **appends ~14s of trailing noise** -> port the voice-cloner `trimSpeech`.
- **Qwen3-4B LLM**: loads from cache (reused, modelType `llamacpp-completion`).

So the migration is now WIRING verified-good calls, not discovery. The synth/transcribe CALL SITES are unchanged (same `textToSpeech({modelId,text,inputType,stream})` -> `await .buffer`, same `transcribe({modelId,audioChunk})`); only the LOADED model + the wav rate/trim + the language plumbing change. The WDK payment code stays untouched (per Thomas: don't touch it, test wallet last).

### agent-ui-server.ts exact edit points (main UI)
- imports (top): add patch import BEFORE @qvac/sdk; swap `WHISPER_LARGE_3` + `TTS_PIPER_*` -> per-lang Whisper + `TTS_T3_MULTILINGUAL_CHATTERBOX_Q8_0` + `TTS_S3GEN_MULTILINGUAL_CHATTERBOX` + `QWEN3_4B_INST_Q4_K_M`
- `getVoiceConfig` (137-176): replace Piper config with Chatterbox (ttsEngine/language/s3genModelSrc/referenceAudioSrc), widen `language` type from `"en"|"es"` to the lang registry
- loadModel: 738 whisper (per-lang src + `language`), 758 llm (`QWEN3_4B_INST_Q4_K_M` + `"llamacpp-completion"`), 781 tts (Chatterbox shape)
- `createWavHeader` (184): call with 24000 at line 327; duration calc 350 (22050->24000); add trimSpeech before wrapping
- same pattern in `examples/coffee-voice-control.ts` (882/901/924) and `qvac-agent/qvac-server.ts`

## Pending (next session, needs model downloads + testnet)

- Migrate the 7 files per the map; re-test each feature (FSM agent, tool calls, WDK payments, 3 UIs, CLI, voice, QR).
- Multilingual Chatterbox wiring: language selector -> STT(X) -> Bergamot X->EN -> agent EN -> EN->X -> Chatterbox TTS(X). Default neutral reference clip (no cloning). Patch must run before SDK import in every server entrypoint.
- Live reasoning panel (Qwen3 captureThinking + reasoning_budget), collapsible toggle.
- Regenerate fresh testnet wallet (scripts/generate-wallet.ts), keep gitignored.
- Model downloads on first load: Qwen3-4B (~3-4GB), Chatterbox multilingual GGML (multi-GB), per-language Whisper. HARDWARE GATE before loading (this machine M5 Max 36GB = OK; Chatterbox crashed an 8GB Mac).
- e2e: spoken non-EN/ES order -> voice reply same language -> testnet USDt payment -> inline QR. Then session doc + worklog.

## Run (once migrated)

```bash
cd qvac-coffee-assistant && node patch-sdk.mjs   # unlock TTS langs (re-run after install)
bun run scripts/generate-wallet.ts               # fresh testnet keys (gitignored)
bun run demo                                      # qvac + qvac-api + wallet (concurrently)
# or the UI:  bun run ui    /  CLI: bun run dev
```
