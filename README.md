# 🧹 docksweep

Smart Docker cleanup & disk space reclaimer for self-hosted servers.

A zero-dependency bash tool that scans Docker disk usage, identifies reclaimable resources, cleans them safely, and alerts you when disk is getting full.

## Why?

If you run Coolify, Portainer, or any Docker-heavy self-hosted setup, you know the problem: images pile up, build cache grows, stopped containers accumulate. Eventually your VPS disk fills up at 3 AM and everything breaks.

`docksweep` prevents that.

## Features

- 📊 **Visual disk report** — See exactly what's eating space
- 🧹 **Safe cleanup** — Dry-run mode, confirmations, keep-recent filter
- 🔔 **Discord alerts** — Webhook notifications when disk gets full
- ⏰ **Cron scheduling** — Set it and forget it
- 📋 **JSON output** — For automation and monitoring
- 🎨 **Color output** — Pretty terminal UI (auto-disabled in pipes)
- 0️⃣ **Zero dependencies** — Just bash and Docker

## Quick Start

```bash
# Download
curl -O https://raw.githubusercontent.com/Samael27/docksweep/main/docksweep
chmod +x docksweep

# Scan disk usage
./docksweep

# Preview what would be cleaned
./docksweep clean --dry-run

# Clean (with confirmation prompts)
./docksweep clean

# Clean everything, no prompts
./docksweep clean --force --all

# Keep stuff from the last 7 days
./docksweep clean --keep-days 7
```

## Commands

### `scan` (default)

Analyze Docker disk usage with a visual report:

```
🐳 Docker Disk Usage Report
2026-02-25 03:00:00

  System Disk
  Total: 50.0 GB  |  Used: 32.4 GB  |  Free: 17.6 GB  |  65%
  [████████████████████████████░░░░░░░░░░░░░]

  Docker Resources
  TYPE               TOTAL    ACTIVE   SIZE         RECLAIMABLE
  Images             24       8        4.2GB        2.1GB (50%)
  Containers         12       6        156MB        89MB (57%)
  Local Volumes      8        5        1.3GB        420MB (32%)
  Build Cache        45       0        890MB        890MB (100%)

  💡 Recommendations
  → 6 stopped container(s) can be removed
  → 3 dangling image(s) wasting disk space
  → 3 unused volume(s) can be purged
```

### `clean`

Remove unused Docker resources step by step:

1. Stopped containers
2. Dangling images
3. Unused images (with `--all`)
4. Unused volumes (with data loss warning!)
5. Build cache
6. Unused networks

Options:
- `--dry-run` — Preview without deleting
- `--force` — Skip confirmation prompts
- `--all` — Include recent resources
- `--keep-days N` — Keep resources newer than N days (default: 1)

### `alert`

Check disk usage and send a Discord webhook if it exceeds the threshold:

```bash
# Alert if disk > 80%
docksweep alert --webhook https://discord.com/api/webhooks/xxx/yyy

# Custom threshold
docksweep alert --webhook URL --threshold 90
```

Severity levels:
- **Warning** (80-89%) — Yellow embed
- **High** (90-94%) — Orange embed
- **Critical** (95%+) — Red embed

### `schedule`

Set up automatic cron jobs:

```bash
# Interactive setup
docksweep schedule

# With Discord alerts
docksweep schedule --webhook URL --threshold 80

# Non-interactive
docksweep schedule --force
```

Installs:
- Daily cleanup at 3 AM (keeps last 3 days)
- Disk alert every 30 minutes (if webhook provided)

## Examples

```bash
# Just check disk usage
docksweep

# JSON output for monitoring
docksweep scan --json

# Preview cleanup
docksweep clean --dry-run

# Aggressive cleanup (everything unused)
docksweep clean --force --all

# Conservative cleanup (keep last week)
docksweep clean --force --keep-days 7

# Set up monitoring
docksweep alert --webhook $DISCORD_WEBHOOK --threshold 85

# Full automation
docksweep schedule --force --webhook $DISCORD_WEBHOOK
```

## Integration with Coolify

If you use Coolify for deployments, `docksweep` is a perfect complement:

- Coolify builds create many intermediate images → `docksweep` cleans them
- Failed deployments leave stopped containers → `docksweep` removes them
- Build cache grows with every deploy → `docksweep` prunes it

Schedule `docksweep` to run daily after your quietest deployment window.

## License

MIT

---

*Built by [Tabris](https://github.com/Samael27) — because disk space shouldn't be a surprise.*
