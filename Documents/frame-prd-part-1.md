# FRAME: AI-Powered Business Forecasting Platform
## Comprehensive Product Requirements Document - PART 1

**Version**: 2.0  
**Status**: For Development  
**Last Updated**: November 7, 2025  
**Target Launch**: Q2 2026  
**Primary Cloud**: Railway + Supabase  
**LLM Strategy**: Hybrid (Local vLLM + Anthropic Claude 3.5 Sonnet with intelligent fallback)

---

## EXECUTIVE SUMMARY

### Product Vision

FRAME is a **decision velocity engine for venture capital-backed scenario planning and financial projections**. It combines natural language processing with probabilistic forecasting, enabling non-technical users to compose complex what-if scenarios, run Monte Carlo simulations, and generate defensible business forecasts in minutes—not hours.

**Core Promise**: *"From idea to defensible forecast in under 5 minutes, with complete transparency and auditability."*

### Target Market

**Primary**: Venture Capital and PE firms, corporate venture teams, and venture-backed SaaS companies conducting scenario analysis, financial modeling, and strategic planning.

**Secondary** (Phase 2): CPG companies, Retail enterprises, and other data-driven organizations.

### Key Differentiators

1. **FRAME Engine**: Combines semantic trust (pre-defined metrics) with dynamic flexibility (LLM-inferred fields), enabling ad-hoc queries without losing governance
2. **Decision Velocity**: Natural language → SQL → Forecast in <30 seconds (MVP), <10 seconds (mature)
3. **Transparency by Design**: Every forecast shows lineage, assumptions, data freshness, dynamic fields created, and confidence scores
4. **Multi-Tenant LLM Strategy**: Different tenants can run local models or cloud APIs; platform intelligently routes based on performance and cost
5. **Extensible Calculations**: Python custom transforms with sandboxing; R support planned for Phase 2
6. **Usage-Based Economics**: Pay for what you use; favorable unit economics for growth forecasts

---

## USER PERSONAS

### Persona 1: VP of Finance / VP of Strategy (Decision-Maker)
**Goals**: 
- Run multiple what-if scenarios quickly to support board meetings
- Understand risk profiles (upside/downside) for investment decisions
- Compare strategic options (M&A, product launches, pricing changes) objectively

**Pain Points**:
- Relies on analysts for manual spreadsheet modeling (slow, error-prone)
- Can't easily test new assumptions or explore tail scenarios
- Doesn't have visibility into how forecasts are constructed

**FRAME Usage**:
- Asks natural language questions: *"What if we acquire [company]? What's the revenue impact by year?"*
- Reviews generated reports with confidence intervals and sensitivities
- Shares forecasts with board in standardized format

---

### Persona 2: Financial Analyst / Business Operations Analyst
**Goals**:
- Build scenario models quickly without writing SQL
- Validate assumptions using historical data
- Promote validated dynamic fields to the semantic layer for team reuse

**Pain Points**:
- Spends 40% of time on formula entry and validation, not analysis
- Lacks governance mechanisms to prevent ad-hoc metric sprawl
- Can't easily explain forecast methodology to non-technical stakeholders

**FRAME Usage**:
- Builds scenarios via FRAME interface (no SQL required)
- Reviews FRAME Engine's transparency reports to validate inferences
- Promotes high-confidence dynamic fields to semantic layer after backtesting
- Uses semantic layer to compose complex forecasts from trusted building blocks

---

### Persona 3: Chief Data Officer / Data Engineering Lead
**Goals**:
- Maintain data quality and governance across all forecasts
- Monitor LLM inference quality and cost
- Manage semantic layer evolution (promotion, version control, deprecation)

**Pain Points**:
- Needs visibility into which LLMs are used per tenant (cost + performance)
- Must audit dynamic field creations for compliance
- Requires structured promotion workflow to prevent technical debt

**FRAME Usage**:
- Governance dashboard: Monitor field promotions, LLM performance, data freshness
- Semantic layer admin: Approve/reject promotions, manage versions
- Observability: Track LLM costs per tenant, inference latency, accuracy metrics
- Role-based access control: Define who can create/promote/delete fields

---

### Persona 4: Founder / Operator (Executive User)
**Goals**:
- Quickly test strategic hypotheses (pricing, go-to-market, fundraising scenarios)
- Share forecasts with investors/partners in professional format
- Understand sensitivity (which assumptions matter most)

**Pain Points**:
- No technical skills; relies entirely on analysts for modeling
- Needs quick turnaround (decisions made daily)
- Skeptical of "black box" forecasts

**FRAME Usage**:
- Natural language queries (no training needed)
- One-click narrative reports with recommendations
- Views sensitivity analysis to understand key drivers
- Shares PDF/dashboards with stakeholders

---

## USER STORIES & WORKFLOWS

### Story 1: Venture Analyst Builds a Scenario

**As a**: Financial analyst planning Series B fundraise  
**I want to**: Create a revenue forecast assuming 3 different go-to-market strategies  
**So that**: I can present optimistic/conservative/base case to investors

