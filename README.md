English | [中文](README.zh-CN.md)

# DeepSeek ASR to Markdown

A single HTML file that turns a batch of audio recordings into one merged Markdown transcript inside your browser. Double-click to open, paste your own DeepSeek API Key, pick files, and export. No installation, no build step, no dependencies, no external scripts, fonts or CDNs, and no local server: the page opens straight from disk and loads without network access, and only the transcription request itself leaves your machine.

## Quick start

1. Double-click `deepseekasr2md.html` in Chrome or Edge. It opens as a `file://` page.
2. Paste your DeepSeek API Key into the field at the top and confirm it. The key lives only in this page's memory.
3. Drag audio files onto the drop area, or click **Choose files** / **Choose folder**. One batch can contain many files.
4. Click **Start**.
5. Check the result in the preview, then click **Save md**. **Copy** puts the same Markdown on the clipboard.

You can cancel a running batch at any time; segments that already finished are kept and can still be exported. Per row you can retry a file (only its failed segments are sent again), view the raw API response (redacted), or remove it.

## Requirements

- Chrome or Edge (any current Chromium-based browser). Opening the file directly from disk works; no local web server is needed.
- In Firefox or Safari transcription still works, but saving falls back to a normal browser download instead of a Save dialog.

## Supported input formats

`wav` · `mp3` · `m4a` · `aac` · `ogg` · `opus` · `flac` · `webm`

**Not supported: `amr`, `wma`, `3gp`.** Browsers cannot decode these formats and the API does not accept them either, so convert them to mp3 or wav first. Such files are rejected up front: no request is sent and no charge is incurred.

## How the audio is prepared

Every input is decoded and re-encoded; the original file is never uploaded:

- mixed down to mono (a stereo source is averaged rather than only its left channel being read),
- resampled to 16 kHz, 16-bit PCM WAV,
- cut into segments of about 110 s and never longer than 118 s; cuts prefer quiet passages, and the last two segments are balanced so a run does not end with a very short fragment (170 s becomes 85 + 85, not 110 + 60).

Each segment is sent as its own request. By default four requests run at a time; this can be set from 1 to 10 in Settings. Silence-based cutting can be switched off, in which case segments are cut at fixed lengths.

## API limits

The endpoint accepts one audio file per request:

- at most 120 s of audio,
- at most 8 MiB,
- 16-bit PCM WAV or Ogg Opus.

The tool enforces this itself (110 s target, 118 s hard cap, about 3.5 MB per segment and never more than 3.78 MB), so you do not have to prepare files to these limits.

## Local limits

- An individual file must be ≤ 500 MB and ≤ 180 minutes. Anything larger or longer is rejected before upload.
- A file longer than 60 minutes triggers a memory usage estimate warning before it is processed.

## Capacity and cost

| Recording | Requests (segments) | Audio uploaded (16 kHz mono WAV) | Estimated cost at ¥0.39/h | At list price ¥0.78/h |
|---|---|---|---|---|
| 10 min | 6 | 19.2 MB | ¥0.065 | ¥0.13 |
| 30 min | 17 | 57.6 MB | ¥0.20 | ¥0.39 |
| 60 min | 33 | 115.2 MB | ¥0.39 | ¥0.78 |
| 120 min | 66 | 230.4 MB | ¥0.78 | ¥1.56 |

Segment counts are approximate because cut points move inside the allowed window. Upload bandwidth is usually the limiting factor: 16 kHz mono audio is 1.92 MB per minute, so a two-hour recording moves about 230 MB upstream.

Billing follows the `duration_ms` that the API returns for each segment, rounded up to the next whole second and summed:

`cost = Σ ceil(duration_ms / 1000) seconds × unit price ÷ 3600`

The default unit price is ¥0.39 per hour (a limited-time 50% discount; the list price is ¥0.78 per hour). You can change the unit price in Settings. Amounts shown in the page and in the exported document are estimates — the DeepSeek bill prevails. Segments that had to be cut outside a quiet passage carry a 0.2 s overlap, which the service also bills; the cost line notes when a figure includes an estimate or an overlap.

## Output

