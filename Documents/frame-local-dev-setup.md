# FRAME: Local Development Infrastructure
## Docker + Cursor + Self-Hosted LLM + Supabase (Non-Railway)

**Version**: 1.0  
**Target Setup**: Local development with Cursor IDE  
**Architecture**: Docker Compose (all services local)  
**LLM**: vLLM (self-hosted, local GPU)  
**Database**: Supabase (local or cloud)  
**Deployment**: Docker containers on localhost  

---

## TABLE OF CONTENTS

1. Architecture Overview
2. Docker Compose Configuration
3. Environment Setup for Cursor
4. Supabase Local Configuration
5. vLLM Local Setup
6. FastAPI Backend Container
7. Development Workflow with Cursor
8. Database Migrations & Seeding
9. Debugging & Hot Reload
10. Production Migration Path

---

## 1. ARCHITECTURE OVERVIEW

**Local Development Stack**:

```
┌─────────────────────────────────────────────────────┐
│ CURSOR IDE (Host Machine)                           │
│ ├─ Edit code (auto-hot-reload)                      │
│ ├─ Run tests (pytest)                               │
│ └─ Commit to git                                    │
└─────────────────────────────────────────────────────┘
                      ↓
┌─────────────────────────────────────────────────────┐
│ DOCKER COMPOSE (Orchestration)                      │
├─────────────────────────────────────────────────────┤
│                                                     │
│ ┌─────────────────┐  ┌──────────────────────────┐  │
│ │ PostgreSQL 15   │  │ vLLM Server (GPU/CPU)    │  │
│ │ :5432           │  │ :8001                    │  │
│ │ Supabase data   │  │ meta-llama/Llama-2-13b   │  │
│ │ (volumes/data)  │  │ TENSOR_PARALLEL=1        │  │
│ └─────────────────┘  └──────────────────────────┘  │
│                                                     │
│ ┌─────────────────┐  ┌──────────────────────────┐  │
│ │ Redis (optional)│  │ API Server (FastAPI)     │  │
│ │ :6379           │  │ :8000                    │  │
│ │ Caching         │  │ uvicorn + auto-reload    │  │
│ └─────────────────┘  └──────────────────────────┘  │
│                                                     │
│ ┌──────────────────────────────────────────────┐   │
│ │ Supabase Studio (web UI)                     │   │
│ │ :3000 (local or cloud)                       │   │
│ └──────────────────────────────────────────────┘   │
│                                                     │
└─────────────────────────────────────────────────────┘
                      ↑
┌─────────────────────────────────────────────────────┐
│ CURSOR: http://localhost:8000/docs (API docs)     │
│         http://localhost:8001/v1/models (LLM)     │
│         http://localhost:5432 (DB connection)     │
└─────────────────────────────────────────────────────┘
```

---

## 2. DOCKER COMPOSE CONFIGURATION

**File**: `docker-compose.yml` (Complete local stack)

