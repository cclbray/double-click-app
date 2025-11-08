# FRAME: AI-Powered Business Forecasting Platform
## Comprehensive Product Requirements Document - PART 2

**Continuation from Part 1**  
**Version**: 2.0  
**Target Launch**: Q2 2026

---

## 4. SECURITY & COMPLIANCE

### 4.1 Authentication & Authorization

**Authentication Methods**:
- **OAuth 2.0**: Supabase auth (email/password, Magic Links)
- **SSO**: SAML 2.0 + OpenID Connect for enterprise tenants
- **API Keys**: For programmatic access (Rotate every 90 days)
- **MFA**: Optional for sensitive roles (Admin, Data Governance)

**Authorization Model** (Role-Based Access Control):

```sql
-- Role-based permissions matrix
┌────────────┬──────────────┬────────────┬──────────────┐
│ Role       │ Can Create   │ Can Promote│ Can Delete   │
├────────────┼──────────────┼────────────┼──────────────┤
│ Viewer     │ No           │ No         │ No           │
│ Analyst    │ Forecasts    │ Fields     │ Own content  │
│ Admin      │ All          │ All        │ All          │
│ Data Chief │ Metrics      │ All        │ With audit   │
└────────────┴──────────────┴────────────┴──────────────┘

-- Database enforcement via Row-Level Security (RLS)
ALTER TABLE forecast_scenarios ENABLE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation ON forecast_scenarios
    USING (tenant_id = auth.jwt_claim('tenant_id'))
    WITH CHECK (tenant_id = auth.jwt_claim('tenant_id'));
```

**Multi-Tenant Data Isolation** (Hybrid Approach):
- **Phase 1 (MVP)**: Row-Level Security on shared database (Supabase)
- **Phase 2**: Optional dedicated schema per large tenant
- **All queries**: Automatically filtered by `tenant_id` (enforced at application layer)

### 4.2 Data Encryption

**In Transit**:
- TLS 1.3 for all endpoints
- Encrypted WebSocket for chat interface (streaming responses)
- HTTPS-only enforcement (HSTS header)

**At Rest**:
- Supabase managed encryption (AES-256)
- Encrypted API keys stored in `tenants.claude_api_key_encrypted` (rotate via AWS KMS)
- Backups encrypted by Supabase (automated daily, 30-day retention)

**Key Management**:
- Secrets stored in Railway environment variables (not in code)
- Rotation every 90 days (automated reminders)
- Audit log tracks all encryption key access

### 4.3 Compliance & Data Governance

**Standards**:
- **SOC 2 Type II**: Conduct audit in Q1 2026
- **GDPR**: Data residency options (EU/US), right to erasure, DPA templates
- **CCPA**: Data export, opt-out capabilities
- **FedRAMP**: Not required for MVP (can add Phase 3 if required)

**Privacy Controls**:

```yaml
# Data classification
public:        # Anonymized aggregates
internal:      # Forecast assumptions, semantic definitions
confidential:  # Customer financial data (PII)
restricted:    # API keys, encryption keys

# Data retention policies (configurable per tenant)
default:       3 years
short_term:    1 month (analytics experiments)
long_term:     7 years (compliance)

# Audit trail (immutable append-only)
- All user actions logged (create, modify, promote, delete)
- Captured fields: user_id, action, resource, timestamp, IP_address, changes
- Retention: 7 years minimum
- Encryption: AES-256
```

**Compliance Reports**:
```python
# Automated compliance report generation
class ComplianceReporting:
    def generate_dpa_report(self, tenant_id: str) -> PDF:
        """Generate Data Processing Agreement for tenant"""
        
    def generate_gdpr_audit_trail(self, 
                                  tenant_id: str, 
                                  start_date: Date) -> CSV:
        """Export all data access/modification for audit"""
        
    def data_subject_access_request(self, 
                                    tenant_id: str, 
                                    user_email: str) -> ZIP:
        """GDPR: Export all personal data"""
        return ZIP(
            forecasts=...,
            audit_log=...,
            metadata=...
        )
```

### 4.4 API Security

**Rate Limiting**:
```
Per-tenant quotas (enforced at Railway API Gateway):
- Starter:    100 requests/min, 10 concurrent
- Team:       500 requests/min, 50 concurrent
- Enterprise: Custom (negotiated)

Burst allowance: +20% for 10 seconds
Backoff strategy: Exponential (retry-after header)
```

**SQL Injection Prevention**:
- All user input parameterized (no string concatenation)
- LLM-generated SQL validated against whitelist of allowed operations
- `dynamic_fields.validation_checks` must pass before execution

**CSRF Protection**:
- Double-submit cookie pattern for form submissions
- SameSite=Strict for session cookies
- CSRF tokens on all state-changing operations

---

## 5. OBSERVABILITY & MONITORING (Weights & Biases Weave)

### 5.1 W&B Weave Integration Architecture

**Goal**: Full traceability of LLM calls, reasoning, and forecast generation.

**Tracing Hierarchy**:

