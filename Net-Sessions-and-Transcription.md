# Net sessions, transcription and search

> These features are on the `dev/transcription` and `dev/search-housekeeping` branches ([PR #2](https://github.com/ruchirguitar/RTLSDR-Airband/pull/2), [PR #3](https://github.com/ruchirguitar/RTLSDR-Airband/pull/3)) until they are merged.

## Net sessions

A net produces a new file every time squelch closes. The engine already leaves the silence out of each file (`process_outputs` in `src/output.cpp` stops writing while squelch is closed), but joining them back to back would hide every change of speaker. **Recordings → Net sessions** finds stretches of transmissions on a date — transmissions separated by less than the "new session after silence of" gap, 60 s by default — and merges each into one file with a short, quiet 880 Hz beep at every join. Originals are never touched.

```
145.400/2026/12/21/
  145.400_Net_20261221_071500.mp3          <- originals, unchanged
  145.400_Net_20261221_071506.mp3
  ...
  sessions/
    145.400_Net_20261221_071500_session_5.mp3   <- merged: 5 transmissions, 4 beeps
    145.400_Net_20261221_071500_session_5.json  <- timing sidecar
```

The JSON sidecar lists every transmission's offset in the merged file (sample-accurate: clips are decoded to measure them, since the engine's VBR MP3s carry no duration header), its length, its source clip and its original timestamp — for lining up a transcript with who spoke when. Merged audio is 16 kHz mono, Whisper's native rate. Session dates and timestamps follow the engine's clock: UTC unless the config sets `localtime = true`.

Two per-output settings on "Record to file" affect what gets merged:
- **End a clip after silence of** (`split_max_idle_time`, engine default 0.5 s). Squelch flutter on a weak signal can split one transmission in two, which puts a beep mid-sentence; 1–2 s avoids that at the cost of occasionally joining a very quick reply onto the previous transmission.
- **Discard blips shorter than** (`split_tx_drop_shorter_than`, new outputs default to 0.3 s). Drops files from a key-up with nothing said. Needs an engine built from current source; older builds ignore the key.

## Transcription

A merged net session can be transcribed with **Transcribe** on its row in Recordings → Net sessions. Each transmission, as listed in the session's timing sidecar, is transcribed on its own, so the transcript follows the radio turns and never runs across a beep:

```
[07:15:00] (en) This is VU2ABC, net control for the morning net. Stations please call in now, over.
[07:15:08] (en) ...
[07:15:16] (hi) ...
```

Outputs sit next to the session: `<session>.transcript.<denoise>.txt` / `.json` (or `.translation.` when translating). The JSON keeps each transmission's original timestamp, offset in the session, detected language and text, plus the speech length and how long the job took on this machine.

It runs locally with [faster-whisper](https://github.com/SYSTRAN/faster-whisper) (int8 on the CPU, one job at a time — Whisper uses every core). After the one-time model download nothing leaves the machine.

Settings, in the Net sessions panel:
- **Speech model** — `small`, `medium`, `large-v3-turbo` (default) or `large-v3`. The first job downloads it (about 0.5 GB up to 3 GB) and shows progress; on a slow connection that can take hours. Downloads are anonymous, which Hugging Face rate-limits.
- **Languages** — codes Whisper may choose between, per transmission (default `en, gu, hi`). Left unrestricted it often labels Gujarati as Marathi or Bengali. Expect English best, Hindi decent, Gujarati weakest.
- **Output** — original language, or translate to English. `large-v3-turbo` was trained without translation data; use `medium` or `large-v3` to translate.
- **Denoise** — `off` / `light` / `strong` (ffmpeg's `afftdn` spectral denoiser), applied only to the copy given to Whisper, never to recordings. It often helps less than expected and strong settings can smear consonants, so **Compare denoise** transcribes a session both ways and shows them side by side.

Whisper can invent a sentence on static or empty audio; the engine's blip filter and Whisper's voice-activity filter reduce this. Treat transcripts as a guide, not a record.

## Search

**Recordings → Search transcripts** finds a word or callsign in every transcribed net, optionally between two dates. Spacing is ignored, so `VU2 2PR` finds `VU22PR` and `VU 22 PR`. Gujarati and Hindi match as typed. Each hit shows the transmission's time, frequency and language:
- **Play** plays just that transmission out of the merged session.
- **Show net** opens that day's sessions.

When a session was transcribed with several denoise settings, each transmission is listed once, from the least-denoised transcript. Only transcribed nets are searched, newest first, up to 200 hits.