```yaml
version: '3.9'

services:
  # ============================================================
  # PostgreSQL Database (Supabase backend)
  # ============================================================
  postgres:
    image: postgres:15-alpine
    container_name: frame-postgres
    environment:
      POSTGRES_DB: frame_dev
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: ${DB_PASSWORD:-postgres}
      POSTGRES_INITDB_ARGS: "-c shared_preload_libraries=pg_stat_statements"
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./scripts/supabase_init.sql:/docker-entrypoint-initdb.d/01_init.sql
      - ./scripts/seed_data.sql:/docker-entrypoint-initdb.d/02_seed_data.sql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - frame-network
    restart: unless-stopped

  # ============================================================
  # Redis (Optional - for caching & session management)
  # ============================================================
  redis:
    image: redis:7-alpine
    container_name: frame-redis
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - frame-network
    restart: unless-stopped
    profiles:
      - optional  # Run with: docker-compose --profile optional up

  # ============================================================
  # vLLM Server (Self-hosted LLM)
  # ============================================================
  vllm:
    image: vllm/vllm-openai:latest
    container_name: frame-vllm
    ports:
      - "8001:8000"
    environment:
      MODEL_NAME: ${LLM_MODEL:-meta-llama/Llama-2-13b-hf}
      TENSOR_PARALLEL_SIZE: ${TENSOR_PARALLEL:-1}
      GPU_MEMORY_UTILIZATION: 0.8
      MAX_MODEL_LEN: 4096
      DOWNLOAD_DIR: /root/.cache/huggingface
      HF_TOKEN: ${HUGGINGFACE_TOKEN}
    volumes:
      - huggingface_cache:/root/.cache/huggingface
      - ${HOME}/.cache/huggingface:${HOME}/.cache/huggingface:ro  # Optional: use host cache
    # GPU Configuration (optional - uncomment if you have NVIDIA GPU)
    # deploy:
    #   resources:
    #     reservations:
    #       devices:
    #         - driver: nvidia
    #           count: 1
    #           capabilities: [gpu]
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/v1/models"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 60s
    networks:
      - frame-network
    restart: unless-stopped
    stdin_open: true
    tty: true

  # ============================================================
  # FastAPI Backend Service
  # ============================================================
  api:
    build:
      context: .
      dockerfile: ./docker/Dockerfile.dev
      args:
        PYTHON_VERSION: 3.11
    container_name: frame-api
    ports:
      - "8000:8000"
    environment:
      # Application
      ENVIRONMENT: development
      DEBUG: "true"
      LOG_LEVEL: DEBUG
      WORKERS: 1  # Single worker for debugging
      RELOAD: "true"  # Hot reload on code changes
      
      # Database
      DATABASE_URL: postgresql://postgres:${DB_PASSWORD:-postgres}@postgres:5432/frame_dev
      SUPABASE_URL: ${SUPABASE_URL:-http://localhost:3000}
      SUPABASE_KEY: ${SUPABASE_KEY:-eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9}
      
      # LLM Configuration
      LOCAL_LLM_ENDPOINT: http://vllm:8000/v1
      CLAUDE_API_KEY: ${CLAUDE_API_KEY:-}  # Optional fallback
      PRIMARY_LLM_PROVIDER: local_vllm
      FALLBACK_LLM_PROVIDER: claude_sonnet
      
      # Redis (optional)
      REDIS_URL: redis://redis:6379
      
      # API
      API_PORT: 8000
      API_HOST: 0.0.0.0
      
      # Paths
      PYTHONUNBUFFERED: 1
      PYTHONPATH: /app
    
    volumes:
      # Code volume (for hot reload)
      - ./src:/app/src:cached
      - ./scripts:/app/scripts:cached
      - ./tests:/app/tests:cached
      # Exclude __pycache__ and .pyc files
      - /app/src/__pycache__
      - /app/tests/__pycache__
    
    depends_on:
      postgres:
        condition: service_healthy
      vllm:
        condition: service_healthy
    
    networks:
      - frame-network
    
    restart: unless-stopped
    
    command: >
      sh -c "
        echo 'Waiting for database...' &&
        sleep 5 &&
        alembic upgrade head &&
        uvicorn src.api.main:app 
          --host 0.0.0.0 
          --port 8000 
          --reload 
          --log-level debug
      "

  # ============================================================
  # Supabase Studio (Web UI for database)
  # ============================================================
  supabase-studio:
    image: supabase/studio:latest
    container_name: frame-supabase-studio
    ports:
      - "3000:3000"
    environment:
      SUPABASE_URL: http://localhost:3000
      SUPABASE_ANON_KEY: ${SUPABASE_ANON_KEY:-eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9}
      SUPABASE_SERVICE_ROLE_KEY: ${SUPABASE_SERVICE_ROLE_KEY:-eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9}
      SUPABASE_DB_HOST: postgres
      SUPABASE_DB_PORT: 5432
      SUPABASE_DB_NAME: frame_dev
      SUPABASE_DB_USER: postgres
      SUPABASE_DB_PASSWORD: ${DB_PASSWORD:-postgres}
    depends_on:
      - postgres
    networks:
      - frame-network
    restart: unless-stopped
    profiles:
      - studio  # Run with: docker-compose --profile studio up

networks:
  frame-network:
    driver: bridge

volumes:
  postgres_data:
    driver: local
  redis_data:
    driver: local
  huggingface_cache:
    driver: local
```

**File**: `.env.example` (Configuration template)