```
┌─ Forecast Scenario (Root Span)
│  ├─ Intent Extraction (LLM Call 1)
│  ├─ Field Retrieval (DB Query)
│  ├─ Dynamic Field Inference (LLM Call 2)
│  │  ├─ Validation Check
│  │  └─ Confidence Scoring
│  ├─ SQL Generation (LLM Call 3)
│  ├─ SQL Execution (DB Query)
│  ├─ Monte Carlo Simulation (Computation)
│  │  ├─ Assumption Sampling
│  │  ├─ Iteration Loop (10K times)
│  │  └─ Result Aggregation
│  ├─ Narrative Generation (LLM Call 4)
│  └─ Result Packaging
```

**Instrumentation**:

```python
from weave import Weave, trace, set_trace_id

# Initialize
weave_client = Weave(api_key=os.getenv('WEIGHTS_AND_BIASES_API_KEY'))

class FRAMEWithTracing:
    @trace(name="forecast_scenario")
    def process_scenario(self, user_query: str, scenario_id: str):
        # Set root trace ID for this scenario
        set_trace_id(scenario_id)
        
        with weave_client.span(name="intent_extraction") as span:
            intent = self._extract_intent(user_query)
            span.log({
                'input': user_query,
                'output': intent,
                'llm_model': 'local_vllm',
                'tokens': {
                    'prompt': 150,
                    'completion': 200
                }
            })
        
        with weave_client.span(name="field_retrieval") as span:
            fields = self.frame_engine.retrieve_fields(intent)
            span.log({
                'semantic_fields': len(fields['semantic']),
                'dynamic_fields_needed': len(fields['dynamic']),
                'retrieval_time_ms': 125
            })
        
        with weave_client.span(name="dynamic_field_inference") as span:
            for field in fields['dynamic']:
                with weave_client.span(name=f"infer_{field.name}") as field_span:
                    inferred = self.frame_engine.infer_field(field)
                    field_span.log({
                        'field_name': field.name,
                        'llm_provider': inferred['source'],
                        'validation_score': inferred['validation_score'],
                        'inference_time_ms': 450
                    })
        
        with weave_client.span(name="sql_generation") as span:
            sql = self.frame_engine.generate_sql(intent, fields)
            span.log({
                'sql_length': len(sql),
                'generation_time_ms': 200,
                'llm_calls': 1
            })
        
        with weave_client.span(name="monte_carlo_simulation") as span:
            results = self.frame_engine.run_simulation(sql, num_iterations=10000)
            span.log({
                'iterations': 10000,
                'execution_time_ms': 5200,
                'mean_result': results['mean'],
                'std_dev': results['std_dev']
            })
        
        with weave_client.span(name="narrative_generation") as span:
            narrative = self.llm.generate_narrative(results)
            span.log({
                'narrative_length': len(narrative),
                'llm_model': 'claude_sonnet',
                'tokens': {'prompt': 2000, 'completion': 500}
            })
        
        return results
```

### 5.2 Key Observability Metrics

**LLM Performance Dashboard**:

```
┌─────────────────────────────────────────────────┐
│ LLM Performance (Last 24 Hours)                  │
├─────────────────────────────────────────────────┤
│                                                 │
│ Intent Extraction                               │
│   Success Rate: 98%                             │
│   Avg Latency: 420ms (local) vs 1200ms (cloud) │
│   Provider Used: 95% local, 5% fallback         │
│                                                 │
│ Field Inference                                 │
│   Success Rate: 94%                             │
│   Avg Validation Score: 0.88                    │
│   Fallback Rate: 6% (to manual)                 │
│                                                 │
│ SQL Generation                                  │
│   Success Rate: 99%                             │
│   Query Execution Rate: 97% < 5 seconds         │
│   Invalid SQL Caught: 12/2000 (0.6%)            │
│                                                 │
│ Narrative Generation                            │
│   User Satisfaction: 4.1/5 (sample: 50)         │
│   Avg Cost per Narrative: $0.015 (Claude)       │
│                                                 │
│ Daily Cost Breakdown:                           │
│   Local LLM: $12 (compute)                      │
│   Claude API: $45 (fallbacks + narrative)       │
│   Total: $57/day                                │
│                                                 │
└─────────────────────────────────────────────────┘
```

**Simulation Performance**:

```python
class SimulationMetrics:
    @trace
    def track_simulation(self, scenario_id, num_iterations=10000):
        metrics = {
            'start_time': time.time(),
            'iterations_per_second': 0,
            'memory_peak_mb': 0,
            'p50_iteration_time_ms': 0,
            'p99_iteration_time_ms': 0
        }
        
        # Track per 1000 iterations
        iteration_times = []
        for i in range(num_iterations):
            start = time.time()
            # Run iteration
            result = self._run_iteration(scenario_id)
            elapsed = (time.time() - start) * 1000
            iteration_times.append(elapsed)
        
        metrics['iterations_per_second'] = num_iterations / (time.time() - metrics['start_time'])
        metrics['p50_iteration_time_ms'] = np.percentile(iteration_times, 50)
        metrics['p99_iteration_time_ms'] = np.percentile(iteration_times, 99)
        
        weave_client.log_metrics(scenario_id, metrics)
        
        return metrics
```

**Data Freshness Monitoring**:

```sql
-- Track when underlying data was last updated
SELECT 
    table_name,
    MAX(last_updated) as most_recent_update,
    CURRENT_TIMESTAMP - MAX(last_updated) as age_hours,
    CASE 
        WHEN CURRENT_TIMESTAMP - MAX(last_updated) < INTERVAL '1 day' THEN 'fresh'
        WHEN CURRENT_TIMESTAMP - MAX(last_updated) < INTERVAL '7 days' THEN 'acceptable'
        ELSE 'stale'
    END as freshness_status
FROM table_update_log
GROUP BY table_name
ORDER BY age_hours DESC;
```

