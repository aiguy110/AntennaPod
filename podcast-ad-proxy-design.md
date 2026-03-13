# Podcast Ad-Removal Proxy — Design Document

## Overview

A self-hosted HTTP proxy server that sits between a podcast client (AntennaPod) and
upstream podcast RSS feeds/CDNs. It rewrites RSS feeds so that episode audio URLs
point at the proxy. When the client requests an episode, the proxy serves a version
with ads removed. No modifications to the podcast client are required.

The operator is the sole user. A single-user, single-process design is acceptable.
Target hardware: local machine with 32 GB RAM and an NVIDIA RTX 3080 (12 GB VRAM),
made externally accessible via port forwarding.

---

## High-Level Architecture

```
AntennaPod
  │
  │  GET /feed?url=https://realpodcast.com/feed.rss
  ├──────────────────────────────────────────────────► Proxy (RSS handler)
  │                                                         │
  │                                                         │ fetches upstream feed
  │                                                         │ rewrites enclosure URLs
  │                                                         ◄─────────────────────────
  │  ◄── modified RSS XML ──────────────────────────────────┤
  │
  │  GET /episode?url=https://cdn.realpodcast.com/ep1.mp3
  ├──────────────────────────────────────────────────► Proxy (episode handler)
  │                                                         │
  │                                                         │ if episode ready: serve it
  │                                                         │ if not ready: HTTP 202,
  │                                                         │   enqueue download+process
  │  ◄── 202 Accepted OR audio file ───────────────────────┤
```

---

## Component Overview

1. **RSS Handler** — rewrites feeds on the fly
2. **Episode Handler** — serves processed episodes or returns 202 and enqueues work
3. **Preprocessing Pipeline** — download → fingerprint-match → cut → store
4. **Background Scheduler** — periodically re-fetches known feeds to discover new episodes
5. **Fingerprint DB** — stores ad signatures computed during the offline phase
6. **Episode Store** — stores fully processed audio files on disk

---

## RSS Handler

**Endpoint:** `GET /feed?url=<upstream_feed_url>`

**Behavior:**
1. Fetch the upstream RSS XML (with caching; respect `ETag`/`Last-Modified`).
2. Parse the XML and rewrite every episode audio URL to point at the proxy:
   - `<enclosure url="...">` → `<enclosure url="http://proxy/episode?url=<original_url>" length="<new_size>" type="audio/mpeg">`
   - `<media:content url="...">` → same substitution
   - `<itunes:duration>` → rewrite if episode has been processed, otherwise leave original
3. For episodes that have been fully processed, rewrite `length` and `itunes:duration`
   with the actual post-processing values from the Episode Store.
4. For unprocessed episodes, leave the original `length` and `itunes:duration`. The
   client will self-correct duration after download (AntennaPod re-reads duration from
   the file via `MediaMetadataRetriever` after download).
5. Record the feed URL in the known-feeds registry so the background scheduler can
   poll it.
6. Return the modified XML with `Content-Type: application/rss+xml`.

**Known-feeds registry:** A simple SQLite table:
```sql
CREATE TABLE known_feeds (
    url TEXT PRIMARY KEY,
    last_fetched_at INTEGER,  -- unix timestamp
    last_modified TEXT,       -- upstream Last-Modified header
    etag TEXT
);
```

---

## Episode Handler

**Endpoint:** `GET /episode?url=<upstream_audio_url>`

**On request:**
- Look up `url` in the Episode Store.
- **If processed file exists on disk:**
  - Serve it with correct `Content-Length`, `Content-Type`, `Accept-Ranges: bytes`.
  - Support `Range` request headers for resume capability (read slice from file, return
    `206 Partial Content`).
- **If not ready (not yet downloaded or still processing):**
  - Enqueue the episode for download+processing (idempotent; ignore if already queued).
  - Return `HTTP 202 Accepted` with body `{"status": "processing"}`.
  - AntennaPod will show a download error. The user retries manually once processing
    completes (typically minutes later for a 1h episode).