```bash
# ============================================================
# Application Settings
# ============================================================
ENVIRONMENT=development
DEBUG=true
LOG_LEVEL=DEBUG

# ============================================================
# Database
# ============================================================
DB_PASSWORD=postgres
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/frame_dev

# ============================================================
# Supabase (if using cloud)
# ============================================================
SUPABASE_URL=http://localhost:3000
SUPABASE_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
SUPABASE_SERVICE_ROLE_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...

# ============================================================
# LLM Configuration
# ============================================================
LLM_MODEL=meta-llama/Llama-2-13b-hf
TENSOR_PARALLEL=1
HUGGINGFACE_TOKEN=hf_your_token_here
LOCAL_LLM_ENDPOINT=http://localhost:8001/v1

# Optional: Fallback to Anthropic Claude
CLAUDE_API_KEY=sk-ant-...

# ============================================================
# API Configuration
# ============================================================
API_PORT=8000
API_HOST=0.0.0.0
WORKERS=1
RELOAD=true

# ============================================================
# Redis (optional)
# ============================================================
REDIS_URL=redis://localhost:6379
```

---

## 3. CURSOR IDE INTEGRATION

**File**: `.cursor/settings.json`

```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "ms-python.python",
  "[python]": {
    "editor.defaultFormatter": "ms-python.python",
    "editor.formatOnSave": true,
    "editor.codeActionsOnSave": {
      "source.organizeImports": "explicit"
    }
  },
  "python.linting.enabled": true,
  "python.linting.pylintEnabled": true,
  "python.linting.flake8Enabled": true,
  "python.linting.mypyEnabled": true,
  "python.testing.pytestEnabled": true,
  "python.testing.pytestArgs": ["tests"],
  "python.analysis.typeCheckingMode": "basic",
  "python.formatting.provider": "black",
  "black.args": ["--line-length=100"],
  "python.linting.flake8Args": ["--max-line-length=100"],
  "autoSave": "afterDelay",
  "files.autoSaveDelay": 1000
}
```

**File**: `.vscode/launch.json` (Debugging in Cursor)

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Python: FastAPI (Docker)",
      "type": "python",
      "request": "attach",
      "port": 5678,
      "host": "localhost",
      "pathMapping": {
        "/app": "${workspaceFolder}"
      },
      "justMyCode": true,
      "console": "integratedTerminal"
    },
    {
      "name": "Python: Pytest",
      "type": "python",
      "request": "launch",
      "module": "pytest",
      "args": ["tests/", "-v", "-s"],
      "jinja": true,
      "justMyCode": true,
      "console": "integratedTerminal"
    }
  ]
}
```

**File**: `.vscode/tasks.json` (Quick commands)

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Docker: Start Dev Stack",
      "type": "shell",
      "command": "docker-compose",
      "args": ["up", "-d"],
      "problemMatcher": [],
      "group": {
        "kind": "build",
        "isDefault": true
      }
    },
    {
      "label": "Docker: Stop Dev Stack",
      "type": "shell",
      "command": "docker-compose",
      "args": ["down"]
    },
    {
      "label": "Docker: View Logs",
      "type": "shell",
      "command": "docker-compose",
      "args": ["logs", "-f"]
    },
    {
      "label": "Test: Run All",
      "type": "shell",
      "command": "docker-compose",
      "args": ["exec", "api", "pytest", "tests/", "-v"]
    },
    {
      "label": "DB: Migrate",
      "type": "shell",
      "command": "docker-compose",
      "args": ["exec", "api", "alembic", "upgrade", "head"]
    },
    {
      "label": "DB: Seed Data",
      "type": "shell",
      "command": "docker-compose",
      "args": ["exec", "api", "python", "scripts/seed_dev_data.py"]
    }
  ]
}
```

---

## 4. SUPABASE LOCAL CONFIGURATION

**Option A: Supabase Cloud (Recommended for Local Dev)**

```bash
# 1. Create project at supabase.com
# 2. Save connection credentials:
SUPABASE_URL=https://[project-id].supabase.co
SUPABASE_KEY=[anon-key]

# 3. Add to .env
# 4. Docker container connects to cloud Supabase
```

**Option B: Local Supabase (Docker)**

**File**: `docker/docker-compose-local-supabase.yml`

```yaml
# Alternative: Run Supabase locally with Docker
services:
  supabase:
    image: supabase/supabase:latest
    ports:
      - "3000:3000"      # Studio
      - "5432:5432"      # PostgreSQL
      - "54321:54321"    # API
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD:-postgres}
      STUDIO_DEFAULT_ORGANIZATION: frame
    volumes:
      - supabase_data:/var/lib/postgresql/data

volumes:
  supabase_data:
    driver: local
```

