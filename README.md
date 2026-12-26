# Homelab guide

Copy-paste files for the [BenchZero Labs homelab guide](https://benchzerolabs.com/homelab/):
one folder per chapter, numbered in guide order. Each folder goes with its
post, which explains every line.

Chapters appear here as their posts are published. Chapters without anything
to copy (like the prologue) don't have a folder.

| Chapter | Post |
| --- | --- |
| [02-first-app-docker](02-first-app-docker/) | [Your first app: install it, or run it in a container](https://benchzerolabs.com/homelab/first-app-docker/) |
| [03-docker-compose](03-docker-compose/) | [Apps that come back after a restart](https://benchzerolabs.com/homelab/docker-compose/) |
| [05-stack-manager](05-stack-manager/) | [A control panel for your apps](https://benchzerolabs.com/homelab/stack-manager/) |
| [06-own-photos](06-own-photos/) | [Your own photos and videos](https://benchzerolabs.com/homelab/own-photos/) |

## Using it

```bash
git clone https://github.com/BenchZero-Labs/homelab-guide.git
cd homelab-guide/<chapter folder>
cp .env.example .env   # then edit .env
docker compose up -d
```

Tested on Linux with Docker and rootless Podman. Settings and passwords go in
`.env`, which is never committed; each folder has a `.env.example` showing
what's needed.

## Licence

MIT + No Claude (MITNC-1.0), see `LICENSE`. This makes the files source-available rather than open source: anyone can use, change and share them under MIT-style terms except Anthropic and its affiliates.