**Episode Store schema:**
```sql
CREATE TABLE episodes (
    url TEXT PRIMARY KEY,          -- upstream audio URL (canonical key)
    feed_url TEXT,
    status TEXT,                   -- 'queued' | 'processing' | 'ready' | 'error'
    original_duration_sec REAL,
    processed_duration_sec REAL,
    processed_size_bytes INTEGER,
    processed_file_path TEXT,      -- absolute path on disk
    queued_at INTEGER,
    processed_at INTEGER,
    error_message TEXT
);
```

---

## Preprocessing Pipeline (Offline / Background)

This runs for each episode that needs processing. It is compute-heavy and runs
asynchronously. The online serving phase (episode handler) only serves already-
processed files.

### Step 1: Download

Download the upstream audio file to a temp path using a standard HTTP client.
Respect the upstream `Content-Type`; decode to PCM internally for analysis.
Typical formats: MP3, AAC, Ogg Vorbis. Use `ffmpeg` (subprocess) or `pydub`/`librosa`
for decoding.

### Step 2: Whisper Transcription

Run OpenAI Whisper (offline, open-weight) on the decoded audio to get word-level
timestamps.

- **Model choice:** `whisper-large-v3` on GPU. Fits easily in 12 GB VRAM (~3 GB used).
  Runs at ~20–50× real-time on the RTX 3080, so a 1h episode transcribes in 1–3 minutes.
- **Output:** A list of `{start_sec, end_sec, text}` segments.
- Use `faster-whisper` with `device="cuda"` and `compute_type="float16"` for best GPU
  throughput.

### Step 3: LLM Ad Detection

Send the transcript (with timestamps) to an LLM and ask it to identify ad segments.

**Prompt template (system):**
```
You are analyzing a podcast transcript to identify advertisements and sponsorship
segments. Given a timestamped transcript, return a JSON array of ad segments.
Each element: {"start_sec": float, "end_sec": float, "description": str}.
Only mark segments you are confident are ads. Do not mark brief host sponsor
mentions (<15s). Ads are typically 30–120s.
When in doubt about where an ad starts or ends, use generous (wider) boundaries —
it is better to include a second or two of non-ad audio at the edges than to cut
into real content. Return only the JSON array, no other text.
```

**Model:** Run a local LLM via `ollama`. The RTX 3080's 12 GB VRAM fits Llama 3 8B at
full precision or a 32B model at 4-bit quantization (Q4_K_M ~20 GB — fits in system RAM
with GPU offloading of most layers). Llama 3 8B at full precision is the recommended
default: fast, fits entirely in VRAM, and capable enough for ad detection. The
transcript for a 1h episode is typically 8,000–15,000 tokens.

**Output:** List of `{start_sec, end_sec}` ad windows. No automatic padding is applied
— cuts are made at exactly the timestamps the LLM returns. Conservative/generous
timestamps from the LLM are preferred over tight ones (see cutting policy below).

### Step 4: Ad Fingerprinting

For each identified ad segment, compute audio fingerprints for storage. These will be
used in the online phase to re-detect the same ad in future episodes.

See **Fingerprinting Algorithm** section below.

Store fingerprints in the Fingerprint DB (see below).

### Step 5: Audio Cutting (ffmpeg)

Cut the ad segments out of the audio and insert a short audible tone at each seam so
the listener knows content was removed. The tone is a 0.3s 880 Hz sine wave with a
short fade-in and fade-out, generated inline by ffmpeg.

**Cutting policy:** Cuts are made at the exact timestamps returned by the LLM or
fingerprint matcher, with no automatic padding. The LLM prompt instructs it to be
generous (i.e., err toward including a second or two of ad rather than cutting real
content). A few seconds of ad audio at the seam is acceptable; clipping real content
is not.

**ffmpeg filter graph construction:** Build the filter graph programmatically in Python
based on the list of keep-segments. For each seam between segments, interpose the tone.