**File**: `scripts/supabase_init.sql` (DB initialization)

```sql
-- Created by docker-compose on startup

-- Extensions
CREATE EXTENSION IF NOT EXISTS "pgcrypto";
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS "pg_stat_statements";

-- Create frame schema
CREATE SCHEMA IF NOT EXISTS public;

-- Tenants (multi-tenancy)
CREATE TABLE IF NOT EXISTS public.tenants (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  organization_name VARCHAR(255) NOT NULL UNIQUE,
  plan_type VARCHAR(50) DEFAULT 'starter',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Semantic Metrics
CREATE TABLE IF NOT EXISTS public.semantic_metrics (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL REFERENCES public.tenants(id) ON DELETE CASCADE,
  name VARCHAR(255) NOT NULL,
  description TEXT,
  domain VARCHAR(100),
  sql_expression TEXT NOT NULL,
  validation_status VARCHAR(50) DEFAULT 'approved',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  UNIQUE(tenant_id, name)
);

-- Forecasts
CREATE TABLE IF NOT EXISTS public.forecast_scenarios (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL REFERENCES public.tenants(id) ON DELETE CASCADE,
  scenario_name VARCHAR(255) NOT NULL,
  base_metric VARCHAR(255) NOT NULL,
  calculation_status VARCHAR(50) DEFAULT 'draft',
  created_by UUID NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Simulation Results
CREATE TABLE IF NOT EXISTS public.simulation_results (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  scenario_id UUID NOT NULL REFERENCES public.forecast_scenarios(id) ON DELETE CASCADE,
  tenant_id UUID NOT NULL REFERENCES public.tenants(id) ON DELETE CASCADE,
  mean FLOAT NOT NULL,
  median FLOAT NOT NULL,
  std_dev FLOAT NOT NULL,
  percentile_95 FLOAT NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Indexes
CREATE INDEX idx_tenants_org ON public.tenants(organization_name);
CREATE INDEX idx_semantic_metrics_tenant ON public.semantic_metrics(tenant_id);
CREATE INDEX idx_forecast_scenarios_tenant ON public.forecast_scenarios(tenant_id);
CREATE INDEX idx_simulation_results_scenario ON public.simulation_results(scenario_id);

-- Enable RLS
ALTER TABLE public.tenants ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.semantic_metrics ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.forecast_scenarios ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.simulation_results ENABLE ROW LEVEL SECURITY;
```

---

## 5. VLLM LOCAL SETUP

**Prerequisites**:

```bash
# Install NVIDIA GPU support (optional but recommended)
# CUDA 12.1+
# cuDNN 8.x
# nvidia-docker (for GPU access)

# Or just CPU (slower but works)
```

**File**: `scripts/download_llm_model.sh`

```bash
#!/bin/bash
# Download LLM model locally for faster startup

set -e

MODEL=${1:-meta-llama/Llama-2-13b-hf}
CACHE_DIR=${HOME}/.cache/huggingface

echo "📥 Downloading LLM model: $MODEL"
echo "📁 Cache directory: $CACHE_DIR"

# Create cache directory
mkdir -p "$CACHE_DIR"

# Download using huggingface-cli
huggingface-cli download \
  --cache-dir "$CACHE_DIR" \
  --local-dir "$CACHE_DIR/models/$MODEL" \
  $MODEL

echo "✅ Model downloaded to $CACHE_DIR"
echo "Next: docker-compose up vllm"
```

**File**: `scripts/test_vllm.py`

```python
#!/usr/bin/env python3
"""Test vLLM connection and inference"""

import os
import httpx
import json

VLLM_ENDPOINT = os.getenv("LOCAL_LLM_ENDPOINT", "http://localhost:8001/v1")


async def test_vllm():
    """Test vLLM API"""
    
    async with httpx.AsyncClient() as client:
        # 1. Test model list
        print("🔍 Checking available models...")
        response = await client.get(f"{VLLM_ENDPOINT}/models")
        print(f"Status: {response.status_code}")
        models = response.json()
        print(json.dumps(models, indent=2))
        
        # 2. Test inference
        print("\n💬 Testing inference...")
        response = await client.post(
            f"{VLLM_ENDPOINT}/completions",
            json={
                "model": "meta-llama/Llama-2-13b-hf",
                "prompt": "Q: What is 2+2?\nA:",
                "max_tokens": 10,
                "temperature": 0.7,
            }
        )
        print(f"Status: {response.status_code}")
        result = response.json()
        print(json.dumps(result, indent=2))
        
        print("\n✅ vLLM is working!")


if __name__ == "__main__":
    import asyncio
    asyncio.run(test_vllm())
```