---

## 6. CI/CD & DEPLOYMENT

### 6.1 GitHub Actions Pipeline

**Repository Structure**:

```
frame-ai-forecasting/
├── .github/workflows/
│   ├── test.yml               # Run on every PR
│   ├── deploy-staging.yml     # Deploy to staging on merge to develop
│   ├── deploy-production.yml  # Manual trigger for production
│   └── observability.yml      # Send metrics to W&B
├── src/
│   ├── api/                   # FastAPI endpoints
│   ├── frame_engine/          # Semantic layer, field inference, SQL generation
│   ├── llm/                   # LLM integration (local + cloud)
│   ├── db/                    # Database models (SQLAlchemy)
│   └── frontend/              # React + TypeScript
├── tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/
├── docker/
│   ├── Dockerfile.api
│   ├── Dockerfile.vllm
│   └── docker-compose.yml
├── terraform/
│   ├── main.tf                # Railway infrastructure
│   ├── supabase.tf            # Database setup
│   └── variables.tf
└── docs/
    ├── API.md
    ├── ARCHITECTURE.md
    └── DEPLOYMENT.md
```

**Test Pipeline** (`.github/workflows/test.yml`):

```yaml
name: Test & Lint

on:
  pull_request:
    branches: [develop, main]
  push:
    branches: [develop]

jobs:
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_PASSWORD: test
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    steps:
      - uses: actions/checkout@v3
      
      - uses: actions/setup-python@v4
        with:
          python-version: '3.11'
          cache: 'pip'
      
      - name: Install dependencies
        run: pip install -r requirements.txt
      
      - name: Lint with flake8
        run: flake8 src/ --max-line-length=100
      
      - name: Type check with mypy
        run: mypy src/
      
      - name: Unit tests
        run: pytest tests/unit/ -v --cov=src
      
      - name: Integration tests
        env:
          DATABASE_URL: postgresql://postgres:test@localhost:5432/test
          LOCAL_LLM_ENDPOINT: http://localhost:8000
        run: pytest tests/integration/ -v
      
      - name: Upload coverage to CodeCov
        uses: codecov/codecov-action@v3
        with:
          files: ./coverage.xml

  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: pre-commit/action@v3
```

**Staging Deployment** (`.github/workflows/deploy-staging.yml`):

```yaml
name: Deploy Staging

on:
  push:
    branches: [develop]

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: staging
    
    steps:
      - uses: actions/checkout@v3
      
      - uses: railway/actions@v2
        with:
          token: ${{ secrets.RAILWAY_TOKEN }}
          project: frame-forecasting-staging
          environment: staging
          
      - name: Run database migrations
        run: |
          railway run python -m alembic upgrade head
      
      - name: Seed test data
        run: |
          railway run python scripts/seed_staging.py
      
      - name: Health check
        run: |
          curl -f https://staging.frame.dev/health || exit 1
      
      - name: Smoke tests
        run: |
          pytest tests/smoke/ -v
      
      - name: Send notification to Slack
        if: success()
        uses: slackapi/slack-github-action@v1.24.0
        with:
          webhook-url: ${{ secrets.SLACK_WEBHOOK }}
          payload: |
            {
              "text": "✅ Staging deployment successful",
              "blocks": [
                {
                  "type": "section",
                  "text": {
                    "type": "mrkdwn",
                    "text": "*Staging Deployed* by ${{ github.actor }}\nCommit: `${{ github.sha }}`"
                  }
                }
              ]
            }
```

**Production Deployment** (`.github/workflows/deploy-production.yml`):

```yaml
name: Deploy Production

on:
  workflow_dispatch:  # Manual trigger only
    inputs:
      version:
        description: 'Version to deploy (e.g., v1.2.3)'
        required: true

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production
    
    steps:
      - uses: actions/checkout@v3
        with:
          ref: refs/tags/${{ github.event.inputs.version }}
      
      - name: Create deployment
        uses: actions/github-script@v6
        with:
          script: |
            github.rest.repos.createDeployment({
              owner: context.repo.owner,
              repo: context.repo.repo,
              ref: '${{ github.event.inputs.version }}',
              environment: 'production',
              auto_merge: false,
              required_contexts: ['test', 'lint']
            })
      
      - uses: railway/actions@v2
        with:
          token: ${{ secrets.RAILWAY_TOKEN }}
          project: frame-forecasting-prod
          environment: production
      
      - name: Run database migrations (prod)
        run: railway run python -m alembic upgrade head
      
      - name: Cache warming (preload common queries)
        run: |
          railway run python scripts/warm_cache.py
      
      - name: Canary deployment (5% traffic)
        run: |
          railway run python scripts/canary_deploy.py --traffic-percentage 5
      
      - name: Monitor canary (5 minutes)
        run: |
          python scripts/monitor_canary.py --duration 300
      
      - name: If canary healthy, route 100% traffic
        if: success()
        run: |
          railway run python scripts/canary_deploy.py --traffic-percentage 100
      
      - name: Send deployment notification
        uses: slackapi/slack-github-action@v1.24.0
        with:
          webhook-url: ${{ secrets.SLACK_WEBHOOK }}
          payload: |
            {
              "text": "🚀 Production deployment complete",
              "blocks": [
                {
                  "type": "section",
                  "text": {
                    "type": "mrkdwn",
                    "text": "*Production Deploy*\nVersion: `${{ github.event.inputs.version }}`\nStatus: ✅"
                  }
                }
              ]
            }
```