**Acceptance Criteria**:
- [ ] Can compose 3 scenarios via natural language in < 5 minutes
- [ ] Each scenario shows 95% confidence interval
- [ ] Sensitivity analysis shows which assumptions drive variance
- [ ] Can export PDF report with narrative
- [ ] Transparency report shows which metrics are semantic vs. dynamic

**Workflow**:

```
1. User opens FRAME chat interface
2. Enters prompt:
   "Create three revenue forecasts for 2026:
    - Conservative: No new logos, existing customers churn 2%
    - Base Case: Add 50 new customers, 1% churn
    - Aggressive: Add 100 new customers, new product, 0% churn"
   
3. FRAME extracts intent:
   - base_metric: annual_recurring_revenue (ARR)
   - dimensions: [go_to_market_strategy, month]
   - scenarios: [conservative, base, aggressive]
   - scenario_params: {...}
   
4. FRAME Engine retrieves fields:
   - ✓ ARR (semantic metric)
   - ✓ customer_churn (semantic metric)
   - ✓ new_customer_acquisition_rate (semantic metric)
   - ⊙ revenue_per_new_customer (dynamic - inferred)
   - ⊙ churn_rate_by_cohort (dynamic - inferred)
   
5. FRAME validates dynamic fields, generates SQL
   
6. FRAME runs Monte Carlo (10,000 iterations per scenario)
   
7. FRAME displays results:
   - [Distribution chart: All 3 scenarios overlaid]
   - [Tornado chart: Sensitivity analysis]
   - [Table: Mean, median, 5th/95th percentiles]
   - [Transparency: Semantic fields used, dynamic fields created]
   - [Data quality: Freshness, warnings]
   
8. User reviews and clicks "Promote dynamic fields to semantic layer"
   
9. Data governance admin reviews promotion, approves
   
10. Analyst exports PDF report with narrative
```

---

### Story 2: CEO Reviews Forecast & Explores a New Assumption

**As a**: CEO of Series A SaaS company  
**I want to**: Understand impact of raising prices 15% mid-year  
**So that**: I can decide pricing strategy for investor conversations

**Acceptance Criteria**:
- [ ] Can ask follow-up question without re-building forecast
- [ ] System shows what changed (price elasticity applied)
- [ ] Comparison view shows old vs. new scenario side-by-side
- [ ] Confidence score reflects uncertainty in price elasticity assumption

**Workflow**:

```
1. CEO viewing Series A revenue forecast from analyst
2. Asks FRAME: "What if we raised prices 15% in June?"
3. FRAME extracts: new_price_assumption = 0.15
4. FRAME Engine:
   - Retrieves base forecast
   - Infers price elasticity (from historical data + LLM)
   - Creates dynamic field: revenue_with_price_increase
   - Calculates: base_revenue * (1 + 0.15) * (1 - elasticity_factor)
   
5. FRAME displays side-by-side comparison:
   [Original Scenario]      [With 15% Price Increase]
   Mean: $5.2M ARR          Mean: $4.9M ARR (-6% volume loss)
   5th%ile: $4.1M           5th%ile: $3.8M
   95th%ile: $6.3M          95th%ile: $6.0M
   
6. FRAME shows transparency:
   "Applied price elasticity of -0.40 (1% price increase = 0.4% volume loss).
    This elasticity is inferred from historical data + industry benchmarks.
    Confidence: 72% (elasticity is inherently uncertain)"
    
7. CEO shares screenshot or exports comparison
```

---

### Story 3: Data Team Promotes Dynamic Field to Semantic Layer

**As a**: Data governance admin  
**I want to**: Review and approve analyst's dynamic field for promotion  
**So that**: It becomes a reusable, trusted metric for all future forecasts

**Acceptance Criteria**:
- [ ] Can see field definition, validation history, backtest accuracy
- [ ] Can compare against existing similar metrics
- [ ] Can set approval status (approved/rejected/needs_revision)
- [ ] Approved field appears in semantic layer for all users
- [ ] Audit log captures decision + timestamp + approver

**Workflow**:

```
1. Analyst submits dynamic field "customer_cohort_ltv" for promotion
2. Promotion appears in Governance Dashboard queue
3. Data admin clicks on promotion request
4. System shows:
   - Field definition: "SUM(customer_value_by_cohort) / customer_count"
   - Created by: analyst@company.com
   - Created at: 2025-11-07 14:32 UTC
   - Used in: 3 forecasts
   - Backtest accuracy: 87% MAPE (vs. actual LTV)
   - Validation score: 0.92
   - Data freshness: customer_value table updated today ✓
   
5. Admin reviews:
   - ✓ Definition matches business intent
   - ✓ Accuracy is acceptable (87%)
   - ✓ No conflicts with existing metrics
   
6. Admin clicks "Approve" with comment: "Validated against 2024 cohort data"
7. Field promoted to semantic_metrics table
8. All users notified: "customer_cohort_ltv now available in semantic layer"
9. Audit log entry: {approver, timestamp, decision, reason}
```

---

### Story 4: Founder Explores Sensitivity (Which Assumptions Matter?)

**As a**: Founder of growth-stage startup  
**I want to**: Understand which assumptions have the biggest impact on revenue  
**So that**: I know where to focus operational efforts