**Quick Start**:

```bash
# 1. Download model (first time only)
bash scripts/download_llm_model.sh meta-llama/Llama-2-13b-hf

# 2. Start vLLM
docker-compose up -d vllm

# 3. Wait for startup (2-5 minutes depending on model size)
docker-compose logs -f vllm

# 4. Test
python scripts/test_vllm.py
```

---

## 6. FASTAPI BACKEND CONTAINER

**File**: `docker/Dockerfile.dev`

```dockerfile
# Development Dockerfile (with hot reload)

FROM python:3.11-slim

WORKDIR /app

# Install system dependencies
RUN apt-get update && apt-get install -y \
    gcc \
    postgresql-client \
    curl \
    git \
    && rm -rf /var/lib/apt/lists/*

# Install Python dependencies
COPY requirements.txt requirements-dev.txt ./
RUN pip install --no-cache-dir -r requirements-dev.txt

# Copy code
COPY src/ ./src/
COPY scripts/ ./scripts/
COPY tests/ ./tests/
COPY alembic.ini .
COPY migrations/ ./migrations/

# Development server with hot reload
CMD ["uvicorn", "src.api.main:app", "--host", "0.0.0.0", "--port", "8000", "--reload"]
```

**File**: `requirements-dev.txt`

```txt
# Production
fastapi==0.104.1
uvicorn[standard]==0.24.0
pydantic==2.5.0
sqlalchemy==2.0.23
psycopg2-binary==2.9.9
python-dotenv==1.0.0
httpx==0.25.2

# LLM Integration
openai==1.3.5  # For vLLM compatibility
anthropic==0.7.0

# Database
alembic==1.12.1
pytest==7.4.3
pytest-asyncio==0.21.1
pytest-cov==4.1.0

# Development
black==23.11.0
flake8==6.1.0
mypy==1.7.1
isort==5.13.2
debugpy==1.8.1  # For Cursor debugging

# Observability (optional)
python-json-logger==2.0.7
```

---

## 7. DEVELOPMENT WORKFLOW WITH CURSOR

**Typical Session**:

```bash
# 1. Start dev stack
docker-compose up -d
docker-compose logs -f api vllm

# 2. Open Cursor
cursor .

# 3. Edit files in src/ → auto-reload in container
#    Changes appear in browser instantly

# 4. Run tests
docker-compose exec api pytest tests/ -v

# 5. View database
#    Open browser → http://localhost:3000 (Supabase Studio)

# 6. Check API docs
#    Open browser → http://localhost:8000/docs (Swagger UI)

# 7. Stop when done
docker-compose down
```

**Hot Reload Workflow**:

```
You edit src/api/main.py
    ↓
Cursor saves file
    ↓
Docker volume detects change
    ↓
Uvicorn auto-reloads (2-3 seconds)
    ↓
Browser refresh shows changes
    ↓
No container restart needed! ✨
```

**File**: `Makefile` (Quick commands)

```makefile
.PHONY: help start stop logs test db-migrate db-seed clean restart

help:
	@echo "FRAME Development Commands"
	@echo "=========================="
	@echo "  make start          - Start dev environment"
	@echo "  make stop           - Stop all containers"
	@echo "  make restart        - Restart containers"
	@echo "  make logs           - View logs"
	@echo "  make test           - Run tests"
	@echo "  make db-migrate     - Run migrations"
	@echo "  make db-seed        - Seed sample data"
	@echo "  make clean          - Remove volumes"

start:
	docker-compose up -d
	@echo "✅ Stack started"
	@echo "  API: http://localhost:8000"
	@echo "  vLLM: http://localhost:8001"
	@echo "  Supabase: http://localhost:3000"
	@echo "  Docs: http://localhost:8000/docs"

stop:
	docker-compose down

restart:
	docker-compose restart

logs:
	docker-compose logs -f api vllm postgres

test:
	docker-compose exec api pytest tests/ -v -s

db-migrate:
	docker-compose exec api alembic upgrade head

db-seed:
	docker-compose exec api python scripts/seed_dev_data.py

clean:
	docker-compose down -v
	rm -rf postgres_data redis_data huggingface_cache
```

