# Deployment Quick Start

## 5-Minute Setup

### Development (Local)
```bash
# 1. Setup environment
cp .env.example .env

# 2. Start everything
docker-compose up --build

# 3. Access the app
open http://localhost:8000/docs
```

### Production (Server)

```bash
# 1. Clone and setup
git clone <your-repo> && cd cloud-engine
cp .env.example .env.prod

# 2. Configure production environment
nano .env.prod
# Required: DATABASE_URL, AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY, SUPABASE_URL, SECRET_KEY

# 3. Deploy
docker-compose -f docker-compose.prod.yml --env-file .env.prod up -d

# 4. Verify
curl http://localhost:8000/health
docker-compose -f docker-compose.prod.yml logs -f rotation-engine
```

## Common Commands

```bash
# Development
docker-compose up -d              # Start
docker-compose down                # Stop  
docker-compose logs -f             # Watch logs

# Production
docker-compose -f docker-compose.prod.yml --env-file .env.prod up -d      # Start
docker-compose -f docker-compose.prod.yml down                              # Stop
docker-compose -f docker-compose.prod.yml logs -f rotation-engine           # Logs
```

## Generate Required Secrets

```bash
# Generate a secure SECRET_KEY for JWT
openssl rand -hex 32

# Example output:
# 7a3f9c2e1b8d4a6f5e9c3b2a1d4e7f6c5b8a9e2d3c4f5a6b7c8d9e0f1a2b3
```

## Image Information

| Image | Size | Use Case |
|-------|------|----------|
| `Dockerfile` | ~600MB | Development with hot-reload |
| `Dockerfile.prod` | ~400MB | Production with Gunicorn |

## Architecture

```
User/Client
    ↓
nginx (reverse proxy, rate limiting, SSL)
    ↓
Gunicorn (4 worker processes)
    ↓
FastAPI Application
    ↓
PostgreSQL Database
```

## Files Created

- ✅ `Dockerfile` — Development image
- ✅ `Dockerfile.prod` — Production image
- ✅ `docker-compose.yml` — Development stack
- ✅ `docker-compose.prod.yml` — Production stack with PostgreSQL & nginx
- ✅ `.dockerignore` — Optimize build context
- ✅ `.env.example` — Environment template
- ✅ `DOCKER.md` — Comprehensive guide
- ✅ `nginx.conf` — Reverse proxy configuration

## Next Steps

1. ✅ Copy `.env.example` to `.env` (dev) or `.env.prod` (production)
2. ✅ Fill in your AWS credentials and database URL
3. ✅ Run `docker-compose up --build` (development) or deploy with prod compose
4. ✅ Access API at http://localhost:8000 (dev) or your domain (prod)
5. ✅ View docs at http://localhost:8000/docs

## Notes

- **Database:** PostgreSQL runs in a container. Data persists in Docker volumes.
- **Security:** Production image runs as non-root user with resource limits
- **Scaling:** Production stack supports multiple Gunicorn workers
- **Reverse Proxy:** nginx handles SSL termination, rate limiting, and compression

See `DOCKER.md` for detailed documentation and troubleshooting.