### 6.2 Local Development Setup

**Docker Compose** for local dev:

```yaml
# docker-compose.yml
version: '3.9'

services:
  postgres:
    image: postgres:15
    environment:
      POSTGRES_DB: frame_dev
      POSTGRES_PASSWORD: dev_password
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

  supabase:
    image: supabase/supabase:latest
    ports:
      - "8000:8000"
    environment:
      JWT_SECRET: dev_secret_key
      DB_URL: postgresql://postgres:dev_password@postgres:5432/frame_dev

  vllm:
    image: vllm/vllm-openai:latest
    ports:
      - "8001:8000"
    volumes:
      - ./models:/root/.cache/huggingface  # Download LLMs here
    command: >
      --model meta-llama/Llama-2-13b-hf
      --dtype float16
      --gpu-memory-utilization 0.8
      --max-model-len 4096
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities: [gpu]

  api:
    build:
      context: .
      dockerfile: docker/Dockerfile.api
    ports:
      - "8002:8000"
    environment:
      DATABASE_URL: postgresql://postgres:dev_password@postgres:5432/frame_dev
      LOCAL_LLM_ENDPOINT: http://vllm:8000
      CLAUDE_API_KEY: ${CLAUDE_API_KEY}
      ENVIRONMENT: development
    depends_on:
      - postgres
      - vllm
    volumes:
      - ./src:/app/src
    command: uvicorn src.api.main:app --host 0.0.0.0 --reload

  frontend:
    build:
      context: ./src/frontend
      dockerfile: Dockerfile
    ports:
      - "3000:3000"
    environment:
      REACT_APP_API_URL: http://localhost:8002
    depends_on:
      - api
    volumes:
      - ./src/frontend:/app/src

volumes:
  postgres_data:
```

**Quick Start**:

```bash
# Clone repo
git clone https://github.com/yourcompany/frame-forecasting.git
cd frame-forecasting

# Copy environment template
cp .env.example .env

# Start all services
docker-compose up -d

# Create database + run migrations
docker-compose exec api alembic upgrade head

# Seed sample data
docker-compose exec api python scripts/seed_dev_data.py

# Frontend: http://localhost:3000
# API: http://localhost:8002
# vLLM: http://localhost:8001
```

---

## 7. UI/UX FLOWS

### 7.1 Desktop Screens

#### Screen 1: Dashboard / Home

```
┌─────────────────────────────────────────────────────────────┐
│ FRAME                                [Org: VentureCorpAI]    │
├─────────────────────────────────────────────────────────────┤
│ [Sidebar]           │                                         │
│ • Dashboard         │ WELCOME BACK, ALICE                     │
│ • New Forecast      │                                         │
│ • My Forecasts      │ Recent Forecasts                        │
│ • Templates         │ ┌──────────────────────────────┐       │
│ • Governance        │ │ Series B Revenue Projection  │       │
│ • Settings          │ │ Created 2 days ago by Bob    │       │
│                     │ │ Mean: $5.8M ARR              │       │
│                     │ │ [View] [Edit] [Share]        │       │
│                     │ └──────────────────────────────┘       │
│                     │                                         │
│                     │ ┌──────────────────────────────┐       │
│                     │ │ Burn Rate Scenarios          │       │
│                     │ │ Created 1 week ago by You    │       │
│                     │ │ Runway: 18-24 months         │       │
│                     │ │ [View] [Edit] [Share]        │       │
│                     │ └──────────────────────────────┘       │
│                     │                                         │
│                     │ Your Semantic Layer:                    │
│                     │ 24 approved metrics                     │
│                     │ 8 dynamic fields pending review         │
│                     │ [Manage]                                │
│                     │                                         │
│ [Footer]            │ [New Forecast] [Browse Templates]      │
└─────────────────────────────────────────────────────────────┘
```

#### Screen 2: Chat Interface (Scenario Creation)

```
┌──────────────────────────────────────────────────────────────┐
│ FRAME Chat: New Forecast                                     │
├──────────────────────────────────────────────────────────────┤
│                                                               │
│ Chat History:                                                │
│                                                               │
│ You (14:32):                                                 │
│ "Create a 3-scenario revenue forecast:                       │
│  - Conservative: no new customers                            │
│  - Base: 50 new/month with 2% churn                          │
│  - Aggressive: 100 new/month, 1% churn"                      │
│                                                               │
│ FRAME (14:32):                                               │
│ ⟳ Extracting intent...                                       │
│ ⟳ Retrieving semantic metrics...                             │
│ ⟳ Inferring dynamic fields...                                │
│ ⟳ Generating SQL...                                          │
│ ⟳ Running simulations (10,000 iterations)...                 │
│                                                               │
│ ✅ Analysis complete in 8.2 seconds                          │
│                                                               │
│ [Results Loading...]                                         │
│                                                               │
├──────────────────────────────────────────────────────────────┤
│ [Message: "Follow-up question..."]              [Send]       │
└──────────────────────────────────────────────────────────────┘
```

