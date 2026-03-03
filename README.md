# Radio Compliance Logger

Lightweight, web-based audio compliance logging for radio stations. Records broadcast output from Icecast/Shoutcast streams with metadata, silence detection, and instant playback.

## Why?

UK radio stations must retain recordings of all broadcast output (Ofcom: typically 42 days). Existing solutions (Myriad Logging, etc.) are expensive, Windows-only, and overkill for community/internet stations.

Radio Compliance Logger does one thing well: **records your stream and lets you find any moment instantly**.

## Features

- 🎙️ **Stream recording** — records directly from Icecast/Shoutcast (no soundcard needed)
- 📝 **Metadata logging** — song titles, artists, timestamps in searchable database
- 🔇 **Silence detection** — alerts when stream goes dead
- 🔍 **Instant search & playback** — jump to any timestamp, search by song/artist/date
- 📤 **Compliance export** — extract any time range as audio file (for Ofcom/regulator requests)
- 📊 **Dashboard** — recording status, disk usage, uptime, alert history
- 🗄️ **Automatic retention** — configurable rolling window (42 days default)
- 💾 **OPUS encoding** — high quality at fraction of disk space
- 🐳 **Docker ready** — single command deployment
- 🌐 **Web UI** — access from anywhere, no client software needed

## Quick Start

```bash
docker run -d \
  -e STREAM_URL=https://your-icecast:8000/stream \
  -e RETENTION_DAYS=42 \
  -v ./recordings:/data \
  -p 3960:3960 \
  wispayr/radio-compliance-logger
```

## Storage Requirements

At 64kbps OPUS (excellent quality for speech/music logging):
- 1 day = ~690 MB
- 42 days = ~29 GB
- 90 days = ~62 GB

## Architecture

```
Icecast Stream → Recorder Service → OPUS files (hourly segments)
                      ↓
              Metadata Parser → SQLite (timestamps, songs, events)
                      ↓
              Silence Detector → Alert system
                      ↓
              Web UI → Search, playback, export
```

## API

```
GET  /api/status          — recording status, disk usage
GET  /api/search?q=       — search metadata
GET  /api/playback/:ts    — stream audio from timestamp
GET  /api/export?from=&to= — download time range as audio
GET  /api/alerts           — silence/fault alerts
POST /api/config           — update recording settings
```

## License

MIT

## Credits

Built by [WispAyr](https://github.com/WispAyr) / Local Connect