---

## 8. DATABASE MIGRATIONS & SEEDING

**File**: `migrations/versions/001_initial_schema.py` (Alembic migration)

```python
"""Initial schema creation

Revision ID: 001
Revises:
Create Date: 2025-11-07

"""
from alembic import op
import sqlalchemy as sa
from sqlalchemy.dialects import postgresql

# revision identifiers, used by Alembic
revision = '001'
down_revision = None
branch_labels = None
depends_on = None


def upgrade() -> None:
    # Tenants table
    op.create_table(
        'tenants',
        sa.Column('id', postgresql.UUID(as_uuid=True), nullable=False),
        sa.Column('organization_name', sa.String(255), nullable=False),
        sa.Column('plan_type', sa.String(50), server_default='starter'),
        sa.Column('created_at', sa.DateTime(), server_default=sa.func.now()),
        sa.Column('updated_at', sa.DateTime(), server_default=sa.func.now()),
        sa.PrimaryKeyConstraint('id'),
        sa.UniqueConstraint('organization_name')
    )
    
    # Semantic metrics
    op.create_table(
        'semantic_metrics',
        sa.Column('id', postgresql.UUID(as_uuid=True), nullable=False),
        sa.Column('tenant_id', postgresql.UUID(as_uuid=True), nullable=False),
        sa.Column('name', sa.String(255), nullable=False),
        sa.Column('description', sa.Text()),
        sa.Column('domain', sa.String(100)),
        sa.Column('sql_expression', sa.Text(), nullable=False),
        sa.Column('validation_status', sa.String(50), server_default='approved'),
        sa.Column('created_at', sa.DateTime(), server_default=sa.func.now()),
        sa.ForeignKeyConstraint(['tenant_id'], ['tenants.id'], ondelete='CASCADE'),
        sa.PrimaryKeyConstraint('id'),
        sa.UniqueConstraint('tenant_id', 'name')
    )
    
    # Create indexes
    op.create_index('idx_tenants_org', 'tenants', ['organization_name'])
    op.create_index('idx_semantic_metrics_tenant', 'semantic_metrics', ['tenant_id'])


def downgrade() -> None:
    op.drop_table('semantic_metrics')
    op.drop_table('tenants')
```

**File**: `scripts/seed_dev_data.py` (Sample data)

```python
#!/usr/bin/env python3
"""Seed development database with sample data"""

import asyncio
import uuid
from datetime import datetime
from sqlalchemy import create_engine, text
from sqlalchemy.orm import sessionmaker
import os

DATABASE_URL = os.getenv("DATABASE_URL", "postgresql://postgres:postgres@localhost:5432/frame_dev")


async def seed_data():
    """Create sample data for local development"""
    
    engine = create_engine(DATABASE_URL)
    
    with engine.connect() as conn:
        # Create tenant
        tenant_id = str(uuid.uuid4())
        conn.execute(text(f"""
            INSERT INTO tenants (id, organization_name, plan_type)
            VALUES ('{tenant_id}', 'Dev Company', 'starter')
            ON CONFLICT (organization_name) DO NOTHING
        """))
        
        # Create semantic metrics
        metrics = [
            {
                'name': 'annual_recurring_revenue',
                'description': 'Sum of all active customer contracts',
                'domain': 'revenue',
                'sql': 'SUM(contracts.amount)'
            },
            {
                'name': 'customer_churn_rate',
                'description': 'Monthly customer churn percentage',
                'domain': 'churn',
                'sql': 'COUNT(canceled) / COUNT(active)'
            }
        ]
        
        for metric in metrics:
            metric_id = str(uuid.uuid4())
            conn.execute(text(f"""
                INSERT INTO semantic_metrics 
                (id, tenant_id, name, description, domain, sql_expression)
                VALUES 
                ('{metric_id}', '{tenant_id}', '{metric['name']}', 
                 '{metric['description']}', '{metric['domain']}', '{metric['sql']}')
                ON CONFLICT (tenant_id, name) DO NOTHING
            """))
        
        conn.commit()
    
    print(f"✅ Seeded development data")
    print(f"   Tenant ID: {tenant_id}")
    print(f"   Metrics: {len(metrics)}")


if __name__ == "__main__":
    asyncio.run(seed_data())
```

