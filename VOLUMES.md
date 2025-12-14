# Volume and Data Persistence Strategy

This document explains data persistence options for the Forgejo deployment.

## Current Setup: Named Volumes

The default `docker-compose.yml` uses **named Docker volumes**:

```yaml
volumes:
  forgejo_data:
  postgres_data:
  runner_data:
```

### Where is the data stored?

On Linux: `/var/lib/docker/volumes/forgejo_<volume_name>/_data`

Example:
- `/var/lib/docker/volumes/forgejo_forgejo_data/_data`
- `/var/lib/docker/volumes/forgejo_postgres_data/_data`
- `/var/lib/docker/volumes/forgejo_runner_data/_data`

### Persistence Guarantees

Named volumes are persistent across:
- ✅ Container restarts (`docker compose restart`)
- ✅ Container recreation (`docker compose up -d` after code changes)
- ✅ System reboots
- ✅ Docker daemon restarts
- ✅ `docker compose down` (unless you use `-v` flag)

Data is ONLY deleted when you explicitly:
- Run `docker compose down -v` (removes volumes)
- Run `docker volume rm forgejo_forgejo_data`
- Manually delete from `/var/lib/docker/volumes/`

## Alternative: Bind Mounts

Use `docker-compose.bind-mounts.yml` if you prefer data in your project directory.

### Advantages of Bind Mounts

1. **Visible Data**: Data lives in `./data/` directory
2. **Easy Backups**: Use standard tools (tar, rsync, etc.)
3. **Easy Migration**: Just copy the `data/` directory
4. **Direct Access**: Can inspect/modify files without Docker commands

### Using Bind Mounts

```bash
# Use the bind mount version
docker compose -f docker-compose.bind-mounts.yml up -d

# Data will be in:
# ./data/postgres/
# ./data/forgejo/
# ./data/runner/
```

### Important: Permissions

When using bind mounts, you may need to set permissions:

```bash
# Create data directories with correct ownership
mkdir -p data/{postgres,forgejo,runner}
sudo chown -R 1000:1000 data/forgejo data/runner
sudo chown -R 999:999 data/postgres  # Postgres uses UID 999 in Alpine
```

## Working with Borg Backups

### With Bind Mounts (Recommended)

Borg can backup the data directory directly:

```bash
# Your Borg backup will include:
/path/to/forgejo/data/          # All persistent data
/path/to/forgejo/.env           # Configuration with secrets
/path/to/forgejo/docker-compose.bind-mounts.yml  # Optional: deployment config
```

### Restoring from Borg with Bind Mounts

```bash
# Extract from Borg
cd /path/to/forgejo
borg extract /path/to/repo::archive-name

# Fix permissions
sudo chown -R 1000:1000 data/forgejo data/runner
sudo chown -R 999:999 data/postgres

# Start services
docker compose -f docker-compose.bind-mounts.yml up -d
```

### With Named Volumes

If using named volumes, include these paths in Borg:

```bash
# Requires Borg to run as root or with Docker socket access
/var/lib/docker/volumes/forgejo_forgejo_data/_data/
/var/lib/docker/volumes/forgejo_postgres_data/_data/
/var/lib/docker/volumes/forgejo_runner_data/_data/
```

## Migration Between Servers

### With Bind Mounts (Simplest)

```bash
# On old server - use Borg extract or simple tar
tar czf forgejo-complete.tar.gz data/ .env docker-compose.bind-mounts.yml

# Copy to new server
scp forgejo-complete.tar.gz user@new-server:/opt/

# On new server
cd /opt
tar xzf forgejo-complete.tar.gz
sudo chown -R 1000:1000 data/forgejo data/runner
sudo chown -R 999:999 data/postgres
docker network create traefik  # If doesn't exist
docker compose -f docker-compose.bind-mounts.yml up -d
```

### With Named Volumes

Requires extracting from Borg backup of Docker volumes, then importing into new named volumes on the new server.

## Recommendation for Borg Backups

Since you're using **Borg for backups**, bind mounts are recommended:

### Use Bind Mounts (docker-compose.bind-mounts.yml)

**Why:**
- ✅ Borg can backup the `./data/` directory directly
- ✅ No Docker commands needed for Borg to access data
- ✅ Simpler restore process (just extract and start containers)
- ✅ Easier to verify backup contents without Docker
- ✅ Consistent with filesystem-based backup tools

**Setup:**
```bash
# Use bind mounts version
ln -sf docker-compose.bind-mounts.yml docker-compose.yml

# Or explicitly use it
docker compose -f docker-compose.bind-mounts.yml up -d
```

**For Borg:**
```bash
# Add to Borg backup paths:
/path/to/forgejo/data/          # All data (forgejo, postgres, runner)
/path/to/forgejo/.env           # Configuration (contains secrets!)
```

### Named Volumes Alternative

If you prefer named volumes (matching waugzee pattern):
- Borg can still backup `/var/lib/docker/volumes/forgejo_*/`
- But requires running Borg with root/sudo access
- More complex to restore (need Docker volume commands)
- Harder to inspect/verify backup contents

**For Borg with named volumes:**
```bash
# Add to Borg backup paths (requires root):
/var/lib/docker/volumes/forgejo_forgejo_data/_data/
/var/lib/docker/volumes/forgejo_postgres_data/_data/
/var/lib/docker/volumes/forgejo_runner_data/_data/
/path/to/forgejo/.env
```

## Switching Between Approaches

### From Named Volumes to Bind Mounts

```bash
# Export data from named volumes
docker compose up -d
docker run --rm -v forgejo_forgejo_data:/source -v $(pwd)/data/forgejo:/dest alpine sh -c "cp -a /source/. /dest/"
docker run --rm -v forgejo_runner_data:/source -v $(pwd)/data/runner:/dest alpine sh -c "cp -a /source/. /dest/"
docker compose exec db pg_dump -U forgejo forgejo > backup.sql
docker compose down

# Create bind mount directories
mkdir -p data/postgres
sudo chown -R 999:999 data/postgres

# Import database
docker compose -f docker-compose.bind-mounts.yml up -d db
cat backup.sql | docker compose -f docker-compose.bind-mounts.yml exec -T db psql -U forgejo -d forgejo

# Start all services with bind mounts
docker compose -f docker-compose.bind-mounts.yml up -d

# Clean up old named volumes (optional, after verifying everything works)
docker volume rm forgejo_forgejo_data forgejo_postgres_data forgejo_runner_data
```

### From Bind Mounts to Named Volumes

```bash
# Backup current data
tar czf data-backup.tar.gz data/

# Start with named volumes
docker compose up -d

# Copy data into named volumes
docker run --rm -v $(pwd)/data/forgejo:/source -v forgejo_forgejo_data:/dest alpine sh -c "cp -a /source/. /dest/"
docker run --rm -v $(pwd)/data/runner:/source -v forgejo_runner_data:/dest alpine sh -c "cp -a /source/. /dest/"
docker compose exec -T db psql -U forgejo -d forgejo < data/postgres/dump.sql

# Restart to ensure everything works
docker compose restart
```

## Volume Inspection Commands

```bash
# List all volumes
docker volume ls

# Inspect a specific volume
docker volume inspect forgejo_forgejo_data

# Check volume size
docker system df -v

# Browse volume contents
docker run --rm -it -v forgejo_forgejo_data:/data alpine sh
# (inside container) ls -la /data
```