**Acceptance Criteria**:
- [ ] Tornado chart shows ranked assumptions by sensitivity
- [ ] Can click each assumption to see impact range
- [ ] Can adjust assumption and see real-time impact
- [ ] Narrative explains top 3 drivers

**Workflow**:

```
1. Founder viewing 2026 revenue forecast
2. Clicks "Sensitivity Analysis" tab
3. System displays tornado chart:

   [Tornado Chart Ranked by Impact]
   1. ████████████████ New customer acquisition rate (38% of variance)
   2. ███████████ Customer churn rate (22% of variance)
   3. ██████████ Average contract value (18% of variance)
   4. ██████ Product feature adoption (12% of variance)
   5. ████ Seasonality factor (10% of variance)
   
4. Founder hovers on "New customer acquisition rate"
5. Chart shows range: Low (10/month) → High (50/month)
   Impact on revenue: $3.8M (low) → $6.5M (high)
   
6. Founder asks FRAME: "What if we hire aggressive sales team and get 80/month?"
7. FRAME updates sensitivity chart in real-time
8. New customer acquisition moves to top driver at 52% impact
9. Narrative updates: "Doubling sales hires would increase revenue ceiling 
   to $7.2M but adds $1.5M sales cost. ROI depends on customer LTV..."
```

---

## FRAME INTERFACE SPECIFICATIONS

### 1.1 Chat Interface (Primary UX)

**Component**: Natural language scenario input  
**Location**: Left sidebar, main chat area

**Capabilities**:
- Accept free-form English prompts for scenario creation
- Auto-suggest based on:
  - Recent forecasts
  - Common scenario patterns for VC (acquisition, pricing, burn rate)
  - Available semantic metrics
- Display thinking/streaming responses (user sees LLM reasoning as it happens)
- Show placeholder progress: "Retrieving fields..." → "Inferring dynamic fields..." → "Generating SQL..." → "Running simulations..."

**Example Prompts**:
```
"Create a 24-month cash runway forecast assuming we burn $500K/month but reduce burn by 10% each quarter"

"What if we acquire [competitor]? Add $2M ARR from day 1, reduce churn by 2%, add $200K integration costs"

"Three scenarios: Conservative (current burn), Base (we fundraise in Q2), Aggressive (we get customers + profitability)"

"Compare three pricing models: Freemium, Mid-market, Enterprise. What's the ARR impact?"
```

**UI**:
```
┌─────────────────────────────────────────────────────┐
│ FRAME                                         [Menu] │
├─────────────────────────────────────────────────────┤
│                                                     │
│  Analyst: "Create a burn rate forecast             │
│  assuming we reduce operating costs 15%             │
│  but still maintain product roadmap"                │
│                                                     │
│  [Thinking...]                                      │
│  ⟳ Extracting intent...                             │
│  ⟳ Retrieving semantic metrics...                   │
│  ⟳ Inferring dynamic fields...                      │
│  ⟳ Generating SQL...                                │
│  ⟳ Running 10,000 simulations...                    │
│                                                     │
│  [Results loaded - see below]                       │
│                                                     │
├─────────────────────────────────────────────────────┤
│ [Type your scenario...]                             │
└─────────────────────────────────────────────────────┘
```

---

### 1.2 Results Display

**Components**:
1. **Summary Card**: Mean, median, 5th/95th percentiles
2. **Distribution Chart**: Histogram of Monte Carlo results
3. **Tornado Chart**: Sensitivity ranking
4. **Comparison Panel**: Side-by-side scenarios
5. **Transparency Report**: (Expandable) Semantic metrics, dynamic fields, data freshness
6. **Narrative**: LLM-generated explanation
7. **Actions**: Export, promote dynamic fields, save scenario

**Layout**:
```
┌──────────────────────────────────────────────────────────┐
│ FORECAST RESULTS: Series A Burn Rate Projection          │
├──────────────────────────────────────────────────────────┤
│                                                          │
│ [Summary Metrics]                                        │
│ Mean: $9.2M cash remaining  95% CI: $7.1M - $11.5M     │
│ Runway: 24 months          Burn rate trend: Declining   │
│                                                          │
│ [Distribution Chart] [Tornado Chart] [Comparison]       │
│                                                          │
│ [Expand] TRANSPARENCY REPORT                             │
│   └─ Semantic metrics used (3)                           │
│   └─ Dynamic fields created (2)                          │
│   └─ Data freshness assessment                           │
│   └─ Assumptions summary                                 │
│                                                          │
│ [Narrative & Recommendations]                            │
│ "Based on 15% cost reduction, you'll have..."            │
│                                                          │
│ [Export PDF] [Promote Fields] [Save Scenario]           │
└──────────────────────────────────────────────────────────┘
```

---

### 1.3 Multi-Scenario Comparison

**Interaction**:
- User creates 3+ scenarios
- System generates variant SQL for each (same semantic base, different adjustments)
- Displays side-by-side comparison

**Example**:
```
SCENARIO COMPARISON: Revenue Forecast 2026

                Conservative    Base Case    Aggressive
ARR (mean)       $4.2M          $5.8M        $7.5M
5th percentile   $2.8M          $4.1M        $5.2M
95th percentile  $5.6M          $7.2M        $9.8M

Drivers:
New Customers    30/month       50/month     100/month
Churn Rate       3%             2%           1%
Price Point      $50K           $75K         $100K

Upside Risk      +33%           +24%         +31%
Downside Risk    -33%           -29%         -31%

[Switch to Detail View] [Export Comparison] [Save All Scenarios]
```

