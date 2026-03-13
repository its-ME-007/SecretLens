# Docker Deployment Guide

## Overview

This guide provides instructions for building and deploying the Cloud Key Rotation Engine using Docker.

## Files Included

- **Dockerfile** — Development image with hot-reload support
- **Dockerfile.prod** — Optimized production multi-stage build
- **docker-compose.yml** — Development orchestration with auto-reload
- **docker-compose.prod.yml** — Production stack with nginx, PostgreSQL, and resource limits
- **.dockerignore** — Excludes unnecessary files from build context
- **.env.example** — Template for environment variables

## Prerequisites

- Docker 20.10+ ([Install Docker](https://docs.docker.com/get-docker/))
- Docker Compose 2.0+ ([Install Docker Compose](https://docs.docker.com/compose/install/))
- Environment variables configured (see Configuration section)

## Quick Start — Development

1. **Copy environment template:**
   ```bash
   cp .env.example .env
   ```

2. **Edit `.env` with your configuration:**
   ```bash
   nano .env  # or use your preferred editor
   ```

3. **Build and start development stack:**
   ```bash
   docker-compose up --build
   ```

4. **Access the application:**
   - API: http://localhost:8000
   - API Docs: http://localhost:8000/docs
   - Health Check: http://localhost:8000/health

5. **View logs:**
   ```bash
   docker-compose logs -f rotation-engine
   ```

## Production Deployment

### 1. Build Production Image

```bash
docker build -f Dockerfile.prod -t rotation-engine:latest .
```

Or with a version tag:
```bash
docker build -f Dockerfile.prod -t rotation-engine:1.0.0 .
```

### 2. Configure Environment

```bash
cp .env.example .env.prod
# Edit .env.prod with production values
nano .env.prod
```

**Important production settings:**
- Set strong `DB_PASSWORD`
- Use HTTPS URLs for `SUPABASE_URL`, `CORS_ORIGINS`
- Generate a secure `SECRET_KEY`
- Set `LOG_LEVEL=info` or `warning` (avoid `debug` in production)

### 3. Deploy with Docker Compose

```bash
docker-compose -f docker-compose.prod.yml --env-file .env.prod up -d
```

### 4. Verify Deployment

```bash
# Check service status
docker-compose -f docker-compose.prod.yml ps

# View logs
docker-compose -f docker-compose.prod.yml logs -f rotation-engine

# Test health endpoint
curl http://localhost:8000/health
```

## Docker Commands Reference

### Development (docker-compose.yml)

```bash
# Start services
docker-compose up

# Start in background
docker-compose up -d

# Rebuild the image
docker-compose up --build

# View logs
docker-compose logs -f rotation-engine

# Stop services
docker-compose down

# Remove volumes (clear DB)
docker-compose down -v
```

### Production (docker-compose.prod.yml)

```bash
# Start services
docker-compose -f docker-compose.prod.yml --env-file .env.prod up -d

# View logs
docker-compose -f docker-compose.prod.yml logs -f rotation-engine

# Scale workers (if needed)
docker-compose -f docker-compose.prod.yml up -d --scale rotation-engine=3

# Stop services
docker-compose -f docker-compose.prod.yml down

# Clean up (remove volumes - WARNING: deletes DB data)
docker-compose -f docker-compose.prod.yml down -v
```

## Configuration

### Environment Variables

Key environment variables required for both development and production:

| Variable | Description | Example |
|----------|-------------|---------|
| `DATABASE_URL` | PostgreSQL connection string | `postgresql://user:pass@db:5432/db` |
| `AWS_ACCESS_KEY_ID` | AWS IAM access key | Your AWS access key |
| `AWS_SECRET_ACCESS_KEY` | AWS IAM secret key | Your AWS secret key |
| `AWS_REGION` | AWS region | `us-east-1` |
| `SUPABASE_URL` | Supabase project URL | `https://project.supabase.co` |
| `SUPABASE_KEY` | Supabase anon key | Your Supabase key |
| `SECRET_KEY` | FastAPI secret for JWT | Generate with `openssl rand -hex 32` |
| `CORS_ORIGINS` | Allowed CORS origins | `http://localhost:3000` |
| `LOG_LEVEL` | Logging level | `debug`, `info`, `warning`, `error` |

### Database

**Development:** Uses embedded PostgreSQL in docker-compose
**Production:** Persistent PostgreSQL volume with backups recommended

To backup PostgreSQL data:
```bash
docker-compose -f docker-compose.prod.yml exec db pg_dump -U postgres rotation_engine > backup.sql
```

## Image Details

### Development Image (Dockerfile)

- **Base:** `python:3.11-slim`
- **Size:** ~600MB
- **Features:**
  - Hot-reload with Uvicorn
  - Full development dependencies
  - Volume mounts for code changes
  - Port: 8000

### Production Image (Dockerfile.prod)

- **Base:** `python:3.11-slim`
- **Size:** ~400MB (optimized)
- **Features:**
  - Multi-stage build (builder + runtime)
  - Gunicorn + Uvicorn workers (4 workers)
  - Non-root user (`appuser`)
  - Resource limits (2GB RAM, 2CPU)
  - Health checks
  - Port: 8000

### Production Stack (docker-compose.prod.yml)

Services:
1. **rotation-engine** — FastAPI application
2. **db** — PostgreSQL 15 Alps
3. **nginx** — Reverse proxy (optional)

## Security Best Practices

1. **Use `.env` files:**
   ```bash
   # Never commit .env to git
   echo ".env" >> .gitignore
   ```

2. **Generate strong secrets:**
   ```bash
   openssl rand -hex 32  # For SECRET_KEY
   ```

3. **Restrict container resources:**
   - Production compose already has limits (2GB RAM, 2CPU)
   - Adjust in `docker-compose.prod.yml` as needed

4. **Run as non-root:**
   - Production image uses `appuser` (uid: 1000)

5. **Enable HTTPS:**
   - Configure nginx with SSL certificates
   - Update `CORS_ORIGINS` to use `https://`

## Troubleshooting

### Container won't start
```bash
# Check logs
docker-compose logs rotation-engine

# Verify environment variables
docker-compose config
```

### Database connection errors
```bash
# Check database service
docker-compose exec db psql -U postgres -l

# Verify DATABASE_URL
echo $DATABASE_URL
```

### High memory usage
```bash
# Check container stats
docker stats rotation-engine

# Reduce workers in Dockerfile.prod or limit in compose
```

### Port already in use
```bash
# Change port in docker-compose: 8001:8000
# Or kill existing process:
lsof -i :8000  # Find process
kill -9 <PID>   # Kill process
```

## Scaling

For production scaling:

```bash
# With multiple workers (gunicorn handles load balancing)
docker-compose -f docker-compose.prod.yml up -d --scale rotation-engine=3

# With orchestration (Kubernetes example)
kubectl apply -f k8s/deployment.yaml
```

## Logs and Monitoring

### View logs
```bash
# All services
docker-compose logs

# Specific service
docker-compose logs rotation-engine

# Follow logs
docker-compose logs -f rotation-engine

# Last 100 lines
docker-compose logs --tail=100
```

### Health checks
```bash
# Manual health check
curl http://localhost:8000/health

# View failed health checks
docker inspect --format='{{json .State.Health}}' <container_id>
```

## Next Steps

1. Customize `nginx.conf` for your domain
2. Set up SSL certificates (Let's Encrypt recommended)
3. Configure database backups
4. Set up monitoring (Prometheus, DataDog, etc.)
5. Enable application logging aggregation (ELK, Splunk)

## Support

For issues or questions:
- Check Docker logs: `docker-compose logs`
- Review application logs in `/app/logs`
- Consult FastAPI documentation: https://fastapi.tiangolo.com
- Docker documentation: https://docs.docker.com
