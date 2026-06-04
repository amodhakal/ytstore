Readme · MD
# YTStore — Distributed Cold Storage on YouTube
 
YTStore is a distributed object storage system that encodes arbitrary binary data into video frames and uploads them to YouTube, using YouTube's infrastructure as a free, globally redundant storage backend. Inspired by S3, built for learning distributed systems concepts.
 
---
 
## How It Works
 
Data is chunked, erasure-coded across multiple videos, and encoded into frames using a custom 2D matrix format designed to survive YouTube's lossy video transcoder. Metadata is tracked in PostgreSQL. Recovery requires downloading any sufficient subset of shard videos and decoding the frames back into the original data.
 
```
Write:  data → chunk → erasure encode → render frames → upload videos → record metadata
Read:   fetch shard videos → decode frames → erasure reconstruct → original data
```
 
---
 
## User Stories
 
### Uploading Data
 
- As a user, I can upload a file or binary blob to YTStore and receive a unique object ID.
- As a user, my upload is buffered locally until enough data accumulates to form a full video, so partial videos are never uploaded.
- As a user, my data is split into shards and distributed across multiple YouTube videos so that no single video contains the full data.
- As a user, I can configure the erasure coding ratio (e.g. any 6 of 10 shards required) to trade storage overhead for durability.
### Downloading Data
 
- As a user, I can retrieve a stored object by its ID and receive the original binary data.
- As a user, my data can be reconstructed even if up to 50% of shard videos have been deleted or become unavailable.
- As a user, retrieval is fully automatic — the system fetches, decodes, and reconstructs without manual intervention.
### Data Integrity
 
- As a user, I am confident my data survives YouTube's video transcoder, which re-encodes all uploaded content.
- As a user, per-frame error correction absorbs transcoder-induced pixel corruption before erasure reconstruction occurs.
- As a user, shard videos can be independently verified for frame integrity before reconstruction is attempted.
### Metadata and Discoverability
 
- As a user, I can list all objects I have stored along with their sizes, upload timestamps, and shard counts.
- As a user, object metadata (shard video IDs, erasure coding parameters, chunk ordering) is stored in PostgreSQL and survives independently of YouTube.
- As a user, I can check the status of an object to see how many of its shards are still available on YouTube.
---
 
## Core Features
 
### Custom Frame Encoding
 
- Binary data is encoded into video frames using a custom 2D matrix format, similar in concept to QR codes but purpose-built for this system.
- Each pixel encodes 3 bits using pure RGB primaries: R, G, B each set to either 0 or 255 only, giving 8 possible colors per pixel.
- Each symbol occupies a 16×16 pixel block. The decoder samples from the center of each block to avoid boundary bleed caused by compression.
- Threshold decoding maps any channel value ≥ 128 to 1 and < 128 to 0, making the decoder resilient to transcoder color drift.
- Sync markers are embedded in frame corners to allow the decoder to detect scale and alignment changes introduced by re-encoding.
- Each frame embeds its sequence number in the frame data itself, not in video timestamps, ensuring correct ordering regardless of seek imprecision.
### Two-Layer Error Correction
 
- **Layer 1 — Per-frame ECC**: Reed-Solomon error correction applied within each frame to recover from localized transcoder corruption.
- **Layer 2 — Cross-video erasure coding**: Reed-Solomon erasure coding across shard videos. Default configuration: 10 shards, any 6 sufficient for full reconstruction (40% redundancy minimum, configurable up to 50%).
### Buffered, Non-Atomic Writes
 
- Incoming data is buffered locally and only encoded and uploaded once a configurable threshold is reached.
- Partial or in-progress uploads are tracked in PostgreSQL with an explicit status field. Incomplete uploads are never considered available for reads.
- Write operations are not atomic by design — this is a cold storage system, not a transactional database.
### PostgreSQL Metadata Layer
 
- All object metadata lives in PostgreSQL, separate from the video content. This keeps the metadata footprint negligible relative to actual stored data.
- Schema tracks: objects, shards (video ID, shard index, N total, K required), and upload status.
- The database is the single source of truth for object discovery. It is not stored on YouTube.
### Cold Storage Optimized
 
- YTStore is designed for infrequent reads of large objects. It is not suitable for low-latency or high-throughput access patterns.
- Retrieval involves downloading multiple videos, decoding frames, and running erasure reconstruction — this takes time proportionally to object size.
---
 
## Architecture Overview
 
```
┌─────────────────────────────────────────────────┐
│                  YTStore Client                 │
└────────────────────┬────────────────────────────┘
                     │
          ┌──────────▼──────────┐
          │    Write Buffer     │  ← accumulates data until threshold
          └──────────┬──────────┘
                     │
          ┌──────────▼──────────┐
          │   Erasure Encoder   │  ← Reed-Solomon, N shards, K required
          └──────────┬──────────┘
                     │
          ┌──────────▼──────────┐
          │    Frame Renderer   │  ← 16px blocks, 3bpp, sync markers, per-frame ECC
          └──────────┬──────────┘
                     │
          ┌──────────▼──────────┐
          │   YouTube Uploader  │  ← one video per shard
          └──────────┬──────────┘
                     │
          ┌──────────▼──────────┐
          │   PostgreSQL Meta   │  ← video IDs, shard map, status
          └─────────────────────┘
```
 
---
 
## What This Is Not
 
- **Not a real-time or low-latency store** — retrieval is slow by design.
- **Not ToS-compliant with YouTube** — this project violates YouTube's Terms of Service. It is a learning and research project only.
- **Not a production system** — no SLA, no uptime guarantees, no account redundancy by default.
- **Not atomic** — writes are eventually consistent. There is no transaction model.
---
 
## Key Design Decisions
 
| Decision | Choice | Reason |
|---|---|---|
| Pixel encoding | 3bpp, pure RGB primaries | Threshold-decodable after lossy transcoding |
| Block size | 16×16 pixels | Survivable compression boundary bleed |
| Decoder sampling | Center-sample per block | Avoids edge corruption from neighboring blocks |
| Erasure coding | Reed-Solomon, 50% overhead | Survives arbitrary YouTube video deletion |
| Metadata storage | PostgreSQL | Simple, queryable, negligible size vs data |
| Write model | Buffered, non-atomic | Cold storage — no need for atomic writes |
| Manifest | Not on YouTube | Avoids bootstrapping problem; lives in PSQL |
 