---

## FRAME ENGINE SPECIFICATIONS

### 2.1 Semantic Layer Manager

**Responsibility**: Manage pre-defined metrics and dimensions  
**Trust Level**: Highest (approved, audited, versioned)

**Data Structures**:

```yaml
semantic_metrics:
  - id: m_arr_001
    tenant_id: t_venture_corp_1
    name: annual_recurring_revenue
    description: "Sum of all active customer contracts annualized"
    sql: "SUM(contracts.amount) WHERE contract_status = 'active' AND contract_start_date <= CURRENT_DATE AND contract_end_date > CURRENT_DATE"
    domain: revenue
    data_sources:
      - table: contracts
        columns: [amount, contract_status, contract_start_date, contract_end_date]
    validation_status: approved
    accuracy_backtest_mape: 0.08  # 8% mean absolute percentage error
    last_accuracy_check: 2025-11-07
    created_by: data_team@venture.com
    created_at: 2025-10-01
    promoted_at: 2025-10-15
    versions:
      - v1: Initial definition
      - v2: Added contract_status filter (2025-10-20)
    
  - id: m_churn_001
    tenant_id: t_venture_corp_1
    name: monthly_churn_rate
    description: "Percentage of customers lost each month"
    sql: "COUNT(DISTINCT canceled_customers) / COUNT(DISTINCT active_customers_prev_month)"
    validation_status: approved
    accuracy_backtest_mape: 0.12
    
  - id: m_burn_rate_001
    tenant_id: t_venture_corp_1
    name: monthly_burn_rate
    description: "Monthly cash outflow"
    sql: "SUM(expenses) - SUM(revenue)"
    data_sources:
      - table: expenses
      - table: revenue
    validation_status: approved

semantic_dimensions:
  - id: d_cohort_001
    tenant_id: t_venture_corp_1
    name: customer_cohort
    description: "Customer acquisition cohort (by month)"
    sql: "DATE_TRUNC('month', customer_signup_date)"
    cardinality: 24  # approximately 24 months of customer cohorts
    
  - id: d_product_001
    tenant_id: t_venture_corp_1
    name: product_line
    description: "Product category"
    sql: "products.category"
    cardinality: 12

semantic_relationships:
  - id: rel_001
    tenant_id: t_venture_corp_1
    from_table: contracts
    to_table: customers
    join_condition: "contracts.customer_id = customers.id"
    cardinality: one_to_many
    
  - id: rel_002
    tenant_id: t_venture_corp_1
    from_table: customers
    to_table: customer_cohort
    join_condition: "DATE_TRUNC('month', customers.signup_date) = customer_cohort.month"
    cardinality: many_to_one
```

**Methods**:

```python
class SemanticLayerManager:
    def get_metric(self, metric_name: str) -> SemanticMetric:
        """Retrieve trusted metric definition"""
        
    def list_metrics(self, domain: str = None) -> List[SemanticMetric]:
        """List all available metrics, optionally filtered by domain"""
        
    def get_metric_sql(self, metric_name: str) -> str:
        """Get the SQL definition of a metric"""
        
    def validate_metric_freshness(self, metric_name: str) -> Dict:
        """Check how fresh the underlying data is"""
        return {
            'is_fresh': True/False,
            'last_updated': timestamp,
            'data_lag_hours': 0.5,
            'warnings': []
        }
    
    def backtest_metric(self, metric_name: str) -> Dict:
        """Compare forecast vs. actual for accuracy assessment"""
        return {
            'mape': 0.08,
            'direction_accuracy': 0.92,
            'coverage_95_ci': 0.95
        }
```

---

### 2.2 Dynamic Field Engine

**Responsibility**: Create fields on-the-fly using LLM inference  
**Trust Level**: Medium (inferred, validated, but not yet promoted)

**Workflow**:

```
1. FRAME extracts intent: "What metrics do we need?"
2. FRAME checks semantic layer: "Which ones exist?"
3. For missing metrics: FRAME calls DynamicFieldEngine
4. LLM generates SQL/expression
5. DynamicFieldEngine validates:
   - SQL syntax correct?
   - No SQL injection risks?
   - Executable within SLA (<5 seconds)?
   - Mathematically sound?
6. Return validated field + confidence score
7. If confidence > 85%: auto-use in forecast
8. If confidence 70-85%: show warning + ask user to confirm
9. If confidence < 70%: fall back to manual entry
```

**LLM Prompt Template** (for field inference):