#### Screen 3: Results View

```
┌──────────────────────────────────────────────────────────────┐
│ FORECAST RESULTS: 3-Scenario Revenue Analysis                │
├──────────────────────────────────────────────────────────────┤
│                                                               │
│ SUMMARY METRICS                                              │
│ ┌──────────────────┬──────────────┬───────────────┐          │
│ │ Scenario         │ Mean         │ 95% CI        │          │
│ ├──────────────────┼──────────────┼───────────────┤          │
│ │ Conservative     │ $4.2M ARR    │ $2.8M-$5.6M  │          │
│ │ Base Case        │ $5.8M ARR    │ $4.1M-$7.2M  │          │
│ │ Aggressive       │ $7.5M ARR    │ $5.2M-$9.8M  │          │
│ └──────────────────┴──────────────┴───────────────┘          │
│                                                               │
│ [Distribution Chart]  [Tornado] [Comparison]                │
│                                                               │
│ ┌─────────────────────────────────────────────┐             │
│ │ Distribution of Base Case Forecast          │             │
│ │                    ╱╲                        │             │
│ │                   ╱  ╲                       │             │
│ │                  ╱    ╲                      │             │
│ │    ─────────────╱      ╲──────────           │             │
│ │   $4.1M      $5.8M ($5.1M-$6.5M)   $7.2M    │             │
│ │                                              │             │
│ │ Mean: $5.8M | Std Dev: $450K                │             │
│ └─────────────────────────────────────────────┘             │
│                                                               │
│ [Expand] TRANSPARENCY REPORT                                │
│ [LLM Narrative] [Export PDF] [Save] [Share]                 │
└──────────────────────────────────────────────────────────────┘
```

#### Screen 4: Transparency Report (Expanded)

```
┌──────────────────────────────────────────────────────────────┐
│ TRANSPARENCY REPORT: Series B Revenue Forecast               │
├──────────────────────────────────────────────────────────────┤
│                                                               │
│ SEMANTIC LAYER (TRUSTED)                                     │
│ ✓ annual_recurring_revenue = SUM(contracts.amount)           │
│   └─ Data: contracts table (updated today)                   │
│   └─ Pre-defined and audited                                 │
│                                                               │
│ ✓ customer_churn = active_customers_lost / active_customers │
│   └─ Data: customer_events table (updated today)             │
│   └─ Backtest accuracy: 92%                                  │
│                                                               │
│ ✓ new_customer_acquisition_rate = new_customers_per_month   │
│   └─ Data: customers table (updated today)                   │
│   └─ Backtest accuracy: 89%                                  │
│                                                               │
│ DYNAMIC FIELDS (INFERRED, VALIDATED)                         │
│ ⊙ revenue_per_new_customer                                   │
│   └─ Inferred from: annual_recurring_revenue / new_customers │
│   └─ Validation Score: 0.91 ✓                                │
│   └─ LLM Provider: local_vllm                                │
│   └─ [Promote to Semantic Layer]                             │
│                                                               │
│ ⊙ churn_rate_by_cohort                                       │
│   └─ Inferred from: historical churn patterns + acquisition  │
│   └─ Validation Score: 0.87 ✓                                │
│   └─ LLM Provider: local_vllm                                │
│   └─ [Promote to Semantic Layer]                             │
│                                                               │
│ DATA FRESHNESS                                               │
│ ✓ contracts: Updated 2 hours ago                             │
│ ✓ customers: Updated 1 hour ago                              │
│ ✓ customer_events: Updated 30 minutes ago                    │
│ ⚠ historical_benchmarks: Updated 3 days ago                  │
│                                                               │
│ Overall Data Freshness Score: 92%                            │
│                                                               │
│ ASSUMPTIONS APPLIED                                          │
│ • New customer acquisition rate: 50/month (range: 40-60)     │
│ • Churn rate: 2% monthly (range: 1-3%)                       │
│ • Price increase: None (stable)                              │
│ • Seasonality: Q4 +15% (historical pattern)                  │
│                                                               │
│ SIMULATION CONFIG                                            │
│ • Monte Carlo iterations: 10,000                             │
│ • Distribution type: Latin Hypercube sampling                │
│ • Confidence level: 95%                                      │
│ • Execution time: 5.2 seconds                                │
│                                                               │
│ [Show Field Lineage] [Show Calculation Graph] [Close]        │
└──────────────────────────────────────────────────────────────┘
```

#### Screen 5: Governance Dashboard (Data Team)

