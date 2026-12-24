<div align="center">
  <img src="app/static/favicon.svg" width="54" height="54" alt="SimpleTorrent">
  <h1>SimpleTorrent</h1>
  <p><strong>Queue downloads on your home server. Pick up the files from any browser.</strong></p>
  <p>For a Raspberry Pi or a Linux server on your home network.</p>
  <p>
    <a href="https://github.com/art9762/SimpleTorrent/actions/workflows/ci.yml"><img src="https://github.com/art9762/SimpleTorrent/actions/workflows/ci.yml/badge.svg" alt="Checks"></a>
    <img src="https://img.shields.io/badge/Python-3.12-3776ab?logo=python&logoColor=white" alt="Python 3.12">
    <img src="https://img.shields.io/badge/Raspberry_Pi-arm64-c51a4a?logo=raspberrypi&logoColor=white" alt="Raspberry Pi ARM64">
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0-61725f" alt="GPL-3.0"></a>
  </p>
  <p>
    <a href="#quick-start">Quick start</a> ·
    <a href="#magnet-links">Magnet links</a> ·
    <a href="#storage">Storage</a> ·
    <a href="#configuration">Configuration</a> ·
    <a href="#maintenance">Maintenance</a> ·
    <a href="#development">Development</a>
  </p>
</div>

Drop in one or more `.torrent` files or paste a v1 magnet link. Transmission downloads the content to disk on the server, even after you close the tab. Return from a phone or computer to retrieve individual files or the entire download as a ZIP.

[![SimpleTorrent desktop queue with sample transfers and disk usage](docs/interface-desktop.png)](docs/interface-desktop.png)

*The web interface is in Russian. The screenshots use sample data.*

<details>
<summary>See the mobile layout</summary>

<img src="docs/interface-mobile.png" width="320" alt="SimpleTorrent mobile queue with sample transfers">

</details>

## Quick start

Use 64-bit Raspberry Pi OS or Debian with Git, Python 3 for setup, Docker Engine and the Docker Compose plugin. A Pi 4 or 5 with an SSD is a good fit. An SD card also works. Files live on the server's disk.

```bash
git clone https://github.com/art9762/SimpleTorrent.git
cd SimpleTorrent
python3 scripts/setup.py
docker compose up -d --build
hostname -I
```

The [setup script](scripts/setup.py) prompts for a password and creates a private `.env` with separate session and Transmission credentials. To generate a password, use `python3 scripts/setup.py --generate` in place of the interactive command and save the printed password. Setup leaves any existing `.env` untouched.

The first build can take several minutes. Find the Pi's LAN address in the output of `hostname -I`, open `http://<PI-IP>:8080` on the same network and sign in.

1. Upload a torrent file, drag several onto the page or paste a magnet link.
2. Leave the server running. Up to three downloads can run at once.
3. Retrieve a completed file while the rest download, or wait for the whole torrent to finish and download one ZIP.
4. When you need the space back, choose the removal option that deletes the files too.

> [!IMPORTANT]
> Use a trusted LAN. HTTP leaves credentials and files unencrypted in transit. For remote access, use a VPN into your home network. If you publish through a reverse proxy, enable HTTPS and secure cookies. Keep Transmission RPC port `9091` private to the Docker network.

## Working with the queue

- **Track progress.** See transfer speeds, peer counts and estimated time remaining. Search, sort, filter, pause or resume items. The queue, data and speed limits survive restarts.
- **Retrieve files.** Individual files support HTTP Range requests for resuming. ZIP downloads stream without compression or a temporary copy to reduce CPU and disk use. ZIP transfers cannot resume.
- **Switch devices.** The responsive interface has light and dark themes and uses local assets. No CDN, external fonts or frontend build is required.
- **Control access.** Password authentication includes seven-day sessions, CSRF protection and login rate limiting.

## Magnet links

Open the magnet dialog, paste the URI and submit it. SimpleTorrent accepts a v1 `btih` in hexadecimal or Base32. Both encodings of the same hash refer to one download. Each URI can contain up to 4,096 characters and 20 trackers.

While Transmission retrieves metadata, the size is unknown and the entry appears under active downloads unless paused. If peers are unavailable, the wait can be indefinite. You can still pause, resume or remove the item. Files become available as they finish. The archive requires the complete download.

<details>
<summary>Waiting for metadata on desktop and mobile</summary>

![Desktop queue waiting for magnet metadata](docs/magnet-desktop.png)

<img src="docs/magnet-mobile.png" width="320" alt="Dark mobile view while a magnet link waits for metadata">

</details>

## Storage

The default Docker volume is `simpletorrent_torrent-data`. Both services mount it at `/data`.

```text
/data/
  config/                  Transmission queue and settings
  downloads/<info-hash>/   One directory per torrent
```

> [!WARNING]
> `docker compose down` keeps the volume. Adding `-v` deletes the named volume, including the queue and downloaded files.

### Use an external SSD

Mount the drive on the host first. Create a dedicated directory and grant access to the container user and group, both ID 10001.