Example for two keep-segments `[0, 45.0]` and `[108.5, end]`:

```bash
ffmpeg -i input.mp3 \
  -f lavfi -i "sine=frequency=880:duration=0.3" \
  -filter_complex "
    [1:a]afade=t=in:d=0.05,afade=t=out:st=0.25:d=0.05[tone];
    [0:a]atrim=start=0:end=45.0,asetpts=PTS-STARTPTS[s0];
    [0:a]atrim=start=108.5,asetpts=PTS-STARTPTS[s1];
    [s0][tone][s1]concat=n=3:v=0:a=1[out]
  " \
  -map "[out]" -q:a 2 output.mp3
```

For N keep-segments there are N-1 tone insertions. Build the filter string in a loop.
The `[1:a]` tone source is reused for all seams by splitting it: add
`[tone]asplit=N[tone0][tone1]...[toneN]` when there are multiple seams.

Use `atrim` + `concat` for sample-accurate cuts (stream copy is not possible with
filter graphs). Re-encode with `-q:a 2` (VBR ~190 kbps). On the RTX 3080 host, CPU
re-encoding of 1h of MP3 takes approximately 30–60 seconds.

**Output:** Processed file written to the episode store directory. Record the final
file size and duration in the `episodes` table with `status = 'ready'`.

Delete the temp (unprocessed) audio file to save disk space.

---

## Fingerprinting Algorithm

Used to detect previously-seen ads in new episodes without re-running Whisper+LLM.

### Motivation

The same ad often appears across multiple episodes. After the first episode identifies
an ad via Whisper+LLM, subsequent episodes containing the same ad can be detected
in seconds using fingerprint matching.

### Offline: Computing Fingerprints for a Known Ad Segment

For each ad segment `[start_sec, end_sec]` from Step 3:

1. **Decode to mono PCM** at 11025 Hz (sufficient for speech fingerprinting, reduces
   compute). Use `librosa.load(path, sr=11025, mono=True, offset=start_sec,
   duration=end_sec - start_sec)`. No edge trimming — fingerprint the full segment as
   identified.

3. **Compute spectrogram:**
   ```python
   import numpy as np
   import librosa

   S = np.abs(librosa.stft(audio, n_fft=1024, hop_length=128, window='hann'))
   # Result: (frequency_bins × time_frames), each frame = ~11.6ms at 11025 Hz
   ```

4. **Pick spectral peaks (constellation map):**
   - Divide the frequency axis into 6 logarithmic bands spanning ~300 Hz to 5500 Hz.
   - In each band × each time frame, keep only the local maximum if it is above the
     median energy of that band by a threshold (e.g., 1.5×). This gives a sparse set of
     `(time_frame, freq_bin)` peak points.
   - Target density: ~3–5 peaks per time frame on average.

5. **Generate hash pairs:**
   For each anchor peak `(t1, f1)`, pair it with up to 5 "fan-out" peaks `(t2, f2)`
   where `t2 ∈ [t1 + 2, t1 + 12]` frames (roughly 23ms–140ms ahead):

   ```python
   hash_val = (f1 & 0x3FF) << 22 | (f2 & 0x3FF) << 12 | ((t2 - t1) & 0x3FF)
   # Packs anchor_freq (10 bits), target_freq (10 bits), delta_t (10 bits) → 30-bit int
   ```

6. **Store in Fingerprint DB:**
   ```sql
   INSERT INTO fingerprints (hash, ad_id, anchor_time_frames, ad_start_sec, ad_end_sec)
   VALUES (?, ?, ?, ?, ?);
   ```
   `anchor_time_frames` is `t1` relative to the start of the ad segment (not the
   episode). This enables computing the current position within the ad during matching.

**Storage estimate:** A 60s ad yields ~15,000–20,000 hash entries at ~20 bytes each ≈
~350 KB per ad. A library of 200 unique ads ≈ ~70 MB, easily fits in RAM for fast
lookups.

### Fingerprint DB Schema