```
┌──────────────────────────────────────────────────────────────┐
│ GOVERNANCE DASHBOARD                   [Admin View]           │
├──────────────────────────────────────────────────────────────┤
│                                                               │
│ FIELD PROMOTION QUEUE (4 pending)                            │
│ ┌──────────────────────────────────────────────────────────┐ │
│ │ revenue_per_new_customer                                 │ │
│ │ Submitted by: analyst@venture.com (2 hours ago)          │ │
│ │ Used in 3 forecasts | Validation Score: 0.91             │ │
│ │ [Review] [Approve] [Request Revision] [Reject]           │ │
│ └──────────────────────────────────────────────────────────┘ │
│                                                               │
│ ┌──────────────────────────────────────────────────────────┐ │
│ │ churn_rate_by_cohort                                     │ │
│ │ Submitted by: bob@venture.com (5 hours ago)              │ │
│ │ Used in 7 forecasts | Validation Score: 0.87             │ │
│ │ Backtest MAPE: 11% (acceptable)                          │ │
│ │ [Review] [Approve] [Request Revision] [Reject]           │ │
│ └──────────────────────────────────────────────────────────┘ │
│                                                               │
│ SEMANTIC LAYER METRICS (24 total)                            │
│ [Domain: Revenue] [Domain: Churn] [Show All]                 │
│                                                               │
│ Recent Activity:                                             │
│ • customer_cohort_ltv promoted (8 days ago)                  │
│ • monthly_burn_rate versioned (v1 → v2, 3 days ago)         │
│ • upsell_rate created (5 days ago) - dynamic only           │
│                                                               │
│ LLM PERFORMANCE (Last 24H)                                   │
│ • Intent extraction: 98% success rate                        │
│ • Field inference: 94% success | Avg score: 0.88            │
│ • Fallback rate: 6%                                          │
│ • Cost: $57 (local compute) + $45 (Claude fallbacks)         │
│                                                               │
│ DATA QUALITY ALERTS                                          │
│ ⚠ contracts table: Last updated 4 hours ago (usually 1h)     │
│ ✓ All other sources: Fresh                                   │
│                                                               │
│ [Manage Roles] [Settings] [Export Audit Log]                │
└──────────────────────────────────────────────────────────────┘
```

---

### 7.2 Mobile PWA (Phase 2)

**Design**: Responsive web app (no native apps initially)

#### Mobile Screen 1: Dashboard

```
╔═══════════════════════════════════════╗
║ FRAME                          [Menu] ║
╠═══════════════════════════════════════╣
║                                       ║
║ MY FORECASTS                          ║
║                                       ║
║ [Series B Revenue Projection]         ║
║ $5.8M ARR | Updated 2 days ago       ║
║                                       ║
║ [View Details]                        ║
║                                       ║
║ ─────────────────────────────────     ║
║                                       ║
║ [Burn Rate Scenarios]                 ║
║ 18-24 months | Updated 1 week ago    ║
║                                       ║
║ [View Details]                        ║
║                                       ║
║ ─────────────────────────────────     ║
║                                       ║
║ + NEW FORECAST                        ║
║                                       ║
╚═══════════════════════════════════════╝
```

#### Mobile Screen 2: Results View

```
╔═══════════════════════════════════════╗
║ Revenue Forecast                 [←]  ║
╠═══════════════════════════════════════╣
║                                       ║
║ Base Case: $5.8M ARR                 ║
║ 95% CI: $4.1M - $7.2M                ║
║                                       ║
║ ┌─────────────────────────────────┐  ║
║ │      Distribution Chart          │  ║
║ │                                   │  ║
║ │             ╱╲                    │  ║
║ │            ╱  ╲                   │  ║
║ │  ──────────────────────           │  ║
║ │  $4.1M  $5.8M  $7.2M             │  ║
║ └─────────────────────────────────┘  ║
║                                       ║
║ [Sensitivity] [Narratives] [Share]  ║
║                                       ║
╚═══════════════════════════════════════╝
```

---

## 8. TESTING STRATEGY

### 8.1 Test Pyramid

```
                    △
                  /   \
                 / E2E  \        5% of tests
                /         \      (Full workflows)
               ─────────────
              /  Integration \   20% of tests
             /                \  (DB + LLM + API)
            ──────────────────
           /      Unit         \ 75% of tests
          /                      \ (Functions, logic)
         ──────────────────────────
```

### 8.2 Test Categories

**Unit Tests** (75%):

```python
# tests/unit/test_semantic_layer_manager.py
import pytest
from src.frame_engine.semantic_layer import SemanticLayerManager

class TestSemanticLayerManager:
    @pytest.fixture
    def manager(self):
        return SemanticLayerManager(tenant_id='test_tenant')
    
    def test_get_metric_returns_sql(self, manager):
        """Verify semantic metric retrieval"""
        result = manager.get_metric('annual_recurring_revenue')
        assert result is not None
        assert 'SUM' in result
    
    def test_get_metric_nonexistent_raises_error(self, manager):
        """Verify error for missing metrics"""
        with pytest.raises(ValueError):
            manager.get_metric('nonexistent_metric')
    
    def test_validate_metric_freshness(self, manager):
        """Verify data freshness assessment"""
        freshness = manager.validate_metric_freshness('annual_recurring_revenue')
        assert 'is_fresh' in freshness
        assert 'last_updated' in freshness
        assert 'data_lag_hours' in freshness

# tests/unit/test_dynamic_field_engine.py
def test_infer_field_valid_expression():
    """LLM inference produces valid SQL"""
    engine = DynamicFieldEngine(semantic_layer, llm_provider)
    field = engine.infer_field('revenue_per_customer', {
        'available_metrics': ['total_revenue', 'customer_count']
    })
    assert field.validation_score > 0.7
    assert field.expression is not None

def test_validate_expression_rejects_injection():
    """SQL injection prevention"""
    engine = DynamicFieldEngine(semantic_layer, llm_provider)
    result = engine._validate_expression("DROP TABLE customers;")
    assert not result['checks']['injection_safe']

# tests/unit/test_monte_carlo.py
def test_simulation_results_distribution():
    """Verify simulation produces correct distributions"""
    simulator = MonteCarloSimulator()
    results = simulator.run_simulation(
        scenario_data,
        assumptions={'rate': Normal(mean=0.05, std_dev=0.02)},
        num_iterations=10000
    )
    
    # Check normality (should be approximately normal)
    assert results.percentile_5 < results.mean
    assert results.mean < results.percentile_95
    assert results.confidence_95_lower < results.percentile_5
```

