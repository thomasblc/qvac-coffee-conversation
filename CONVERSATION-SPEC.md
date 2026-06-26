# Coffee Conversation Mode - Spec & Spike Findings

Working copy of `09-coffee-demo-v2`. The original is the **untouched fallback** (SDK 0.12.2, runs at its own port). All work happens here.

## Goal
1. Bump to SDK **0.13.5** + latest TTS (tts-ggml 0.2.5, EOS fix). DONE (install resolved 0.2.5).
2. Replace Whisper-per-language with **one multilingual Parakeet** -> no "choose your language" prompt.
3. **Conversation mode**: agent speaks, user can talk and interrupt (barge-in), automatic voice detection.

## Spike results (2026-06-22, under Bun 1.3.14, SDK 0.13.5, this Mac)
- **0.1 Bun + 0.13.5 storage:** PASS. Models load + run under Bun, no "Unsupported version: 2". Storage overrides held (`hypercore-storage 3.0.2` etc.).
- **0.2 Parakeet multilingual auto-language:** PASS. `PARAKEET_TDT_0_6B_V3_Q8_0` (modelType `parakeet-transcription`), no language set at load, transcribed EN/FR/IT correctly. Load 44s first time (downloads), 6s warm. CAVEAT: Parakeet does NOT support `metadata:true` and does NOT surface a detected-language label -> need a small language-ID step on the transcript text to pick the reply-translation pair + TTS voice. (`PARAKEET_CTC_0_6B_Q8_0` is English-only; the `TDT_0_6B_V3` is the multilingual one.)
- **0.3 streaming conversation session:** PARTIAL. `transcribeStream({modelId})` streams partial text. VAD/end-of-turn did NOT fire in the raw spike because (a) VAD must be loaded via `vadModelSrc: VAD_SILERO_5_1_2` on the ASR model, and (b) audio must be `f32le`, not int16. Canonical recipe confirmed from the SDK's `examples/voice-assistant/voice-assistant.js`.
- **0.4 tts-ggml 0.2.5 Chatterbox under Bun:** install pulled 0.2.5; Chatterbox-under-Bun already worked on 0.1.4; re-confirm a clean synth at build start.

## Canonical SDK pattern (from examples/voice-assistant/voice-assistant.js)
```
asr = loadModel({ modelSrc: <ASR>, modelConfig: {
  vadModelSrc: VAD_SILERO_5_1_2, audio_format: "f32le", vad_params: VAD_PARAMS, ... } })
session = await transcribeStream({ modelId: asr })
for await (const userTurn of session) {   // each = ONE finalized utterance (VAD-segmented)
  -> LLM completion (stream) -> textToSpeech -> play
}
// mic feed: ffmpeg.stdout -> session.write(chunk)  (Float32 f32le)
```
- The example is HALF-DUPLEX: `if (isSpeaking) return` gates the mic during playback + a post-playback cooldown (avoids speaker tail re-triggering VAD).
- Constants in play: `PARAKEET_TDT_0_6B_V3_Q8_0`, `VAD_SILERO_5_1_2`, `PARAKEET_EOU_120M_V1_*` (dedicated end-of-utterance), `TTS_T3_MULTILINGUAL_CHATTERBOX_Q8_0` + `TTS_S3GEN_MULTILINGUAL_CHATTERBOX`.

## Architecture (browser UI + Bun server)
- **Audio in:** browser mic via Web Audio (`getUserMedia({ echoCancellation:true, noiseSuppression:true, autoGainControl:true })`) -> Float32 frames -> WS -> server `session.write(f32le)`.
- **STT:** one Parakeet TDT v3 + Silero VAD. Session yields per-utterance text. Language-ID the text (small dependency-free heuristic over the supported set; the coffee set is en/es/de/it/fr/...).
- **Turn:** detected lang -> translate X->EN (Bergamot) -> agent LLM (EN) -> translate EN->X -> Chatterbox TTS X (0.2.5) -> stream PCM to browser for playback.
- **Barge-in (the hard part):** keep feeding mic during playback; browser AEC kills the agent's own voice from the mic so VAD only fires on the real user. On a new VAD utterance while speaking -> (a) browser stops playback immediately, (b) server `cancel({requestId})` on the in-flight TTS + LLM, (c) the new utterance becomes the next turn. Fallback toggle: half-duplex gate (SDK example behaviour) if AEC proves unreliable in the room.
- **Languages supported = Parakeet ∩ Bergamot pairs ∩ Chatterbox TTS (en/es/de/it).** Document the matrix; manual override remains as a safety net.

## Open items to confirm at build start
- Confirm Parakeet accepts `vadModelSrc` (voice-assistant uses Whisper+VAD). If not, fallback ASR = `WHISPER_LARGE_V3_TURBO` (multilingual, already used by coffee) + `detect_language:true` + VAD. Either path meets the no-prompt goal.
- Confirm `cancel({requestId})` interrupts an in-flight Chatterbox `textToSpeech` mid-stream.
- Echo behaviour in the real room (the barge-in make-or-break).

## Ports (avoid clash with the 09 fallback)
Original coffee: agent UI 3458 (+ API_PORT). This copy: pick fresh ports (e.g. agent UI 3461, API 3462) in `server.js` before running.
