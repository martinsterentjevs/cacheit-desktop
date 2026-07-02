# CacheIt Desktop

Desktop client for a zero-trust, end-to-end encrypted note-taking application.

## Overview

This repo contains the Avalonia desktop client for the CacheIt project. The
client handles per-field AES-256-GCM encryption and decryption locally before
any data leaves the device. Sync is handled via REST pulls triggered by typed
WebSocket nudge signals from the server.

For a full project overview: [CacheIt](https://martinsterentjevs.github.io/cacheit-spec/)

## Stack

- .NET 10
- Avalonia
- Kotlin DSL (build tooling)

## Project Structure

- `src/` — application source
- `tests/` — test suite
- `docs/` — architecture decisions

## Quick Start

```bash
git clone https://github.com/martinsterentjevs/cacheit-desktop.git
cd cacheit-desktop
# requires .NET 10 SDK
dotnet run
```

## Links

- [Contributing](CONTRIBUTING.md)
- [Server repo](https://github.com/martinsterentjevs/cacheit-server)
- [Full project documentation](https://github.com/martinsterentjevs/cacheit-spec)

## License

MIT — see [LICENSE](LICENSE)