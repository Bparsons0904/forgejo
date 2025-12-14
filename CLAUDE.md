# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Self-hosted Git service using Forgejo (community fork of Gitea) with PostgreSQL database backend and Traefik reverse proxy for automatic HTTPS. This setup is designed to be deployed on the same server as the waugzee application.

## Architecture

### Core Components
- **Forgejo**: Git service and web interface (port 3000 internal, SSH on port 22 internal)
- **PostgreSQL 15**: Database backend with Alpine Linux base
- **Forgejo Runner**: CI/CD runner with Docker-in-Docker support for Actions workflows
- **Traefik Integration**: Uses external Traefik instance for routing and SSL termination

### Network Configuration
- **traefik** (external): Connects Forgejo to the existing Traefik reverse proxy
- **forgejo-internal**: Private network for Forgejo ↔ database ↔ runner communication
- **SSH Port**: Host port 2222 → Container port 22 (configurable via SSH_PORT)
- **Runner**: Connects to Forgejo via internal network at http://forgejo:3000

### File Structure
- `docker-compose.yml`: Service orchestration with named volumes
- `docker-compose.bind-mounts.yml`: Alternative using bind mounts (recommended for Borg backups)
- `.env`: Environment variables (gitignored, create from .env.example)
- `.env.example`: Template for environment configuration
- `README.md`: User-facing documentation and setup instructions
- `VOLUMES.md`: Detailed volume strategy and backup documentation

## Common Commands

### Initial Setup
```bash
# Create environment file
cp .env.example .env

# Edit configuration
nvim .env

# Start services
docker compose up -d

# View logs
docker compose logs -f
```

### Service Management
```bash
# Check service status
docker compose ps

# Restart specific service
docker compose restart forgejo

# Stop all services
docker compose down

# Pull latest images
docker compose pull

# Rebuild and restart
docker compose up -d --build
```

### Database Operations
```bash
# Access database shell
docker compose exec db psql -U forgejo -d forgejo

# Backup database
docker compose exec db pg_dump -U forgejo forgejo > backup-$(date +%Y%m%d).sql

# Restore database
docker compose exec -T db psql -U forgejo -d forgejo < backup.sql
```

### Maintenance
```bash
# View Forgejo logs
docker compose logs -f forgejo

# View database logs
docker compose logs -f db

# Check resource usage
docker stats forgejo forgejo-db

# Prune old data
docker system prune -a
```

## Environment Variables

Required variables in `.env`:

- `DB_USER`: PostgreSQL username (default: forgejo)
- `DB_PASSWORD`: PostgreSQL password (CHANGE THIS!)
- `DB_NAME`: PostgreSQL database name (default: forgejo)
- `FORGEJO_DOMAIN`: Domain for Forgejo instance (e.g., git.bobparsons.dev)
- `FORGEJO_ROOT_URL`: Full URL with protocol (e.g., https://git.bobparsons.dev)
- `SSH_PORT`: SSH port for Git operations (default: 2222)

Runner configuration (required for CI/CD):
- `GITEA_RUNNER_REGISTRATION_TOKEN`: Token from Forgejo admin panel (Admin > Actions > Runners)
- `GITEA_RUNNER_NAME`: Name for the runner instance (default: main-runner)
- `GITEA_RUNNER_LABELS`: Docker images for workflow jobs (default: ubuntu-latest, docker)

## Traefik Integration

Forgejo uses Docker labels for automatic Traefik discovery:

```yaml
labels:
  - "traefik.enable=true"
  - "traefik.http.routers.forgejo.rule=Host(`${FORGEJO_DOMAIN}`)"
  - "traefik.http.routers.forgejo.entrypoints=http,https"
  - "traefik.http.routers.forgejo.tls=true"
  - "traefik.http.routers.forgejo.tls.certresolver=letsencrypt"
  - "traefik.http.services.forgejo-service.loadbalancer.server.port=3000"
```

This automatically:
- Routes traffic from the specified domain to Forgejo
- Handles HTTP → HTTPS redirect
- Generates and manages SSL certificates via Let's Encrypt
- Load balances to Forgejo's internal port 3000

## SSH Configuration

### Server Side
- Forgejo's SSH server runs on port 22 inside the container
- Mapped to host port 2222 (configurable via SSH_PORT)
- SSH clones use: `ssh://git@git.bobparsons.dev:2222/user/repo.git`

### Client Side Setup
Add to `~/.ssh/config`:
```
Host git.bobparsons.dev
    Port 2222
    User git
```

Then clone normally:
```bash
git clone git@git.bobparsons.dev:username/repo.git
```

## Health Checks

Both services have health checks configured:

### Database:
- **Test**: `pg_isready -U forgejo -d forgejo`
- **Interval**: 10s
- **Timeout**: 5s
- **Retries**: 5
- **Start Period**: 10s

### Forgejo:
- **Test**: `curl -f http://localhost:3000/api/healthz`
- **Interval**: 30s
- **Timeout**: 10s
- **Retries**: 3
- **Start Period**: 30s

### Runner:
- No health check (depends on Forgejo's healthy state)
- Automatically reconnects to Forgejo if connection is lost

## Resource Limits

### Database:
- **Memory Limit**: 512M
- **Memory Reservation**: 256M

### Forgejo:
- **Memory Limit**: 1G
- **Memory Reservation**: 512M

### Runner:
- **Memory Limit**: 2G (needs more for Docker-in-Docker builds)
- **Memory Reservation**: 512M

## Volume Strategy

Two approaches are available:

### Named Volumes (default)
- Data stored in Docker-managed volumes
- Matches waugzee deployment pattern
- Use `docker-compose.yml`

### Bind Mounts (recommended for Borg)
- Data stored in `./data/` directory
- Easier for Borg backups (no Docker commands needed)
- Simpler restore process
- Use `docker-compose.bind-mounts.yml`

**For Borg backups:** Use bind mounts by running:
```bash
docker compose -f docker-compose.bind-mounts.yml up -d
```

Then configure Borg to backup:
- `/path/to/forgejo/data/` - All persistent data
- `/path/to/forgejo/.env` - Configuration with secrets

See `VOLUMES.md` for detailed comparison and migration guides.

## Deployment Workflow

1. **Prepare Environment**: Create and configure `.env` file with secure credentials
2. **Choose Volume Strategy**: Named volumes or bind mounts (see above)
3. **Verify Traefik**: Ensure Traefik network exists and is accessible
4. **Start Services**: Run `docker compose up -d` (or with `-f docker-compose.bind-mounts.yml`)
5. **Initial Setup**: Complete Forgejo installation wizard via web interface
6. **Configure Runner**: Generate token and start runner service
7. **Configure SSH**: Update SSH client config for convenient Git operations
8. **Configure Backups**: Add paths to Borg backup configuration
9. **Test Clone**: Verify both HTTPS and SSH Git operations work correctly

## Backup Strategy

### Database Backup
```bash
# Create backup
docker compose exec db pg_dump -U forgejo forgejo > backup.sql

# Automated backup script
docker compose exec db pg_dump -U forgejo forgejo | gzip > backup-$(date +%Y%m%d-%H%M%S).sql.gz
```

### Data Volume Backup
```bash
# Stop Forgejo to ensure consistency
docker compose stop forgejo

# Backup data volume
docker run --rm \
  -v forgejo_forgejo_data:/data \
  -v $(pwd):/backup \
  alpine tar czf /backup/forgejo-data-$(date +%Y%m%d).tar.gz /data

# Restart Forgejo
docker compose start forgejo
```

## Security Considerations

- **Database Credentials**: Use strong, unique passwords in `.env`
- **Network Isolation**: Database only accessible via forgejo-internal network
- **HTTPS Only**: Traefik enforces HTTPS redirect
- **SSH Key Authentication**: Recommended over password authentication for Git operations
- **Regular Updates**: Keep Forgejo and PostgreSQL images up to date

## Forgejo Actions Runner Setup

The runner is included by default. Follow this process to configure it:

### Initial Setup Sequence

1. **Start Forgejo without runner:**
   ```bash
   docker compose up -d forgejo db
   ```

2. **Complete Forgejo setup:**
   - Navigate to your domain
   - Complete installation wizard
   - Create admin account

3. **Generate runner registration token:**
   - Login as admin
   - Go to: Site Administration > Actions > Runners
   - Click "Create new Runner"
   - Copy the registration token

4. **Add token to environment:**
   ```bash
   # Edit .env
   GITEA_RUNNER_REGISTRATION_TOKEN=your_token_here
   ```

5. **Start the runner:**
   ```bash
   docker compose up -d runner
   ```

6. **Verify in Forgejo UI:**
   - Go to Admin > Actions > Runners
   - Should see "main-runner" listed as online

### Runner Configuration

**Default Labels:**
- `ubuntu-latest:docker://node:20-bookworm` - Ubuntu with Node.js 20
- `docker:docker://docker:dind` - Docker-in-Docker for containerized builds

**Custom Labels:**
Edit `GITEA_RUNNER_LABELS` in `.env` to add more environments:
```bash
GITEA_RUNNER_LABELS=ubuntu-latest:docker://node:20-bookworm,node-18:docker://node:18-alpine,python:docker://python:3.11,docker:docker://docker:dind
```

### Workflow Example

Create `.forgejo/workflows/ci.yml` in your repository:
```yaml
name: CI Pipeline
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
      - name: Install dependencies
        run: npm ci
      - name: Run tests
        run: npm test
      - name: Build
        run: npm run build
```

### Runner Management

**View runner logs:**
```bash
docker compose logs -f runner
```

**Restart runner:**
```bash
docker compose restart runner
```

**Check runner status:**
```bash
docker compose ps runner
```

**Regenerate registration token:**
If you need to re-register the runner:
1. In Forgejo UI, delete the old runner
2. Create a new registration token
3. Update `.env` with new token
4. Restart runner: `docker compose restart runner`

## Important Files

- `docker-compose.yml:1-109`: Complete service definitions with networking, health checks, and runner (named volumes)
- `docker-compose.bind-mounts.yml`: Alternative configuration using bind mounts (recommended for Borg)
- `docker-compose.yml:86-108`: Runner service configuration with Docker-in-Docker support
- `.env.example:1-16`: Environment variable template
- `README.md`: User-facing documentation for setup and maintenance
- `VOLUMES.md`: Volume strategy comparison and backup documentation

## Troubleshooting

### Forgejo won't start
- Check logs: `docker compose logs forgejo`
- Verify database is healthy: `docker compose ps db`
- Ensure Traefik network exists: `docker network ls | grep traefik`

### Database connection errors
- Verify credentials in `.env` match between services
- Check database health: `docker compose exec db pg_isready`
- Review database logs: `docker compose logs db`

### SSH clone fails
- Verify SSH port mapping: `docker compose port forgejo 22`
- Test SSH connection: `ssh -p 2222 git@git.bobparsons.dev`
- Check SSH keys in Forgejo user settings

### Traefik routing issues
- Verify Forgejo is connected to traefik network: `docker network inspect traefik`
- Check Traefik dashboard for router configuration
- Ensure DNS record points to correct server IP

### Runner not connecting
- Check runner logs: `docker compose logs runner`
- Verify registration token is correct in `.env`
- Ensure Forgejo Actions are enabled in admin settings
- Check runner is on forgejo-internal network: `docker network inspect forgejo-internal`
- Restart runner: `docker compose restart runner`

### Runner workflow failures
- Check runner has access to Docker socket: `docker compose exec runner docker ps`
- Verify runner labels match workflow requirements
- Check runner resource limits aren't being hit: `docker stats forgejo-runner`
- Review workflow logs in Forgejo UI under Actions tab

## References

- [Forgejo Official Docs](https://forgejo.org/docs/latest/)
- [Forgejo Docker Installation](https://forgejo.org/docs/latest/admin/installation/docker/)
- [Traefik Docker Provider](https://doc.traefik.io/traefik/providers/docker/)
