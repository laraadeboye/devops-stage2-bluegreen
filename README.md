# Blue/Green Deployment with Nginx Auto-Failover

## Overview
This project implements a Blue/Green deployment strategy with automatic failover using Nginx upstream health checks.

## Prerequisites
- Docker
- Docker Compose

## Setup

1. Clone the repository
2. Copy `.env.example` to `.env`
3. Adjust environment variables if needed

## Running the Application
```bash
# Start all services
docker-compose up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down
```

## Testing

### Normal Operation (Blue Active)
```bash
curl http://localhost:8080/version
# Should return X-App-Pool: blue
```

### Trigger Failover
```bash
# Induce chaos on Blue
curl -X POST http://localhost:8081/chaos/start?mode=error

# Test that Green takes over
curl http://localhost:8080/version
# Should now return X-App-Pool: green
```

### Stop Chaos
```bash
curl -X POST http://localhost:8081/chaos/stop
```

## Architecture

- **Nginx** (port 8080): Reverse proxy with health-based failover
- **Blue App** (port 8081): Primary application instance
- **Green App** (port 8082): Backup application instance

## Environment Variables

See `.env.example` for required variables.