```python
SYSTEM_PROMPT = """
You are an expert data analyst and SQL writer. Your job is to infer 
how to calculate a business metric based on available data.

CONSTRAINTS:
- Use only tables and columns provided (no cross-database queries)
- Write safe, optimized SQL (no complex window functions)
- Return ONLY the SQL expression, no explanations
- Expressions should be composable (can be nested)
- Handle NULL values gracefully

EXAMPLES:
Input: "Customer Lifetime Value by cohort"
Available: customers(id, signup_date), contracts(customer_id, amount, end_date)
Output: SUM(contracts.amount) / COUNT(DISTINCT customers.id)

Input: "Monthly retention rate"
Available: customers(id, active), months(month_date)
Output: COUNT(DISTINCT CASE WHEN customers.active = true THEN customers.id END) / COUNT(DISTINCT customers.id)
"""

USER_PROMPT = f"""
Field name: {field_name}
Description: {field_description}
Context: {scenario_context}

Available tables & columns:
{available_schema}

Infer the SQL expression to calculate this field.
"""
```

**LLM Call with Fallback**:

```python
class DynamicFieldEngine:
    def infer_field(self, field_name: str, context: Dict) -> DynamicField:
        """Infer field definition via LLM"""
        
        # Try local LLM first (faster, cheaper)
        try:
            response = self.local_llm.query(
                system_prompt=SYSTEM_PROMPT,
                user_prompt=USER_PROMPT,
                timeout=5.0
            )
            source = "local_vllm"
        except Timeout:
            # Fallback to cloud LLM
            response = self.claude.query(
                system_prompt=SYSTEM_PROMPT,
                user_prompt=USER_PROMPT,
                timeout=10.0
            )
            source = "claude_3_5_sonnet"
        
        # Validate inferred expression
        validation = self._validate_expression(response)
        
        return DynamicField(
            name=field_name,
            expression=response,
            source=source,
            validation_score=validation['score'],
            validation_warnings=validation['warnings'],
            created_at=datetime.now()
        )
    
    def _validate_expression(self, expr: str) -> Dict:
        """Check SQL/expression for safety & correctness"""
        
        checks = {
            'syntax_valid': self._check_sql_syntax(expr),
            'injection_safe': not any(x in expr.lower() for x in ['drop', 'delete', 'truncate']),
            'performance_ok': self._estimate_query_time(expr) < 5.0,
            'mathematically_sound': self._check_math(expr)
        }
        
        score = sum(checks.values()) / len(checks)  # 0-1
        warnings = [k for k, v in checks.items() if not v]
        
        return {'score': score, 'warnings': warnings}
```

---

### 2.3 Scenario SQL Generator

**Responsibility**: Convert intent + adjustments into executable SQL  
**Output**: Parameterized query ready for Monte Carlo

**Example Generation**:

```python
class ScenarioSQLGenerator:
    def generate_scenario_sql(self, scenario_spec: Dict) -> str:
        """
        Input:
        {
            'base_metric': 'annual_recurring_revenue',
            'scenario_params': {
                'new_customer_acquisition': 0.25,  # +25% vs. baseline
                'churn_rate': -0.02,  # -2 percentage points
                'price_increase': 0.15  # +15%
            },
            'temporal_scope': '24 months',
            'dimensions': ['month', 'product_line']
        }
        
        Output: SQL that applies scenario
        """
        
        base_sql = self.semantic_layer.get_metric_sql(
            scenario_spec['base_metric']
        )
        
        # Build adjustment multipliers
        multipliers = self._build_multipliers(scenario_spec['scenario_params'])
        
        final_sql = f"""
        WITH base_forecast AS (
            {base_sql}
        ),
        
        with_adjustments AS (
            SELECT 
                *,
                {multipliers} as scenario_multiplier
            FROM base_forecast
        ),
        
        scenario_applied AS (
            SELECT 
                *,
                base_output * scenario_multiplier as scenario_output
            FROM with_adjustments
            WHERE month <= CURRENT_DATE + INTERVAL '24 months'
        )
        
        SELECT * FROM scenario_applied
        """
        
        return final_sql
```

---

### 2.4 Monte Carlo Simulator

**Responsibility**: Run probabilistic simulations  
**Configuration**: 10,000 iterations per scenario (configurable)

**Algorithm**:

```python
class MonteCarloSimulator:
    def run_simulation(self, 
                      scenario_data: pd.DataFrame,
                      assumptions: Dict[str, Distribution],
                      num_iterations: int = 10000) -> SimulationResult:
        """
        Assumptions = {
            'new_customer_acquisition_rate': Normal(mean=50, std_dev=10),
            'churn_rate': Triangular(min=0.01, mode=0.02, max=0.04),
            'price_elasticity': Normal(mean=-0.3, std_dev=0.1)
        }
        """
        
        results = np.zeros(num_iterations)
        
        for i in range(num_iterations):
            # Sample from each distribution
            sample = {
                k: dist.sample() 
                for k, dist in assumptions.items()
            }
            
            # Apply scenario with sampled parameters
            outcome = self._apply_scenario(scenario_data, sample)
            results[i] = outcome
        
        return SimulationResult(
            iterations=results,
            mean=np.mean(results),
            median=np.median(results),
            std_dev=np.std(results),
            percentiles={
                '5th': np.percentile(results, 5),
                '25th': np.percentile(results, 25),
                '75th': np.percentile(results, 75),
                '95th': np.percentile(results, 95)
            },
            confidence_95_lower=np.percentile(results, 2.5),
            confidence_95_upper=np.percentile(results, 97.5)
        )
```

---