```sql
CREATE TABLE ads (
    id INTEGER PRIMARY KEY,
    description TEXT,
    duration_sec REAL,
    first_seen_episode_url TEXT,
    created_at INTEGER
);

CREATE TABLE fingerprints (
    hash INTEGER NOT NULL,        -- 30-bit packed value
    ad_id INTEGER NOT NULL REFERENCES ads(id),
    anchor_time_frames INTEGER,   -- frame index within the ad (relative to ad start)
    ad_start_sec REAL,            -- ad start in the episode it was discovered in
    ad_end_sec REAL
);

CREATE INDEX idx_fingerprints_hash ON fingerprints(hash);
```

### Online: Matching Fingerprints in a New Episode

Run this as Step 2b in the pipeline, before falling back to Whisper if no known ads
are found.

1. Decode the full episode to mono 11025 Hz PCM.
2. Compute spectrogram + constellation map (same parameters as above).
3. Generate hash pairs for every anchor peak in the episode.
4. For each hash `h` at episode time `t_episode`:
   - Look up `h` in the fingerprint DB → get `(ad_id, anchor_time_frames, ad_start_sec, ad_end_sec)`.
   - Compute `time_delta = t_episode - anchor_time_frames`.
   - Increment `votes[(ad_id, time_delta)]`.
5. After processing all frames, collect `(ad_id, time_delta)` pairs with `votes > 10`.
6. For each winning match:
   - `ad_start_in_episode = time_delta * frame_duration_sec`
   - `ad_end_in_episode = ad_start_in_episode + known_ad_duration`
   - Add to the list of segments to cut.
7. For any remaining episode regions not covered by fingerprint matches, fall back to
   Whisper + LLM (Step 2/3) on just those regions to detect novel ads.
8. Compute fingerprints for any newly discovered ads and add to the DB.

**Matching is fast:** Hash table lookups are O(1). Processing a 1h episode at 11025 Hz
takes approximately 2–5 seconds.

---

## Background Scheduler

Periodically polls known feeds to discover new episodes and pre-process them.

- **Poll interval:** Every 1 hour (configurable).
- For each known feed URL:
  1. Fetch the RSS feed (use `If-None-Match`/`If-Modified-Since` headers).
  2. Extract all episode audio URLs.
  3. For each URL not already in the `episodes` table: insert with `status = 'queued'`.
- A worker loop picks up `status = 'queued'` episodes and runs the full preprocessing
  pipeline on them one at a time (sequential to avoid GPU memory contention).
- New episodes typically appear hours before anyone tries to download them, so
  pre-processing should usually complete before the client requests the file.

---

## HTTP Serving Details

### Response for a ready episode

```
HTTP/1.1 200 OK
Content-Type: audio/mpeg
Content-Length: <exact bytes of processed file>
Accept-Ranges: bytes
Content-Disposition: attachment; filename="episode.mp3"
```

Serve the file from disk using standard file I/O. Buffer size 64 KB.

### Range request support (for AntennaPod resume)

```
HTTP/1.1 206 Partial Content
Content-Type: audio/mpeg
Content-Range: bytes <start>-<end>/<total>
Content-Length: <end - start + 1>
```

Seek to `start` byte in the processed file and serve `end - start + 1` bytes.
This is straightforward since the processed file is fully on disk before any serving.

### Response when episode is not ready

```
HTTP/1.1 202 Accepted
Content-Type: application/json

{"status": "processing", "message": "Episode queued for processing. Retry in a few minutes."}
```

AntennaPod will treat this as a download failure. The user retries manually.
The episode will be in the queue and processing; it will typically be ready within
3–8 minutes (dominated by Whisper large-v3 on GPU at ~20–50× real-time).

---

## Tech Stack