- One Markdown document for the whole batch, written in the order you added the files. Concurrency changes the completion order, never the document order.
- Each file gets a heading with its name, size, duration, how it was processed and its status, followed by its text.
- Files that failed are still written into the document, with the reason instead of text. A file where some segments failed is marked accordingly and the missing segment numbers are named.
- The output filename can be set freely (Chinese characters, spaces and brackets are fine). Leave it empty to auto-name: `<audio name>_transcript.md` for a single file, `Transcript_YYYYMMDD_HHMMSS.md` for several (in the Chinese UI: `<audio name>_转写.md` and `转写记录_YYYYMMDD_HHMMSS.md`). User-supplied names and audio filenames are never translated.
- Options: hide the metadata block (leaving only heading and text), add a UTF-8 BOM for older Notepad versions, and protect original formatting (a zero-width space is inserted at the start of lines that would otherwise be read as Markdown headings or rules). Long single-paragraph results are wrapped at sentence boundaries for readability; the words themselves are not changed.
- A segment with no speech produces "No speech detected (likely silence or music)" but counts as a successful file — and is still billed by the service.

## Privacy and security

- The API Key is held in a JavaScript variable for the current page session only. It is never written to localStorage, cookies, IndexedDB, the preview, the logs or the exported Markdown, and it is gone when you refresh or close the page.
- After you confirm the key, the field shows only a mask with the last four characters and the key length, with a 3-second reveal button. There is no one-click copy of the plaintext.
- Audio is uploaded to `https://api.deepseek.com` (`POST /v1/tools/asr`). That host is the only network destination: no CDN, no analytics, no external fonts, no third-party scripts.
- Each upload carries a fixed neutral filename (`segment_001.wav`, `segment_002.wav`, …). Original filenames, folder paths and other metadata are not sent; they stay on your machine and in your own Markdown.
- If you choose a folder, the page can see the names of files in that folder; only the files you add are read and uploaded.
- The header carries a permanent notice showing the host that will receive the audio. Use the tool on a device you trust.

## Interface language

The interface is Chinese or English; Chinese is the default. The button in the top right shows the other language and switches immediately, without reloading. Labels, placeholders, table headers, statuses, logs, messages and the Markdown template (including auto-generated filenames) all follow the selected language. Your audio filenames, transcript text and any output filename you typed are never translated.

The choice is remembered in localStorage. If storage is unavailable, the switch still works for the current session and the page tells you the setting is session-only.

## Self-test

Append `?mock=1` to the page address (for example `deepseekasr2md.html?mock=1`) to run the built-in test stub. The page then executes 21 assertions against an in-page mock and prints a pass/fail summary. No real request is made and no quota is consumed. Open the page normally for real transcription.

## Troubleshooting

| Symptom | Meaning and what to do |
|---|---|
| 401 | The key is invalid or has no access. Re-enter it; the field keeps what you typed so you can correct it. |
| 402 | The account balance is insufficient. Top up on the DeepSeek platform and retry. |
| 408 | The upload did not complete within the 10-minute window. Check your upstream bandwidth or use shorter audio; this is not retried. |
| 413 | A segment exceeded 8 MiB. This should not happen (segments are capped at 3.78 MB); the segment size is logged so the case can be reported. |
| 429 | Too many concurrent requests on the account. The tool backs off and retries automatically, up to three times. |
| 503 / 504 | The service is busy or a recognition attempt timed out. Both are retried automatically with backoff, up to three times; if they persist, try again later. |
| Requests blocked | A corporate proxy or gateway is likely intercepting `multipart/form-data`. Retry on a direct connection; there is no fallback channel. |
| `amr` / `wma` / `3gp` | The browser cannot decode the format. Convert to mp3 or wav first. |
| Key missing | **Start** stays disabled until a key is configured. |

## Sharing and deployment

The tool is one self-contained HTML file. It contains no credentials, audio or configuration, so it can be copied, mailed or published as-is; every recipient supplies their own API Key. There is nothing to install and nothing to run server-side.

## Not included

Streaming transcription, language selection (the service detects 21 languages automatically), speaker separation, timestamps or per-sentence timing, and any CLI or server-side variant.