## DATA MODEL & SQL SCHEMA

### 3.1 Core Tables

```sql
-- ============================================================
-- TENANTS & ORGANIZATION
-- ============================================================

CREATE TABLE tenants (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_name VARCHAR(255) NOT NULL,
    plan_type ENUM ('starter', 'team', 'enterprise') NOT NULL DEFAULT 'starter',
    
    -- LLM configuration per tenant
    primary_llm_provider ENUM ('local_vllm', 'claude_sonnet') DEFAULT 'local_vllm',
    fallback_llm_provider ENUM ('local_vllm', 'claude_sonnet') DEFAULT 'claude_sonnet',
    local_vllm_endpoint VARCHAR(255),  -- e.g., "http://vllm.tenant-123.internal:8000"
    claude_api_key_encrypted VARCHAR(500),
    
    -- Usage tracking
    monthly_simulations INT DEFAULT 1000,
    monthly_api_calls INT DEFAULT 10000,
    custom_llm_configs JSONB,  -- Extensibility: tenant-specific LLM settings
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(organization_name)
);

CREATE TABLE tenant_users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    user_id UUID NOT NULL,  -- From auth provider (Supabase)
    role ENUM ('admin', 'analyst', 'viewer') NOT NULL,
    
    -- Semantic layer permissions
    can_promote_fields BOOLEAN DEFAULT false,
    can_delete_semantic_metrics BOOLEAN DEFAULT false,
    can_manage_roles BOOLEAN DEFAULT false,
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (tenant_id, user_id),
    INDEX idx_tenant_users (tenant_id)
);

-- ============================================================
-- SEMANTIC LAYER (Trust Foundation)
-- ============================================================

CREATE TABLE semantic_metrics (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    
    name VARCHAR(255) NOT NULL,
    description TEXT,
    domain VARCHAR(100),  -- revenue, cost, churn, acquisition, etc.
    
    -- SQL Definition
    sql_expression TEXT NOT NULL,
    
    -- Data Sources
    source_tables JSONB,  -- [{table: 'contracts', columns: ['amount', 'status']}, ...]
    last_table_refresh JSONB,  -- {contracts: '2025-11-07 14:00 UTC', ...}
    
    -- Validation & Quality
    validation_status ENUM ('predefined', 'dynamic_validated', 'promoted', 'deprecated') DEFAULT 'promoted',
    accuracy_backtest_mape FLOAT,  -- Mean Absolute Percentage Error
    last_accuracy_check TIMESTAMP,
    confidence_score FLOAT DEFAULT 1.0,  -- 0-1
    validation_warnings JSONB,
    
    -- Versioning
    version INT DEFAULT 1,
    version_history JSONB,  -- [{version: 1, definition: '...', changed_at: timestamp, changed_by: user_id}, ...]
    
    -- Governance
    created_by UUID NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    promoted_by UUID,  -- Who approved promotion from dynamic → semantic
    promoted_at TIMESTAMP,
    deprecated_by UUID,
    deprecated_at TIMESTAMP,
    
    UNIQUE(tenant_id, name),
    INDEX idx_semantic_metrics_tenant (tenant_id),
    INDEX idx_semantic_metrics_domain (tenant_id, domain)
);

CREATE TABLE semantic_dimensions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    
    name VARCHAR(255) NOT NULL,
    description TEXT,
    sql_expression TEXT NOT NULL,
    cardinality INT,  -- Approximate number of unique values
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(tenant_id, name),
    INDEX idx_semantic_dimensions (tenant_id)
);

CREATE TABLE semantic_relationships (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    
    from_table VARCHAR(255) NOT NULL,
    to_table VARCHAR(255) NOT NULL,
    join_condition TEXT NOT NULL,
    relationship_type ENUM ('one_to_one', 'one_to_many', 'many_to_one', 'many_to_many'),
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_relationships (tenant_id, from_table, to_table)
);

-- ============================================================
-- DYNAMIC FIELDS (Flexibility Layer)
-- ============================================================

CREATE TABLE dynamic_fields (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    
    field_name VARCHAR(255) NOT NULL,
    description TEXT,
    
    -- Inference metadata
    source VARCHAR(50),  -- 'local_vllm' or 'claude_sonnet'
    inferred_by_llm BOOLEAN DEFAULT true,
    
    -- Definition
    sql_expression TEXT,
    python_expression TEXT,  -- For custom Python transforms
    expression_type ENUM ('sql', 'python') DEFAULT 'sql',
    
    -- Validation
    validation_score FLOAT,  -- 0-1 confidence
    validation_warnings JSONB,
    validation_checks JSONB,  -- {syntax_valid: true, injection_safe: true, ...}
    
    -- Lifecycle
    status ENUM ('created', 'validated', 'used_in_forecast', 'promoted', 'rejected') DEFAULT 'created',
    used_in_forecast_count INT DEFAULT 0,
    
    -- Promotion workflow
    promotion_submitted_at TIMESTAMP,
    promotion_reviewed_by UUID,
    promotion_status ENUM ('pending', 'approved', 'rejected', 'needs_revision'),
    promotion_decision_at TIMESTAMP,
    promotion_reason TEXT,
    
    -- Lineage & Audit
    created_by UUID NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    -- Promotion to semantic layer
    promoted_to_semantic_metric_id UUID REFERENCES semantic_metrics(id),
    promoted_at TIMESTAMP,
    
    session_id VARCHAR(255),  -- Links to forecast session where created
    
    INDEX idx_dynamic_fields_tenant (tenant_id),
    INDEX idx_dynamic_fields_status (tenant_id, status),
    INDEX idx_dynamic_fields_promotion (tenant_id, promotion_status)
);

-- ============================================================
-- SCENARIOS & FORECASTS
-- ============================================================

CREATE TABLE forecast_scenarios (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    
    scenario_name VARCHAR(255) NOT NULL,
    description TEXT,
    
    -- User intent (parsed natural language)
    user_intent_raw TEXT,  -- Original prompt
    intent_parsed JSONB,  -- {base_metric, dimensions, scenario_params, ...}
    
    -- Base metric
    base_metric VARCHAR(255) NOT NULL,
    base_metric_id UUID REFERENCES semantic_metrics(id),
    
    -- Scenario adjustments
    scenario_params JSONB,  -- {new_customer_acquisition: 0.25, churn_rate: -0.02, ...}
    temporal_scope VARCHAR(100),  -- "24 months", "2026", "next_quarter"
    outcome_variables JSON,  -- What we're measuring
    
    -- Semantic vs. dynamic breakdown
    semantic_fields_used JSONB,  -- [{field_name, metric_id, sql}, ...]
    dynamic_fields_used JSONB,  -- [{field_name, dynamic_field_id, sql, validation_score}, ...]
    
    -- Calculation
    final_sql TEXT,
    calculation_status ENUM ('draft', 'pending', 'executing', 'completed', 'failed') DEFAULT 'draft',
    
    -- Assumptions for Monte Carlo
    distribution_assumptions JSONB,  -- {acquisition_rate: {type: 'normal', mean: 50, std_dev: 10}, ...}
    
    -- Metadata
    created_by UUID NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    parent_scenario_id UUID REFERENCES forecast_scenarios(id),  -- For scenario branching
    is_saved BOOLEAN DEFAULT false,
    is_template BOOLEAN DEFAULT false,
    
    INDEX idx_forecast_scenarios_tenant (tenant_id),
    INDEX idx_forecast_scenarios_created (tenant_id, created_at),
    INDEX idx_forecast_scenarios_base_metric (base_metric_id)
);

CREATE TABLE simulation_results (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    scenario_id UUID NOT NULL REFERENCES forecast_scenarios(id) ON DELETE CASCADE,
    tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    
    -- Configuration
    num_iterations INT NOT NULL DEFAULT 10000,
    
    -- Results
    mean FLOAT NOT NULL,
    median FLOAT NOT NULL,
    std_dev FLOAT NOT NULL,
    
    percentile_5 FLOAT NOT NULL,
    percentile_25 FLOAT NOT NULL,
    percentile_75 FLOAT NOT NULL,
    percentile_95 FLOAT NOT NULL,
    
    confidence_95_lower FLOAT NOT NULL,
    confidence_95_upper FLOAT NOT NULL,
    
    min_value FLOAT,
    max_value FLOAT,
    
    -- Full results for charting
    all_iterations FLOAT[],  -- Array of all simulation values
    
    -- Metadata
    execution_time_ms INT,  -- How long did simulation take?
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    INDEX idx_simulation_results_scenario (scenario_id),
    INDEX idx_simulation_results_tenant (tenant_id)
);

-- ============================================================
-- TRANSPARENCY & AUDIT
-- ============================================================

CREATE TABLE forecast_transparency (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    scenario_id UUID NOT NULL REFERENCES forecast_scenarios(id) ON DELETE CASCADE,
    tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    
    -- Lineage report
    semantic_layer_used JSONB,
    dynamic_fields_used JSONB,
    
    -- Data quality assessment
    data_freshness_assessment JSONB,  -- {table: {freshness, last_updated, warnings}, ...}
    data_quality_score FLOAT,
    
    -- Assumptions
    assumptions_summary JSONB,
    
    -- Field promotions from this forecast
    fields_promoted JSONB,  -- [{field_name, promoted_at, promoted_by}, ...]
    
    -- Generated narrative
    narrative_markdown TEXT,
    narrative_generated_by VARCHAR(50),  -- 'claude_sonnet', 'gpt4', etc.
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_transparency_scenario (scenario_id)
);

CREATE TABLE audit_log (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    
    action VARCHAR(100),  -- 'created_forecast', 'promoted_field', 'deleted_metric', ...
    resource_type VARCHAR(50),  -- 'semantic_metric', 'dynamic_field', 'forecast_scenario'
    resource_id UUID,
    
    actor_user_id UUID,
    actor_role VARCHAR(50),
    
    details JSONB,  -- Additional context
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_audit_log_tenant (tenant_id),
    INDEX idx_audit_log_action (tenant_id, action),
    INDEX idx_audit_log_created (tenant_id, created_at)
);

-- ============================================================
-- OBSERVABILITY & MONITORING
-- ============================================================

CREATE TABLE llm_calls (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    scenario_id UUID REFERENCES forecast_scenarios(id),
    
    -- Request
    llm_provider VARCHAR(50),  -- 'local_vllm', 'claude_sonnet'
    llm_model VARCHAR(100),
    prompt_tokens INT,
    completion_tokens INT,
    
    -- Response
    inference_time_ms INT,
    tokens_generated INT,
    
    -- Validation
    output_valid BOOLEAN,
    validation_errors JSONB,
    
    -- Cost (if applicable)
    estimated_cost_usd FLOAT,
    
    -- Weave tracing (W&B integration)
    weave_trace_id VARCHAR(255),
    weave_status ENUM ('pending', 'completed', 'failed'),
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_llm_calls_tenant (tenant_id),
    INDEX idx_llm_calls_provider (llm_provider),
    INDEX idx_llm_calls_created (created_at)
);

CREATE TABLE simulation_performance (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    scenario_id UUID NOT NULL REFERENCES forecast_scenarios(id) ON DELETE CASCADE,
    tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    
    -- Timing breakdown
    sql_generation_ms INT,
    sql_execution_ms INT,
    monte_carlo_simulation_ms INT,
    visualization_generation_ms INT,
    total_time_ms INT,
    
    -- Resource usage
    memory_used_mb INT,
    cpu_percent FLOAT,
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_sim_perf_tenant (tenant_id)
);

-- ============================================================
-- GOVERNANCE INTERFACE STATE
-- ============================================================

CREATE TABLE semantic_layer_notifications (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    
    event_type ENUM ('promotion_pending', 'promotion_approved', 'promotion_rejected', 'metric_deprecated', 'data_quality_issue'),
    resource_id UUID,
    resource_type VARCHAR(50),
    
    title VARCHAR(255),
    message TEXT,
    action_url VARCHAR(500),
    
    -- Read status
    is_read BOOLEAN DEFAULT false,
    read_by UUID,
    read_at TIMESTAMP,
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_notifications_tenant (tenant_id),
    INDEX idx_notifications_unread (tenant_id, is_read)
);
```