**Integration Tests** (20%):

```python
# tests/integration/test_forecast_end_to_end.py
@pytest.mark.integration
def test_full_forecast_pipeline(db_session, supabase_client, vllm_server):
    """End-to-end: Intent → FRAME → SQL → Monte Carlo → Results"""
    
    # Setup
    tenant = create_test_tenant(db_session)
    semantic_layer = load_semantic_layer(tenant.id)
    frame = FrameEngine(semantic_layer, vllm_server)
    
    # Execute
    user_query = "Forecast Q4 revenue with 15% growth assumption"
    intent = frame.extract_intent(user_query)
    fields = frame.retrieve_fields(intent)
    sql = frame.generate_sql(intent, fields)
    results = frame.run_simulation(sql)
    
    # Assert
    assert results.mean > 0
    assert results.confidence_95_lower < results.mean < results.confidence_95_upper
    assert len(results.all_iterations) == 10000

@pytest.mark.integration
def test_dynamic_field_promotion_workflow(db_session, supabase_client):
    """Test: Create dynamic field → Validate → Promote to semantic"""
    
    # Create dynamic field
    dynamic = DynamicField(
        name='test_metric',
        expression='SUM(x) / COUNT(y)',
        tenant_id=test_tenant.id
    )
    db_session.add(dynamic)
    db_session.commit()
    
    # Promote
    promote_to_semantic(db_session, dynamic.id, approver_id=admin_user.id)
    
    # Verify
    semantic = db_session.query(SemanticMetric).filter_by(
        name='test_metric'
    ).first()
    assert semantic is not None
    assert semantic.validation_status == 'promoted'
```

**E2E Tests** (5%):

```python
# tests/e2e/test_user_workflows.py
import pytest
from playwright.async_api import async_playwright

@pytest.mark.e2e
async def test_analyst_creates_forecast_and_shares():
    """Full user workflow: Create forecast → Review → Share"""
    
    async with async_playwright() as p:
        browser = await p.chromium.launch()
        page = await browser.new_page()
        
        # Login
        await page.goto("http://localhost:3000")
        await page.fill('[data-testid="email"]', "analyst@venture.com")
        await page.fill('[data-testid="password"]', "testpass123")
        await page.click('[data-testid="login-button"]')
        await page.wait_for_selector('[data-testid="dashboard"]')
        
        # Create forecast
        await page.click('[data-testid="new-forecast"]')
        await page.fill('[data-testid="chat-input"]', 
            "Create revenue forecast: base case 50 new customers/month")
        await page.click('[data-testid="send"]')
        
        # Wait for results
        await page.wait_for_selector('[data-testid="distribution-chart"]')
        
        # Share
        await page.click('[data-testid="share-button"]')
        await page.fill('[data-testid="share-email"]', "cfo@venture.com")
        await page.click('[data-testid="send-share"]')
        
        # Verify
        share_success = await page.locator('[data-testid="share-success"]')
        assert share_success.is_visible()
        
        await browser.close()
```

### 8.3 Test Data & Fixtures

```python
# tests/conftest.py
@pytest.fixture
def test_tenant():
    return Tenant(
        id=UUID('12345678-1234-1234-1234-123456789012'),
        organization_name='Test Venture Corp',
        plan_type='team'
    )

@pytest.fixture
def semantic_layer_sample():
    """Pre-loaded semantic layer for testing"""
    return {
        'metrics': {
            'arr': 'SUM(contracts.amount)',
            'churn_rate': 'COUNT(canceled) / COUNT(active)',
            'burn_rate': 'SUM(expenses) - SUM(revenue)'
        },
        'dimensions': {
            'month': 'DATE_TRUNC("month", date)',
            'cohort': 'DATE_TRUNC("month", signup_date)'
        }
    }

@pytest.fixture
def mock_vllm():
    """Mock vLLM for testing without GPU"""
    with patch('vllm.LLM') as mock:
        mock.return_value.generate.return_value = [
            'SUM(revenue) / COUNT(customers)'
        ]
        yield mock
```

---

## 9. RISK MITIGATION

### 9.1 LLM Inference Failures

**Risk**: LLM returns invalid SQL, non-existent metrics, hallucinated assumptions

**Mitigation**:

```python
class InferenceFallbackStrategy:
    def infer_with_fallback(self, field_name: str, context: Dict):
        """
        Attempt 1: Local vLLM
        Attempt 2: Claude API (fallback)
        Attempt 3: Manual entry prompt (user input)
        """
        
        # Attempt 1: Fast local inference
        try:
            result = self.local_llm.query(prompt, timeout=5.0)
            validation = self.validate_result(result)
            if validation['score'] > 0.85:
                return {'success': True, 'result': result, 'source': 'local_fast'}
        except (Timeout, Exception) as e:
            logger.warning(f"Local inference failed: {e}")
        
        # Attempt 2: Cloud fallback (more reliable)
        try:
            result = self.claude.query(prompt, timeout=10.0)
            validation = self.validate_result(result)
            if validation['score'] > 0.75:
                return {'success': True, 'result': result, 'source': 'claude'}
        except Exception as e:
            logger.warning(f"Claude inference failed: {e}")
        
        # Attempt 3: Manual fallback
        return {
            'success': False,
            'reason': 'LLM inference failed',
            'user_prompt': f"Please manually define '{field_name}'"
        }
```