| Component | Choice | Rationale |
|---|---|---|
| Language | Python 3.11+ | Fast prototyping, good audio/ML library ecosystem |
| HTTP server | FastAPI + uvicorn | Async, easy range request handling |
| RSS parsing/rewriting | `feedparser` + `lxml` | Robust namespace handling |
| HTTP client | `httpx` (async) | Async upstream fetching |
| Audio decode/encode | `ffmpeg` (subprocess) | Handles all podcast formats |
| Whisper | `faster-whisper` with `device="cuda"`, `compute_type="float16"` | GPU-accelerated, large-v3 fits in 12 GB VRAM |
| LLM (ad detection) | `ollama` with Llama 3 8B (fits entirely in VRAM) | Local, fast, no API cost |
| Spectrogram / peaks | `librosa` + `numpy` | Standard, well-documented |
| Database | SQLite (WAL mode) | Zero-ops, sufficient for single user |
| Process/task queue | Simple SQLite-backed queue + background thread | Avoids Redis/Celery complexity for single-user |
| Deployment | systemd service or Docker | Straightforward on local machine |

---

## File Layout

```
podcast-proxy/
├── proxy/
│   ├── main.py            # FastAPI app, routes
│   ├── rss.py             # RSS fetch + rewrite
│   ├── episode.py         # Episode serve endpoint
│   ├── pipeline.py        # Full preprocessing pipeline
│   ├── fingerprint.py     # Fingerprint compute + match
│   ├── scheduler.py       # Background feed poller + work queue
│   ├── db.py              # SQLite schema + queries
│   └── config.py          # Settings (base URL, paths, model choice, etc.)
├── data/
│   ├── proxy.db           # SQLite database
│   └── episodes/          # Processed audio files (e.g., sha256(url).mp3)
├── requirements.txt
└── README.md
```

**`config.py` key settings:**
- `BASE_URL` — the proxy's externally reachable URL (e.g., `http://192.168.1.50:8000`),
  used to construct rewritten enclosure URLs in the RSS feed
- `DATA_DIR` — path to the `data/` directory
- `WHISPER_MODEL` — `"large-v3"` (default); `"medium"` or `"base"` as fallbacks
- `WHISPER_DEVICE` — `"cuda"` (default) or `"cpu"`
- `LLM_BACKEND` — `"ollama"` (default) or `"anthropic"` or `"openai"`
- `OLLAMA_MODEL` — `"llama3"` (default)
- `POLL_INTERVAL_SEC` — background scheduler interval

---

## Data Flow Summary

```
[Background, slow]
known feed URL
  → fetch RSS → extract episode URLs → insert 'queued' rows
  → worker picks up queued episode
  → download audio (temp file)
  → run fingerprint matcher → find known ads (fast, seconds)
  → for unknown regions: run Whisper → run LLM → get ad timestamps
  → compute + store fingerprints for new ads
  → ffmpeg cut → write processed file → update row to 'ready'
  → delete temp file

[Foreground, fast]
GET /feed?url=X
  → fetch + rewrite RSS (enclosure URLs + metadata for ready episodes)
  → return XML

GET /episode?url=Y
  → if status='ready': serve file (support Range)
  → else: return 202, enqueue if not already queued
```

---

## Key Edge Cases

- **Same ad, re-encoded differently across feeds:** Constellation map fingerprinting is
  robust to MP3 re-encoding at similar bitrates. Fingerprints are based on spectral peak
  positions, not raw sample values. Minor re-encodes will not affect matching.
- **Ad at start/end of episode:** Whisper+LLM handles detection robustly. The LLM
  prompt instructs conservative (generous) boundaries, so a small amount of ad audio
  at the seam is expected and acceptable.
- **Episode download fails:** Set `status = 'error'` with message. The scheduler will
  not retry automatically; the next client request for that episode will re-enqueue it.
- **Disk space:** Processed episodes are significantly smaller than originals (ads
  removed, plus lossy re-encode). Monitor `data/episodes/`. Old episodes can be deleted
  safely; they will be re-processed on next request.
- **Feed URL canonicalization:** Strip tracking query params from episode URLs before
  using as DB keys to avoid duplicate processing of the same audio file.