---

### 3.2 Standard SQL Operations Users Can Extend

**Goal**: Allow power users (analysts, data engineers) to write custom SQL transforms while maintaining security.

**Permitted Operations**:

```sql
-- ALLOWED: Read-only queries
SELECT ... FROM ... WHERE ... GROUP BY ... ORDER BY ...;
WITH temp_table AS (...) SELECT ... FROM temp_table;

-- ALLOWED: Common aggregations
SUM(), COUNT(), AVG(), MIN(), MAX(), STDDEV()

-- ALLOWED: Window functions
ROW_NUMBER() OVER (...), LAG(), LEAD(), RANK()

-- ALLOWED: Date operations
DATE_TRUNC(), EXTRACT(), DATE_ADD(), CURRENT_DATE

-- ALLOWED: String operations
CONCAT(), SUBSTRING(), UPPER(), LOWER(), REPLACE()

-- ALLOWED: Mathematical
+, -, *, /, %, POWER(), SQRT(), ABS()

-- ALLOWED: Conditional logic
CASE WHEN ... THEN ... END, IF(), COALESCE()

-- NOT ALLOWED: DML/DDL
INSERT, UPDATE, DELETE, DROP, CREATE, ALTER, TRUNCATE

-- NOT ALLOWED: Admin operations
GRANT, REVOKE, SET ROLE, EXPLAIN PLAN

-- NOT ALLOWED: External access
LOAD_FILE(), INTO OUTFILE, sys_exec
```