```bash
sudo mkdir -p /mnt/ssd/simpletorrent/config \
  /mnt/ssd/simpletorrent/downloads
sudo chown -R 10001:10001 /mnt/ssd/simpletorrent
```

Add this line to `.env`.

```dotenv
ST_STORAGE=/mnt/ssd/simpletorrent
```

The path must be absolute and the drive must be mounted before Docker starts. Changing `ST_STORAGE` selects a new location. To migrate existing data, stop both containers first and copy everything under the old `/data`, including `config`, to the new directory. Then run `docker compose up -d`.

### Disk space and removal

The server reserves all remaining bytes for known downloads, including paused items. A magnet link has no known size until metadata arrives. If the queue exceeds free space, the monitor pauses incomplete transfers. It checks every five seconds, so a small amount of data can transfer before a pause. Free up space and resume manually.

Files remain on disk until you delete them. Removing just the queue entry hides the files in the UI. Adding the same torrent again lets Transmission check the existing data.

## Configuration

Edit [the environment settings](.env.example) in your local `.env`. Keep that file out of Git.

| Variable | Purpose and default |
| --- | --- |
| `ST_PASSWORD` | Web password, at least 12 characters |
| `ST_SESSION_SECRET` | Random session signing key, at least 32 characters |
| `ST_RPC_PASSWORD` | Separate random password for Transmission |
| `ST_PORT` | HTTP port, default `8080` |
| `ST_BIND` | Host address, default `0.0.0.0`. Set the LAN IP to narrow the binding. |
| `ST_STORAGE` | Named Docker volume by default, or an absolute host path |
| `ST_RESERVE_MIB` | Free space to keep available, default 256 MiB |
| `ST_SECURE_COOKIE` | Defaults to `false`. Set to `true` with HTTPS. |

**Changing the password.** Update `ST_PASSWORD`, rotate `ST_SESSION_SECRET` to a new random key and run `docker compose up -d`. Rotating the key signs out existing sessions.

**Transfer limits.** In the web settings, zero means unlimited. By default, downloads are unlimited, uploads are capped at 1,024 KiB/s and seeding stops at a ratio of 1.0. Completed files remain available after seeding ends.

**Networking.** Incoming peers use TCP and UDP port `51413`. The app works with LAN access to the web port and outbound connectivity. Forwarding the peer port on your router is optional and can improve peer reachability. Automatic port forwarding is disabled.

## Maintenance

Run these commands from the repository root as needed.

```bash
# Check status and inspect recent logs
docker compose ps
docker compose logs --tail=100

# Stop and restart without removing data
docker compose stop
docker compose start

# Update the code and rebuild
git pull --ff-only
docker compose up -d --build

# Check the API and Transmission on the default port
curl --fail http://localhost:8080/healthz
```

- **Backups.** Stop both containers, back up `.env` securely along with all of `/data`, then restart. For an SSD use the configured directory. For the default volume, locate it with `docker volume inspect simpletorrent_torrent-data`.
- **SSD access errors.** Check directory ownership and permissions for UID 10001.
- **Engine unavailable.** Inspect `docker compose logs transmission`.
- **New items refused.** Check available space, [reserved capacity](#disk-space-and-removal) and the 200-item library limit.

## Development

Use Python 3.12 and Node.js 22 to match [CI](.github/workflows/ci.yml). The server itself runs without npm.

```bash
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements-dev.txt
pytest -q
node --check app/static/app.js
```

For integration tests, install `transmission-daemon` and make sure it is on `PATH`. Tests use a local web seed or a synthetic magnet hash without public torrents.

```bash
ST_INTEGRATION=1 pytest -q tests/test_integration.py
ST_INTEGRATION=1 pytest -q tests/test_integration.py -k magnet
```

For browser tests, start in the repository root.

```bash
cd tests/browser
npm ci
npx playwright install chromium
ST_TEST_PYTHON=../../.venv/bin/python npm test
```

Playwright runs against a local FastAPI instance with a simulated engine. It checks desktop and mobile layouts in light and dark themes without contacting trackers or transferring torrent content.

GitHub Actions also checks API behavior, security, queue recovery and the Compose health endpoint. It builds both container images for `linux/amd64` and `linux/arm64`.

[Architecture and API](docs/development.md) · [Validation notes](docs/validation/2026-10-23-magnet.md) · [Remaining work](docs/REMAINING_WORK.md) · [Contributing](CONTRIBUTING.md)

## Supported formats and limits

- Up to **200 downloads** in the library. Uploaded v1 and hybrid `.torrent` metadata files can be up to **4 MiB** and describe up to **10,000 files**.
- Transmission fetches and parses v1 magnet metadata directly, so the structural preflight checks for uploaded torrent files do not apply to magnets.
- Pure v2 torrents, selective file downloading, multiple user accounts and RSS feeds are outside the current feature set. HTTP retrieval speed depends on server storage and network throughput.

## License

[GNU GPL v3](LICENSE)