**Run migrations**:

```bash
# In container
docker-compose exec api alembic upgrade head

# Or locally
alembic upgrade head
```

---

## 9. DEBUGGING & HOT RELOAD

**Cursor Debugging Setup**:

```bash
# 1. Add debugpy to requirements-dev.txt (done above)

# 2. Update docker-compose to expose debug port:
# ports:
#   - "8000:8000"
#   - "5678:5678"  # debugpy port

# 3. Update Dockerfile.dev:
# CMD ["python", "-m", "debugpy.adapter", "--listen", "0.0.0.0:5678",
#      "-m", "uvicorn", "src.api.main:app", "--reload"]

# 4. In Cursor: F5 → "Python: FastAPI (Docker)" configuration

# 5. Set breakpoints and debug!
```

**Hot Reload Verification**:

```bash
# Terminal 1: Watch logs
docker-compose logs -f api

# Terminal 2: Edit a file in Cursor
# Add print statement to src/api/main.py

# You'll see in Terminal 1:
# INFO:     Uvicorn running on http://0.0.0.0:8000
# INFO:     Application startup complete
# ... (your print appears here)
```

---

## 10. PRODUCTION MIGRATION PATH

**When ready to deploy**:

```bash
# 1. Switch to production docker-compose
# Use: docker-compose.prod.yml (without hot reload, multi-replica)

# 2. Migrate database
docker-compose -f docker-compose.prod.yml exec api alembic upgrade head

# 3. Deploy to Railway
# Use Terraform configs (from infrastructure docs)
terraform apply -var-file=environments/production/terraform.tfvars

# 4. Your code is already containerized, secrets managed, etc.
```

**Minimal changes needed**:

```
Local Development          Production
────────────────────────────────────
docker-compose.yml    →    docker-compose.prod.yml
.env (development)    →    Terraform secrets
localhost:5432        →    Supabase managed
localhost:8001        →    Railway vLLM service
localhost:8000        →    Railway API service (with Railway domain)
```

---

## QUICK START CHECKLIST

**Getting started with Cursor + Docker**:

```bash
# 1. Prerequisites
✅ Docker & Docker Compose installed
✅ Cursor IDE installed
✅ Git cloned locally
✅ HuggingFace account (for LLM model downloads)

# 2. Setup
cp .env.example .env
bash scripts/download_llm_model.sh

# 3. Start
make start
# Wait 2-5 minutes for vLLM to load

# 4. Verify
curl http://localhost:8000/docs  # API docs
curl http://localhost:8001/v1/models  # vLLM models

# 5. Develop
cursor .
# Edit code in Cursor → auto-reload in containers

# 6. Test
make test

# 7. Database
make db-migrate
make db-seed

# 8. View data
# Open http://localhost:3000 (Supabase Studio)

# 9. Stop
make stop
```

---

## COMMON DEVELOPMENT TASKS

**Add a new route**:
```bash
# 1. Edit src/api/routes/forecasts.py in Cursor
# 2. Save
# 3. Reload browser → http://localhost:8000/docs
# 4. Route appears automatically! ✨
```

**Run specific test**:
```bash
docker-compose exec api pytest tests/test_forecasts.py::test_create_forecast -v
```

**View database**:
```bash
# Option 1: Supabase Studio
http://localhost:3000

# Option 2: psql
docker-compose exec postgres psql -U postgres -d frame_dev

# Option 3: Cursor
Install "Database" extension → connect to localhost:5432
```

**Check logs**:
```bash
# All services
docker-compose logs

# Specific service
docker-compose logs -f api
docker-compose logs -f vllm

# Follow new entries only
docker-compose logs -f --tail 50
```

**Debug LLM inference**:
```bash
# Test vLLM directly
curl http://localhost:8001/v1/models
curl -X POST http://localhost:8001/v1/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"meta-llama/Llama-2-13b-hf","prompt":"Hello","max_tokens":10}'
```

---

**Local dev environment fully configured for Cursor + Docker + self-hosted LLM!**

Ready to build? Any adjustments needed?