### 9.2 Monte Carlo Simulation Timeout

**Risk**: Complex scenarios take >30 seconds to simulate

**Mitigation**:

```python
class TimeoutHandler:
    def run_simulation_with_timeout(self, scenario, num_iterations=10000, timeout_sec=30):
        """Adaptive simulation: reduce iterations if time-constrained"""
        
        start_time = time.time()
        target_iterations = num_iterations
        
        # Run 1000 iterations to estimate time
        test_results = self.run_iterations(scenario, 1000)
        test_time = time.time() - start_time
        
        estimated_total_time = test_time * (target_iterations / 1000)
        
        if estimated_total_time > timeout_sec:
            # Adjust iterations to fit within timeout
            adjusted_iterations = int(1000 * (timeout_sec / estimated_total_time))
            logger.warning(f"Reducing iterations from {target_iterations} to {adjusted_iterations}")
            target_iterations = adjusted_iterations
        
        # Run full simulation
        results = self.run_iterations(scenario, target_iterations)
        results['iterations_completed'] = target_iterations
        
        return results
```

### 9.3 Data Integrity (Semantic Layer Versioning)

**Risk**: Metric definition changes break historical forecasts

**Mitigation**:

```python
# Immutable versioning
CREATE TABLE semantic_metrics (
    ...
    version INT NOT NULL,
    version_created_at TIMESTAMP,
    version_history JSONB,  -- Complete history
    ...
);

# Forecasts store metric version used
CREATE TABLE forecast_scenarios (
    ...
    semantic_metric_versions JSONB,  -- {arr: {metric_id: m_123, version: 2}, ...}
    ...
);

# Comparison: Historical vs. Current
def compare_forecast_with_current_definitions(scenario_id):
    """
    Replay forecast using current metric definitions.
    Alert if results differ significantly.
    """
    scenario = db.query(ForecastScenario).filter_by(id=scenario_id).first()
    
    original_results = scenario.simulation_results
    original_metrics_versions = scenario.semantic_metric_versions
    
    # Re-run with current metric definitions
    current_results = replay_forecast(
        scenario.base_sql,
        use_current_metric_versions=True
    )
    
    # Compare
    deviation = abs(original_results.mean - current_results.mean) / original_results.mean
    
    if deviation > 0.05:  # > 5% change
        alert(
            f"Forecast {scenario_id} would produce {deviation*100:.1f}% different results "
            f"if re-run with current metric definitions. Metric versions changed: "
            f"{compare_versions(original_metrics_versions)}"
        )
```

---

## 10. SUCCESS METRICS & KPIS

### Product Metrics

```
# Adoption
- Weekly active users (WAU) per tenant
- Monthly recurring revenue (MRR)
- Churn rate (target: <5% monthly)
- Net revenue retention (target: >110%)

# Engagement
- Forecasts created per week (per user)
- Average time per forecast creation (target: <10 min)
- Share rate (% forecasts shared with stakeholders)
- Field promotion rate (% dynamic fields promoted to semantic)

# Quality
- Forecast accuracy (backtest: actual vs. predicted, target MAPE: <10%)
- LLM inference success rate (target: >95%)
- Data freshness score (target: >90%)
- User satisfaction (NPS target: >40)
```

### Business Metrics

```
# Revenue
- ARPU (average revenue per user): Target $5K/month (usage-based)
- CAC (customer acquisition cost): Target <$2,000
- LTV: Target $60,000+ (12 months)
- LTV/CAC ratio: Target >30x

# Growth
- MoM growth rate: Target 15% (first 12 months)
- Number of tenants: Target 50+ by end of Year 1
- Expansion revenue: Target 30%+ (multi-team adoption)

# Operations
- Platform uptime: Target 99.9%
- P95 latency (forecast creation): Target <10 seconds
- LLM cost per forecast: Target <$1
```

---

## CONTINUED: END OF PART 2

**Part 2 complete.**

✅ **Part 1 covers**: Executive Summary, User Personas, Workflows, FRAME Interface, FRAME Engine, Data Model
✅ **Part 2 covers**: Security, Observability, CI/CD, UI/UX Flows, Testing, Risk Mitigation, Success Metrics

---

## NEXT STEPS

1. **Design Reviews** (Week 1): Review this PRD with product, engineering, data teams
2. **Architecture Decisions** (Week 2): Finalize local vLLM vs. Claude cost/benefit trade-offs
3. **Schema Finalization** (Week 2-3): Database design review, indexing strategy
4. **API Spec** (Week 3): Detailed OpenAPI specification for endpoints
5. **Frontend Design System** (Week 3-4): Component library, Figma handoff
6. **Sprint Planning** (Week 4): Break into 2-week sprints, assign ownership

---

**PRD is ready for development. Questions or clarifications needed?**