**Custom Python Transform Example**:

```python
# User writes custom Python to extend a forecast
class CustomTransform:
    """
    Example: Apply custom business logic that's too complex for SQL
    """
    
    def transform(self, base_forecast: pd.DataFrame, params: Dict) -> pd.DataFrame:
        """
        Input: base_forecast DataFrame with columns [month, metric_value, ...]
        Params: {seasonality_factor: 1.1, custom_rule: "if month == 'December' then +25%"}
        Output: Transformed forecast
        """
        result = base_forecast.copy()
        
        # Apply seasonality
        result['adjusted_value'] = result['metric_value'] * params['seasonality_factor']
        
        # Apply custom business logic (safely executed in sandbox)
        if params.get('custom_rule'):
            result.loc[result['month'] == 'December', 'adjusted_value'] *= 1.25
        
        return result
```

---

## CONTINUED IN PART 2

**Part 1 complete. Ready for Part 2?**

This PRD covers:
- ✅ Executive Summary
- ✅ User Personas
- ✅ User Stories & Workflows
- ✅ FRAME Interface Specifications
- ✅ FRAME Engine (Semantic Layer Manager, Dynamic Fields, SQL Generator, Monte Carlo)
- ✅ Data Model & Schema
- ✅ Standard SQL Operations

**Part 2 will cover** (ready to generate):
- Security & Compliance
- Observability (Weights & Biases Weave)
- CI/CD & Deployment (GitHub Actions + Railway)
- UI/UX Flows (Desktop & Mobile PWA screens)
- Testing Strategy
- Risk Mitigation & Fallback Strategies
- Success Metrics & KPIs

**Should I proceed with Part 2 now?**
