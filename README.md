# Forgejo Docker Setup

Self-hosted Git service using Forgejo with Traefik reverse proxy and PostgreSQL database.

## Prerequisites

- Docker and Docker Compose installed
- Traefik reverse proxy running with external `traefik` network
- DNS record pointing to your server
- Borg backup configured for Docker volume backups

## Quick Start

1. **Create environment file:**
   ```bash
   cp .env.example .env
   ```

2. **Configure environment variables:**
   Edit `.env` and set:
   - `DB_PASSWORD` - Strong database password
   - `FORGEJO_DOMAIN` - Your domain (e.g., `git.example.com`)
   - `FORGEJO_ROOT_URL` - Full URL (e.g., `https://git.example.com`)
   - `SSH_PORT` - SSH port for Git operations (default: 2222)
   - Leave `GITEA_RUNNER_REGISTRATION_TOKEN` empty for now (see Runner Setup below)

3. **Ensure Traefik network exists:**
   ```bash
   docker network create traefik
   ```

4. **Start services (without runner initially):**
   ```bash
   # Start only Forgejo and database first
   docker compose up -d forgejo db
   ```

5. **Complete initial setup:**
   - Navigate to your domain and complete the setup wizard
   - Create an admin account
   - Enable Actions in Site Administration > Actions (if not already enabled)

6. **Configure the runner (after initial setup):**
   - In Forgejo web UI, go to: Admin Settings > Actions > Runners
   - Click "Create new Runner" and copy the registration token
   - Add the token to `.env` as `GITEA_RUNNER_REGISTRATION_TOKEN`
   - Start the runner: `docker compose up -d runner`

## SSH Configuration

Forgejo's SSH service is exposed on port 2222 (configurable via `SSH_PORT` in `.env`).

### Clone via SSH:
```bash
git clone ssh://git@git.example.com:2222/username/repo.git
```

### Configure SSH client:
Add to `~/.ssh/config`:
```
Host git.example.com
    Port 2222
    User git
```

Then clone normally:
```bash
git clone git@git.example.com:username/repo.git
```

## Initial Setup

1. Navigate to your Forgejo domain
2. Complete the installation wizard
3. Create an admin account
4. Configure any additional settings

## Management

### View logs:
```bash
docker compose logs -f forgejo
```

### Restart services:
```bash
docker compose restart
```

### Stop services:
```bash
docker compose down
```

### Backup:

This service uses Docker named volumes for data persistence. Backups are handled via Borg, which is configured to backup Docker volumes.

The following volumes are backed up:
- `forgejo_data` - Forgejo repositories and configuration
- `postgres_data` - PostgreSQL database
- `runner_data` - Runner configuration and cache

Manual backup commands (if needed):
```bash
# Backup database to SQL file
docker compose exec db pg_dump -U forgejo forgejo > backup.sql

# Backup Forgejo data volume
docker run --rm \
  -v forgejo_data:/data \
  -v $(pwd):/backup \
  alpine tar czf /backup/forgejo-data-$(date +%Y%m%d).tar.gz /data
```

## Forgejo Actions Runner

The runner is included by default for CI/CD workflows. It must be configured after initial Forgejo setup.

### Runner Setup Process

1. **Complete Forgejo initial setup** (see Quick Start above)

2. **Generate registration token:**
   - Login as admin
   - Navigate to: Site Administration > Actions > Runners
   - Click "Create new Runner"
   - Copy the registration token

3. **Configure runner:**
   ```bash
   # Edit .env and add the token
   nano .env
   # Set: GITEA_RUNNER_REGISTRATION_TOKEN=your_token_here
   ```

4. **Start the runner:**
   ```bash
   docker compose up -d runner
   ```

5. **Verify runner is connected:**
   - Go back to Admin Settings > Actions > Runners
   - You should see "main-runner" listed as online

### Customizing Runner Labels

Edit `GITEA_RUNNER_LABELS` in `.env` to support different environments:

```bash
# Default: Ubuntu with Node.js 20 and Docker-in-Docker
GITEA_RUNNER_LABELS=ubuntu-latest:docker://node:20-bookworm,docker:docker://docker:dind

# Add more environments:
GITEA_RUNNER_LABELS=ubuntu-latest:docker://node:20-bookworm,node-18:docker://node:18-alpine,docker:docker://docker:dind
```

### Using Actions in Repositories

Create `.forgejo/workflows/` or `.gitea/workflows/` in your repository with workflow YAML files:

```yaml
name: CI
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run tests
        run: npm test
```

## Architecture

- **Forgejo**: Git service (port 3000 internal)
- **PostgreSQL**: Database backend
- **Forgejo Runner**: CI/CD runner with Docker-in-Docker support
- **Traefik**: Reverse proxy with automatic HTTPS
- **Networks**:
  - `traefik` (external): Routes traffic from Traefik
  - `forgejo-internal`: Private network for Forgejo ↔ DB ↔ Runner communication

## Troubleshooting

### Check service health:
```bash
docker compose ps
```

### Database connection issues:
```bash
docker compose logs db
```

### Traefik routing issues:
```bash
docker compose logs forgejo
# Check Traefik dashboard at traefik.bobparsons.dev
```

## References

- [Forgejo Documentation](https://forgejo.org/docs/latest/)
- [Forgejo Docker Installation](https://forgejo.org/docs/latest/admin/installation/docker/)
