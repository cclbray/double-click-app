# FRAME API Specification
## OpenAPI 3.1.0 / Swagger

**Version**: 2.0  
**Base URL**: `https://api.frame.dev/v1` (Production) | `http://localhost:8002/v1` (Local Dev)  
**Authentication**: Bearer Token (JWT) or API Key  
**Response Format**: JSON  

---

## TABLE OF CONTENTS

1. Authentication & Authorization
2. Core Resources
3. Forecast Endpoints
4. Semantic Layer Endpoints
5. Dynamic Fields Endpoints
6. Governance Endpoints
7. Observability Endpoints
8. Error Handling
9. Rate Limiting
10. Complete OpenAPI YAML

---

## 1. AUTHENTICATION & AUTHORIZATION

### Bearer Token (OAuth2)

```
Authorization: Bearer <jwt_token>
```

Token obtained via Supabase authentication:
- Email/Password
- Magic Link
- SSO (SAML 2.0, OpenID Connect)

**JWT Payload Example**:
```json
{
  "sub": "user_12345",
  "tenant_id": "tenant_abc123",
  "email": "analyst@venture.com",
  "role": "analyst",
  "iat": 1699371600,
  "exp": 1699458000
}
```

### API Key Authentication

**For programmatic access**:
```
X-API-Key: sk_live_abc123xyz789
```

Obtain from: Settings → API Keys (generate, rotate every 90 days)

### Role-Based Access Control

```
Role          | Can Create     | Can Promote Fields | Can Delete       | Can Manage Roles
──────────────┼────────────────┼───────────────────┼──────────────────┼─────────────────
viewer        | No             | No                 | No               | No
analyst       | Forecasts      | Yes (auto if >85)  | Own content      | No
data_chief    | All            | All                | All w/ audit     | No
admin         | All            | All                | All              | Yes

# Applied at endpoint level via middleware
@require_role('analyst', 'admin')
def create_forecast():
    ...
```

---

## 2. CORE RESOURCES & DATA MODELS

### Tenant Resource

```json
{
  "id": "tenant_abc123",
  "organization_name": "VentureCorpAI",
  "plan_type": "team",
  "primary_llm_provider": "local_vllm",
  "fallback_llm_provider": "claude_sonnet",
  "monthly_simulations": 1000,
  "monthly_api_calls": 10000,
  "created_at": "2025-10-15T10:30:00Z",
  "updated_at": "2025-11-07T14:22:00Z"
}
```

### Forecast Scenario Resource

```json
{
  "id": "scenario_xyz789",
  "tenant_id": "tenant_abc123",
  "scenario_name": "Series B Revenue Projection",
  "description": "Conservative, Base, Aggressive scenarios",
  "base_metric": "annual_recurring_revenue",
  "base_metric_id": "m_arr_001",
  "intent_raw": "Create 3 scenarios: Conservative (no growth), Base (50 new/month), Aggressive (100 new/month)",
  "intent_parsed": {
    "base_metric": "annual_recurring_revenue",
    "dimensions": ["month", "scenario_type"],
    "scenarios": ["conservative", "base_case", "aggressive"],
    "scenario_params": {
      "conservative": {"new_customers_per_month": 0},
      "base_case": {"new_customers_per_month": 50},
      "aggressive": {"new_customers_per_month": 100}
    }
  },
  "semantic_fields_used": [
    {
      "field_name": "annual_recurring_revenue",
      "metric_id": "m_arr_001",
      "sql": "SUM(contracts.amount)"
    }
  ],
  "dynamic_fields_used": [
    {
      "field_name": "new_customer_revenue_per_month",
      "dynamic_field_id": "df_123",
      "sql": "acquisition_rate * revenue_per_customer",
      "validation_score": 0.91
    }
  ],
  "calculation_status": "completed",
  "created_by": "user_alice_123",
  "created_at": "2025-11-07T14:15:00Z",
  "updated_at": "2025-11-07T14:22:15Z",
  "is_saved": true,
  "is_template": false
}
```

### Simulation Result Resource

```json
{
  "id": "result_sim_123",
  "scenario_id": "scenario_xyz789",
  "tenant_id": "tenant_abc123",
  "num_iterations": 10000,
  "mean": 5800000,
  "median": 5750000,
  "std_dev": 450000,
  "percentile_5": 5100000,
  "percentile_25": 5400000,
  "percentile_75": 6200000,
  "percentile_95": 6500000,
  "confidence_95_lower": 5050000,
  "confidence_95_upper": 6550000,
  "min_value": 4200000,
  "max_value": 7800000,
  "execution_time_ms": 5234,
  "created_at": "2025-11-07T14:22:15Z"
}
```

### Semantic Metric Resource

```json
{
  "id": "m_arr_001",
  "tenant_id": "tenant_abc123",
  "name": "annual_recurring_revenue",
  "description": "Sum of all active customer contracts annualized",
  "domain": "revenue",
  "sql_expression": "SUM(contracts.amount) WHERE contract_status = 'active' AND contract_start_date <= CURRENT_DATE AND contract_end_date > CURRENT_DATE",
  "source_tables": [
    {
      "table": "contracts",
      "columns": ["amount", "contract_status", "contract_start_date", "contract_end_date"]
    }
  ],
  "validation_status": "approved",
  "accuracy_backtest_mape": 0.08,
  "confidence_score": 1.0,
  "version": 2,
  "created_by": "data_team@venture.com",
  "created_at": "2025-10-01T09:00:00Z",
  "promoted_by": "cdo@venture.com",
  "promoted_at": "2025-10-15T14:00:00Z"
}
```

### Dynamic Field Resource

```json
{
  "id": "df_123",
  "tenant_id": "tenant_abc123",
  "field_name": "new_customer_revenue_per_month",
  "description": "Revenue generated per newly acquired customer",
  "source": "local_vllm",
  "expression_type": "sql",
  "sql_expression": "SUM(contracts.amount) / COUNT(DISTINCT new_customers.id)",
  "validation_score": 0.91,
  "validation_warnings": [],
  "status": "validated",
  "used_in_forecast_count": 3,
  "promotion_submitted_at": "2025-11-07T12:00:00Z",
  "promotion_status": "approved",
  "promotion_reviewed_by": "cdo@venture.com",
  "promotion_decision_at": "2025-11-07T14:30:00Z",
  "created_by": "analyst@venture.com",
  "created_at": "2025-11-07T10:15:00Z",
  "promoted_to_semantic_metric_id": "m_new_cust_rev_001",
  "promoted_at": "2025-11-07T14:30:00Z"
}
```

---

## 3. FORECAST ENDPOINTS

### 3.1 Create Forecast (Chat Interface)

**Endpoint**: `POST /forecasts`

**Description**: Create a forecast from natural language intent. Orchestrates intent extraction, field retrieval, dynamic field inference, SQL generation, and Monte Carlo simulation.

**Authentication**: Required (Bearer token or API key)

**Request Body**:

```json
{
  "scenario_name": "Series B Revenue Projection",
  "user_intent": "Create a 3-scenario revenue forecast: Conservative (no new customers), Base case (50 new/month, 2% churn), Aggressive (100 new/month, 1% churn)",
  "base_metric": "annual_recurring_revenue",
  "temporal_scope": "24 months",
  "temporal_start_date": "2025-11-01",
  "temporal_end_date": "2027-11-01",
  "Monte_carlo_iterations": 10000,
  "assumptions": {
    "price_assumption": "stable",
    "seasonality": true,
    "confidence_level": "95%"
  },
  "save_scenario": true,
  "is_template": false
}
```

**Query Parameters**:

```
?stream=true          # Stream results as they are generated (Server-Sent Events)
?return_transparency=true  # Include transparency report in response
```

**Response** (200 OK):

```json
{
  "scenario_id": "scenario_xyz789",
  "intent_extracted": {
    "base_metric": "annual_recurring_revenue",
    "dimensions": ["month", "scenario_type"],
    "scenarios": ["conservative", "base_case", "aggressive"],
    "status": "parsed_successfully"
  },
  "fields_status": {
    "semantic_metrics_found": 2,
    "dynamic_fields_created": 1,
    "dynamic_fields_validation": [
      {
        "field_name": "new_customer_revenue_per_month",
        "validation_score": 0.91,
        "validation_status": "passed",
        "source": "local_vllm"
      }
    ]
  },
  "simulation_results": {
    "scenarios": {
      "conservative": {
        "result_id": "result_sim_001",
        "mean": 4200000,
        "median": 4150000,
        "std_dev": 350000,
        "percentile_5": 3500000,
        "percentile_95": 4900000,
        "confidence_95_lower": 3450000,
        "confidence_95_upper": 4950000
      },
      "base_case": {
        "result_id": "result_sim_002",
        "mean": 5800000,
        "median": 5750000,
        "std_dev": 450000,
        "percentile_5": 5100000,
        "percentile_95": 6500000
      },
      "aggressive": {
        "result_id": "result_sim_003",
        "mean": 7500000,
        "median": 7400000,
        "std_dev": 550000,
        "percentile_5": 6300000,
        "percentile_95": 8700000
      }
    }
  },
  "execution_time": {
    "intent_extraction_ms": 420,
    "field_retrieval_ms": 125,
    "dynamic_field_inference_ms": 1850,
    "sql_generation_ms": 200,
    "simulation_ms": 5200,
    "total_ms": 8195
  },
  "transparency": {
    "semantic_layer_used": [
      {
        "field_name": "annual_recurring_revenue",
        "metric_id": "m_arr_001",
        "sql": "SUM(contracts.amount)...",
        "data_source": "contracts table",
        "last_updated": "2025-11-07T14:00:00Z"
      }
    ],
    "dynamic_fields_used": [...],
    "data_freshness_score": 0.92,
    "data_quality_warnings": []
  },
  "created_at": "2025-11-07T14:22:15Z"
}
```

**Error Responses**:

```json
// 400 Bad Request
{
  "error": "invalid_intent",
  "message": "Could not parse user intent. Please rephrase.",
  "details": {
    "fallback_prompt": "Please manually specify: base metric, dimensions, scenarios"
  }
}

// 429 Too Many Requests
{
  "error": "rate_limit_exceeded",
  "message": "Monthly simulation limit exceeded (1000/1000)",
  "retry_after_days": 23
}

// 500 Internal Server Error
{
  "error": "simulation_failed",
  "message": "Monte Carlo simulation failed to complete within 30 seconds",
  "fallback_action": "Reduce num_iterations to 5000 and retry"
}
```

---

### 3.2 List Forecasts

**Endpoint**: `GET /forecasts`

**Description**: List all forecasts for the current tenant, with pagination and filtering.

**Query Parameters**:

```
?limit=20              # Default: 20, Max: 100
?offset=0              # Pagination offset
?sort_by=created_at    # created_at, updated_at, name
?sort_order=desc       # asc, desc
?base_metric=arr       # Filter by base metric
?status=completed      # Filter by status (draft, pending, executing, completed, failed)
?search=revenue        # Full-text search on scenario_name, description
?created_after=2025-11-01  # ISO 8601 date filter
?saved_only=true       # Show only saved (not draft) scenarios
```

**Response** (200 OK):

```json
{
  "forecasts": [
    {
      "id": "scenario_xyz789",
      "scenario_name": "Series B Revenue Projection",
      "base_metric": "annual_recurring_revenue",
      "status": "completed",
      "created_by": "analyst@venture.com",
      "created_at": "2025-11-07T14:15:00Z",
      "updated_at": "2025-11-07T14:22:15Z",
      "last_simulation_result": {
        "mean": 5800000,
        "percentile_95": 6500000
      }
    }
  ],
  "pagination": {
    "limit": 20,
    "offset": 0,
    "total_count": 47,
    "has_more": true
  }
}
```

---

### 3.3 Get Forecast by ID

**Endpoint**: `GET /forecasts/{scenario_id}`

**Description**: Retrieve detailed forecast including intent, fields, simulation results, transparency.

**Path Parameters**:

```
scenario_id (UUID): Forecast scenario ID
```

**Query Parameters**:

```
?include_transparency=true   # Include transparency report
?include_all_iterations=true # Include all 10K Monte Carlo samples
```

**Response** (200 OK):

```json
{
  "scenario": {
    "id": "scenario_xyz789",
    "tenant_id": "tenant_abc123",
    "scenario_name": "Series B Revenue Projection",
    "user_intent": "...",
    "intent_parsed": {...},
    "base_metric": "annual_recurring_revenue",
    "status": "completed",
    "created_by": "analyst@venture.com",
    "created_at": "2025-11-07T14:15:00Z"
  },
  "simulation_results": {
    "conservative": {...},
    "base_case": {...},
    "aggressive": {...}
  },
  "transparency": {
    "semantic_layer_used": [...],
    "dynamic_fields_used": [...],
    "data_freshness_assessment": {...},
    "assumptions_summary": {...}
  }
}
```

---

### 3.4 Update Forecast Scenario

**Endpoint**: `PUT /forecasts/{scenario_id}`

**Description**: Update forecast (scenario name, assumptions, etc.). Does NOT re-run simulation.

**Request Body**:

```json
{
  "scenario_name": "Series B Revenue Projection (Updated)",
  "assumptions": {
    "churn_rate": 0.025,
    "new_customer_acquisition": 60
  }
}
```

**Response** (200 OK):

```json
{
  "scenario_id": "scenario_xyz789",
  "updated_fields": ["scenario_name", "assumptions"],
  "updated_at": "2025-11-07T15:00:00Z"
}
```

---

### 3.5 Delete Forecast

**Endpoint**: `DELETE /forecasts/{scenario_id}`

**Description**: Delete forecast scenario and all associated results.

**Authorization**: Analyst+ (analysts can delete own, admins can delete any)

**Response** (204 No Content):

```
(empty response body)
```

---

### 3.6 Export Forecast

**Endpoint**: `GET /forecasts/{scenario_id}/export`

**Description**: Export forecast as PDF or CSV.

**Query Parameters**:

```
?format=pdf     # pdf, csv, json
?include_narrative=true   # Include AI-generated narrative
?include_charts=true      # Include distribution/tornado charts
```

**Response** (200 OK):

```
Content-Type: application/pdf
Content-Disposition: attachment; filename="Series-B-Revenue-Projection.pdf"

(PDF binary data)
```

---

### 3.7 Share Forecast

**Endpoint**: `POST /forecasts/{scenario_id}/share`

**Description**: Generate shareable link or email forecast to stakeholders.

**Request Body**:

```json
{
  "share_type": "link",  // "link", "email", "both"
  "recipients": ["cfo@venture.com", "investor@fund.com"],
  "access_level": "view",  // "view", "comment", "edit"
  "expires_in_days": 30,
  "message": "Here's the Series B revenue forecast for board meeting"
}
```

**Response** (201 Created):

```json
{
  "share_id": "share_abc123",
  "share_link": "https://frame.dev/s/share_abc123",
  "share_link_expires_at": "2025-12-07T15:30:00Z",
  "recipients_notified": 2,
  "created_at": "2025-11-07T15:30:00Z"
}
```

---

## 4. SEMANTIC LAYER ENDPOINTS

### 4.1 List Semantic Metrics

**Endpoint**: `GET /semantic-layer/metrics`

**Description**: List all approved semantic metrics for the tenant.

**Query Parameters**:

```
?domain=revenue       # Filter by domain (revenue, cost, churn, etc.)
?search=arr           # Search by name or description
?include_versions=true  # Include version history
```

**Response** (200 OK):

```json
{
  "metrics": [
    {
      "id": "m_arr_001",
      "name": "annual_recurring_revenue",
      "description": "Sum of all active customer contracts annualized",
      "domain": "revenue",
      "sql_expression": "SUM(contracts.amount)...",
      "source_tables": [{"table": "contracts", "columns": [...]}],
      "validation_status": "approved",
      "accuracy_backtest_mape": 0.08,
      "confidence_score": 1.0,
      "version": 2,
      "created_at": "2025-10-01T09:00:00Z",
      "promoted_at": "2025-10-15T14:00:00Z"
    }
  ],
  "total_count": 24
}
```

---

### 4.2 Get Semantic Metric Details

**Endpoint**: `GET /semantic-layer/metrics/{metric_id}`

**Description**: Get detailed metric definition, history, usage stats.

**Response** (200 OK):

```json
{
  "metric": {
    "id": "m_arr_001",
    "name": "annual_recurring_revenue",
    "description": "...",
    "sql_expression": "...",
    "source_tables": [...],
    "version": 2,
    "version_history": [
      {
        "version": 1,
        "sql_expression": "SUM(contracts.amount)",
        "changed_at": "2025-10-01T09:00:00Z",
        "changed_by": "data_team@venture.com"
      },
      {
        "version": 2,
        "sql_expression": "SUM(contracts.amount) WHERE contract_status = 'active'...",
        "changed_at": "2025-10-20T10:30:00Z",
        "changed_by": "data_team@venture.com"
      }
    ],
    "usage_statistics": {
      "forecasts_using_metric": 15,
      "last_used_in_forecast": "2025-11-07T14:22:15Z",
      "total_simulations": 147000,
      "average_forecast_time_ms": 8200
    },
    "accuracy_backtest": {
      "mape": 0.08,
      "direction_accuracy": 0.92,
      "coverage_95_ci": 0.95,
      "last_backtest_date": "2025-11-07T08:00:00Z"
    }
  }
}
```

---

### 4.3 Create Semantic Metric (Admin only)

**Endpoint**: `POST /semantic-layer/metrics`

**Authorization**: Required (admin or data_chief role)

**Request Body**:

```json
{
  "name": "customer_lifetime_value",
  "description": "Estimated lifetime value per customer",
  "domain": "revenue",
  "sql_expression": "SUM(contracts.amount) / COUNT(DISTINCT customers.id)",
  "source_tables": [
    {"table": "contracts", "columns": ["amount"]},
    {"table": "customers", "columns": ["id"]}
  ]
}
```

**Response** (201 Created):

```json
{
  "metric_id": "m_clv_001",
  "name": "customer_lifetime_value",
  "validation_status": "predefined",
  "version": 1,
  "created_at": "2025-11-07T16:00:00Z"
}
```

---

### 4.4 Update Semantic Metric (Admin only)

**Endpoint**: `PUT /semantic-layer/metrics/{metric_id}`

**Description**: Update metric definition. Creates new version, updates version_history.

**Request Body**:

```json
{
  "sql_expression": "SUM(contracts.amount * active_days/365) / COUNT(DISTINCT customers.id)",
  "change_reason": "Adjusted for partial-year contracts"
}
```

**Response** (200 OK):

```json
{
  "metric_id": "m_clv_001",
  "version": 2,
  "updated_at": "2025-11-07T16:15:00Z",
  "previous_version": 1,
  "note": "Forecasts using version 1 will continue to work. New forecasts will use version 2."
}
```

---

### 4.5 Get Dimensions

**Endpoint**: `GET /semantic-layer/dimensions`

**Response** (200 OK):

```json
{
  "dimensions": [
    {
      "id": "d_month_001",
      "name": "month",
      "description": "Monthly time dimension",
      "sql_expression": "DATE_TRUNC('month', date)",
      "cardinality": 36
    },
    {
      "id": "d_cohort_001",
      "name": "customer_cohort",
      "description": "Customer acquisition cohort",
      "sql_expression": "DATE_TRUNC('month', customer_signup_date)",
      "cardinality": 24
    }
  ]
}
```

---

## 5. DYNAMIC FIELDS ENDPOINTS

### 5.1 Infer Dynamic Field

**Endpoint**: `POST /dynamic-fields/infer`

**Description**: Use LLM to infer how to calculate a field from available metrics/dimensions.

**Request Body**:

```json
{
  "field_name": "profit_margin_percentage",
  "context": "What percentage of revenue is profit after all costs?",
  "available_metrics": ["total_revenue", "cogs", "operating_expenses"],
  "available_dimensions": ["month", "product_line"]
}
```

**Response** (200 OK):

```json
{
  "field_name": "profit_margin_percentage",
  "inferred_expression": "(total_revenue - cogs - operating_expenses) / total_revenue * 100",
  "expression_type": "sql",
  "source": "local_vllm",
  "validation": {
    "score": 0.94,
    "checks": {
      "syntax_valid": true,
      "injection_safe": true,
      "performance_ok": true,
      "mathematically_sound": true
    },
    "warnings": [
      "Division by total_revenue could be zero for some groups"
    ]
  },
  "confidence_level": "high",
  "inference_time_ms": 450,
  "llm_model": "meta-llama/Llama-2-13b-hf"
}
```

---

### 5.2 Create Dynamic Field

**Endpoint**: `POST /dynamic-fields`

**Description**: Create a dynamic field (from inference or manual definition).

**Request Body**:

```json
{
  "field_name": "profit_margin_percentage",
  "description": "Percentage of revenue that is profit",
  "sql_expression": "(total_revenue - cogs - operating_expenses) / total_revenue * 100",
  "source": "local_vllm",
  "validation_score": 0.94
}
```

**Response** (201 Created):

```json
{
  "dynamic_field_id": "df_pmp_001",
  "field_name": "profit_margin_percentage",
  "status": "validated",
  "created_at": "2025-11-07T16:30:00Z",
  "promotion_link": "/governance/promotions/df_pmp_001"
}
```

---

### 5.3 Submit Dynamic Field for Promotion

**Endpoint**: `POST /dynamic-fields/{dynamic_field_id}/promote`

**Description**: Analyst submits field for data governance review/approval.

**Request Body**:

```json
{
  "reason_for_promotion": "Used in multiple forecasts; validated against Q3 actual results",
  "backtest_accuracy_notes": "MAPE of 8% when compared against actual profit margins"
}
```

**Response** (202 Accepted):

```json
{
  "dynamic_field_id": "df_pmp_001",
  "promotion_status": "pending",
  "promoted_at": "2025-11-07T16:45:00Z",
  "governance_notification": {
    "notification_id": "notif_001",
    "message": "Dynamic field submitted for promotion review",
    "approver_queue": ["cdo@venture.com", "data_team@venture.com"]
  }
}
```

---

### 5.4 Get Dynamic Fields

**Endpoint**: `GET /dynamic-fields`

**Query Parameters**:

```
?status=pending       # pending, approved, rejected, promoted
?user_id=user_123     # Filter by creator
?forecast_id=scenario_xyz # Filter by forecast
```

**Response** (200 OK):

```json
{
  "dynamic_fields": [
    {
      "id": "df_pmp_001",
      "field_name": "profit_margin_percentage",
      "status": "pending",
      "validation_score": 0.94,
      "used_in_forecasts": 3,
      "created_by": "analyst@venture.com",
      "created_at": "2025-11-07T16:30:00Z",
      "promotion_submitted_at": "2025-11-07T16:45:00Z"
    }
  ]
}
```

---

## 6. GOVERNANCE ENDPOINTS

### 6.1 Get Promotion Queue

**Endpoint**: `GET /governance/promotions`

**Authorization**: Required (data_chief, admin)

**Description**: List all pending dynamic fields awaiting promotion review.

**Response** (200 OK):

```json
{
  "pending_promotions": [
    {
      "id": "promo_001",
      "dynamic_field_id": "df_pmp_001",
      "field_name": "profit_margin_percentage",
      "submitted_by": "analyst@venture.com",
      "submitted_at": "2025-11-07T16:45:00Z",
      "used_in_forecasts": 3,
      "validation_score": 0.94,
      "reason_for_promotion": "Used in multiple forecasts; validated against Q3 actual results",
      "actions_available": ["approve", "reject", "request_revision"]
    }
  ],
  "queue_length": 4
}
```

---

### 6.2 Approve Field Promotion

**Endpoint**: `POST /governance/promotions/{promotion_id}/approve`

**Authorization**: Required (data_chief, admin)

**Request Body**:

```json
{
  "approver_notes": "Validated against Q3 actual data. Mathematically sound."
}
```

**Response** (200 OK):

```json
{
  "promotion_id": "promo_001",
  "dynamic_field_id": "df_pmp_001",
  "semantic_metric_id": "m_pmp_001",
  "field_name": "profit_margin_percentage",
  "promotion_status": "approved",
  "promoted_at": "2025-11-07T17:00:00Z",
  "approver": "cdo@venture.com",
  "user_notification": {
    "type": "promotion_approved",
    "message": "Your dynamic field 'profit_margin_percentage' has been promoted to the semantic layer"
  }
}
```

---

### 6.3 Reject Field Promotion

**Endpoint**: `POST /governance/promotions/{promotion_id}/reject`

**Request Body**:

```json
{
  "rejection_reason": "Backtest accuracy below 85% threshold",
  "feedback": "Please collect more historical data before resubmitting"
}
```

**Response** (200 OK):

```json
{
  "promotion_id": "promo_001",
  "promotion_status": "rejected",
  "rejected_at": "2025-11-07T17:05:00Z",
  "rejector": "cdo@venture.com"
}
```

---

### 6.4 Get Audit Log

**Endpoint**: `GET /governance/audit-log`

**Authorization**: Required (data_chief, admin)

**Query Parameters**:

```
?action=promoted_field   # Filter by action
?user_id=user_123        # Filter by actor
?start_date=2025-11-01   # Date range
?end_date=2025-11-07
?limit=100
```

**Response** (200 OK):

```json
{
  "audit_entries": [
    {
      "id": "audit_001",
      "timestamp": "2025-11-07T17:00:00Z",
      "action": "promoted_field",
      "resource_type": "dynamic_field",
      "resource_id": "df_pmp_001",
      "actor_user_id": "cdo_user_123",
      "actor_role": "data_chief",
      "details": {
        "field_name": "profit_margin_percentage",
        "approver_notes": "Validated against Q3 actual data"
      }
    }
  ],
  "total_count": 147
}
```

---

### 6.5 Manage Roles

**Endpoint**: `PUT /governance/roles/{user_id}`

**Authorization**: Required (admin only)

**Request Body**:

```json
{
  "role": "analyst",
  "permissions": {
    "can_promote_fields": true,
    "can_delete_semantic_metrics": false,
    "can_manage_roles": false
  }
}
```

**Response** (200 OK):

```json
{
  "user_id": "analyst_user_123",
  "role": "analyst",
  "permissions": {...},
  "updated_at": "2025-11-07T17:15:00Z"
}
```

---

## 7. OBSERVABILITY ENDPOINTS

### 7.1 Get LLM Performance Metrics

**Endpoint**: `GET /observability/llm-performance`

**Authorization**: Required (admin, data_chief)

**Query Parameters**:

```
?time_range=24h      # 1h, 24h, 7d, 30d
?provider=all        # all, local_vllm, claude_sonnet
```

**Response** (200 OK):

```json
{
  "time_range": "24h",
  "summary": {
    "total_llm_calls": 2847,
    "success_rate": 0.98,
    "average_latency_ms": 650,
    "p95_latency_ms": 2100,
    "p99_latency_ms": 3200
  },
  "by_provider": {
    "local_vllm": {
      "calls": 2700,
      "success_rate": 0.99,
      "average_latency_ms": 420,
      "cost_usd": 12.50
    },
    "claude_sonnet": {
      "calls": 147,
      "success_rate": 0.95,
      "average_latency_ms": 1850,
      "cost_usd": 22.05
    }
  },
  "by_operation": {
    "intent_extraction": {
      "calls": 400,
      "success_rate": 0.98,
      "average_latency_ms": 420
    },
    "field_inference": {
      "calls": 200,
      "success_rate": 0.94,
      "average_latency_ms": 850
    },
    "narrative_generation": {
      "calls": 150,
      "success_rate": 0.96,
      "average_latency_ms": 1200
    }
  },
  "daily_cost_trend": [
    {"date": "2025-11-05", "cost_usd": 45.20},
    {"date": "2025-11-06", "cost_usd": 52.10},
    {"date": "2025-11-07", "cost_usd": 34.55}
  ]
}
```

---

### 7.2 Get Simulation Performance

**Endpoint**: `GET /observability/simulation-performance`

**Query Parameters**:

```
?time_range=7d
?tenant_id=specific_tenant  # Compare tenants
```

**Response** (200 OK):

```json
{
  "summary": {
    "total_simulations": 847,
    "average_execution_time_ms": 5200,
    "p95_execution_time_ms": 8500,
    "p99_execution_time_ms": 12000
  },
  "by_iteration_count": {
    "10000_iterations": {
      "avg_time_ms": 5200,
      "count": 700
    },
    "5000_iterations": {
      "avg_time_ms": 2600,
      "count": 147
    }
  },
  "performance_trend": [
    {"date": "2025-11-05", "avg_time_ms": 5100},
    {"date": "2025-11-06", "avg_time_ms": 5300},
    {"date": "2025-11-07", "avg_time_ms": 5250}
  ]
}
```

---

### 7.3 Get Data Freshness Status

**Endpoint**: `GET /observability/data-freshness`

**Response** (200 OK):

```json
{
  "data_freshness": [
    {
      "table_name": "contracts",
      "last_updated": "2025-11-07T14:00:00Z",
      "age_hours": 2,
      "status": "fresh"
    },
    {
      "table_name": "customers",
      "last_updated": "2025-11-07T13:00:00Z",
      "age_hours": 3,
      "status": "fresh"
    },
    {
      "table_name": "historical_benchmarks",
      "last_updated": "2025-11-05T09:00:00Z",
      "age_hours": 53,
      "status": "stale",
      "warning": "Last updated 3 days ago"
    }
  ],
  "overall_freshness_score": 0.92
}
```

---

### 7.4 Get W&B Weave Traces

**Endpoint**: `GET /observability/traces`

**Authorization**: Required (admin, data_chief)

**Query Parameters**:

```
?scenario_id=scenario_xyz789   # Get traces for specific forecast
?trace_type=llm_call           # llm_call, simulation, full_pipeline
?time_range=24h
```

**Response** (200 OK):

```json
{
  "traces": [
    {
      "trace_id": "trace_001",
      "scenario_id": "scenario_xyz789",
      "timestamp": "2025-11-07T14:22:15Z",
      "total_duration_ms": 8195,
      "spans": [
        {
          "span_id": "span_001",
          "operation": "intent_extraction",
          "duration_ms": 420,
          "status": "success",
          "llm_model": "meta-llama/Llama-2-13b-hf",
          "tokens": {"prompt": 150, "completion": 200}
        },
        {
          "span_id": "span_002",
          "operation": "dynamic_field_inference",
          "duration_ms": 1850,
          "status": "success",
          "inferred_fields": 2
        },
        {
          "span_id": "span_003",
          "operation": "monte_carlo_simulation",
          "duration_ms": 5200,
          "status": "success",
          "iterations": 10000
        }
      ],
      "weave_link": "https://weave.weights-biases.com/projects/frame/runs/trace_001"
    }
  ]
}
```

---

## 8. ERROR HANDLING

### Standard Error Response

```json
{
  "error": "error_code",
  "message": "Human-readable error message",
  "details": {
    "field": "optional_field_name",
    "expected": "expected_value",
    "received": "actual_value"
  },
  "request_id": "req_abc123xyz",  // For debugging
  "timestamp": "2025-11-07T14:22:15Z"
}
```

### Common HTTP Status Codes

```
200 OK              - Successful request
201 Created         - Resource created
202 Accepted        - Async operation accepted
204 No Content      - Successful deletion
400 Bad Request     - Invalid request body/params
401 Unauthorized    - Missing/invalid authentication
403 Forbidden       - Insufficient permissions
404 Not Found       - Resource not found
409 Conflict        - Resource conflict (duplicate name, etc.)
429 Too Many Requests - Rate limit exceeded
500 Internal Server Error - Server-side error
503 Service Unavailable - Temporary outage
```

### Example Error Responses

```json
// 400 Bad Request
{
  "error": "invalid_metric",
  "message": "Metric 'unknown_revenue' does not exist in semantic layer",
  "details": {
    "available_metrics": ["annual_recurring_revenue", "monthly_recurring_revenue"]
  }
}

// 401 Unauthorized
{
  "error": "auth_required",
  "message": "Missing or invalid Bearer token"
}

// 403 Forbidden
{
  "error": "insufficient_permissions",
  "message": "Only data_chief or admin can approve field promotions",
  "required_role": "data_chief"
}

// 429 Too Many Requests
{
  "error": "rate_limit_exceeded",
  "message": "Monthly API limit exceeded (10,000/10,000 calls)",
  "reset_at": "2025-12-07T00:00:00Z",
  "retry_after_seconds": 2592000
}
```

---

## 9. RATE LIMITING

### Per-Tenant Quotas

```
Plan          | Forecasts/month | API Calls/month | Simulations/month
──────────────┼─────────────────┼─────────────────┼──────────────────
starter       | 50              | 10,000          | 1,000
team          | 500             | 100,000         | 10,000
enterprise    | Unlimited       | Unlimited       | Unlimited
```

### Rate Limit Headers

```
X-RateLimit-Limit: 10000
X-RateLimit-Remaining: 9850
X-RateLimit-Reset: 1730995200  # Unix timestamp
X-RateLimit-Retry-After: 3600   # If rate limited
```

### Backoff Strategy

```python
# Exponential backoff with jitter
retry_count = 0
max_retries = 5
base_delay = 1  # seconds

while retry_count < max_retries:
    try:
        response = make_request()
        return response
    except RateLimitError as e:
        retry_count += 1
        delay = base_delay * (2 ** retry_count) + random.uniform(0, 1)
        time.sleep(delay)
```

---

## 10. COMPLETE OPENAPI YAML SPECIFICATION

```yaml
openapi: 3.1.0
info:
  title: FRAME API
  version: 2.0.0
  description: AI-Powered Business Forecasting Platform
  contact:
    name: FRAME Support
    email: support@frame.dev

servers:
  - url: https://api.frame.dev/v1
    description: Production
  - url: http://localhost:8002/v1
    description: Local Development

components:
  securitySchemes:
    bearer:
      type: http
      scheme: bearer
      bearerFormat: JWT
    apiKey:
      type: apiKey
      in: header
      name: X-API-Key

  schemas:
    Tenant:
      type: object
      properties:
        id:
          type: string
          format: uuid
        organization_name:
          type: string
        plan_type:
          type: string
          enum: [starter, team, enterprise]
        primary_llm_provider:
          type: string
          enum: [local_vllm, claude_sonnet]
        monthly_simulations:
          type: integer
        created_at:
          type: string
          format: date-time

    ForecastScenario:
      type: object
      properties:
        id:
          type: string
          format: uuid
        tenant_id:
          type: string
          format: uuid
        scenario_name:
          type: string
        user_intent:
          type: string
        base_metric:
          type: string
        status:
          type: string
          enum: [draft, pending, executing, completed, failed]
        created_by:
          type: string
          format: uuid
        created_at:
          type: string
          format: date-time

    SimulationResult:
      type: object
      properties:
        id:
          type: string
          format: uuid
        scenario_id:
          type: string
          format: uuid
        mean:
          type: number
        median:
          type: number
        std_dev:
          type: number
        percentile_5:
          type: number
        percentile_25:
          type: number
        percentile_75:
          type: number
        percentile_95:
          type: number
        confidence_95_lower:
          type: number
        confidence_95_upper:
          type: number
        execution_time_ms:
          type: integer

    SemanticMetric:
      type: object
      properties:
        id:
          type: string
          format: uuid
        name:
          type: string
        description:
          type: string
        domain:
          type: string
        sql_expression:
          type: string
        validation_status:
          type: string
          enum: [predefined, dynamic_validated, promoted, deprecated]
        accuracy_backtest_mape:
          type: number
        version:
          type: integer
        created_at:
          type: string
          format: date-time

    DynamicField:
      type: object
      properties:
        id:
          type: string
          format: uuid
        field_name:
          type: string
        expression_type:
          type: string
          enum: [sql, python]
        sql_expression:
          type: string
        validation_score:
          type: number
          minimum: 0
          maximum: 1
        status:
          type: string
          enum: [created, validated, used_in_forecast, promoted, rejected]
        created_at:
          type: string
          format: date-time

    Error:
      type: object
      properties:
        error:
          type: string
        message:
          type: string
        details:
          type: object
        request_id:
          type: string

security:
  - bearer: []
  - apiKey: []

paths:
  /forecasts:
    post:
      summary: Create Forecast from Natural Language
      operationId: createForecast
      tags:
        - Forecasts
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required:
                - scenario_name
                - user_intent
                - base_metric
              properties:
                scenario_name:
                  type: string
                user_intent:
                  type: string
                base_metric:
                  type: string
                temporal_scope:
                  type: string
                monte_carlo_iterations:
                  type: integer
                  default: 10000
                save_scenario:
                  type: boolean
                  default: true
      parameters:
        - name: stream
          in: query
          schema:
            type: boolean
            default: false
          description: Stream results as they are generated (SSE)
        - name: return_transparency
          in: query
          schema:
            type: boolean
            default: true
      responses:
        '200':
          description: Forecast created successfully
          content:
            application/json:
              schema:
                type: object
                properties:
                  scenario_id:
                    type: string
                    format: uuid
                  simulation_results:
                    type: object
                  execution_time:
                    type: object
        '400':
          description: Invalid request
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
        '429':
          description: Rate limit exceeded
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'

    get:
      summary: List Forecasts
      operationId: listForecasts
      tags:
        - Forecasts
      parameters:
        - name: limit
          in: query
          schema:
            type: integer
            default: 20
            maximum: 100
        - name: offset
          in: query
          schema:
            type: integer
            default: 0
        - name: sort_by
          in: query
          schema:
            type: string
            enum: [created_at, updated_at, name]
            default: created_at
        - name: base_metric
          in: query
          schema:
            type: string
      responses:
        '200':
          description: List of forecasts
          content:
            application/json:
              schema:
                type: object
                properties:
                  forecasts:
                    type: array
                    items:
                      $ref: '#/components/schemas/ForecastScenario'
                  pagination:
                    type: object

  /forecasts/{scenario_id}:
    get:
      summary: Get Forecast Details
      operationId: getForecast
      tags:
        - Forecasts
      parameters:
        - name: scenario_id
          in: path
          required: true
          schema:
            type: string
            format: uuid
        - name: include_transparency
          in: query
          schema:
            type: boolean
            default: true
      responses:
        '200':
          description: Forecast details
          content:
            application/json:
              schema:
                type: object
        '404':
          description: Forecast not found
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'

    put:
      summary: Update Forecast
      operationId: updateForecast
      tags:
        - Forecasts
      parameters:
        - name: scenario_id
          in: path
          required: true
          schema:
            type: string
            format: uuid
      requestBody:
        content:
          application/json:
            schema:
              type: object
      responses:
        '200':
          description: Forecast updated
        '404':
          description: Forecast not found

    delete:
      summary: Delete Forecast
      operationId: deleteForecast
      tags:
        - Forecasts
      parameters:
        - name: scenario_id
          in: path
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '204':
          description: Forecast deleted

  /semantic-layer/metrics:
    get:
      summary: List Semantic Metrics
      operationId: listSemanticMetrics
      tags:
        - Semantic Layer
      parameters:
        - name: domain
          in: query
          schema:
            type: string
      responses:
        '200':
          description: List of semantic metrics
          content:
            application/json:
              schema:
                type: object
                properties:
                  metrics:
                    type: array
                    items:
                      $ref: '#/components/schemas/SemanticMetric'

    post:
      summary: Create Semantic Metric (Admin)
      operationId: createSemanticMetric
      tags:
        - Semantic Layer
      security:
        - bearer: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
      responses:
        '201':
          description: Metric created
        '403':
          description: Insufficient permissions

  /dynamic-fields/infer:
    post:
      summary: Infer Dynamic Field via LLM
      operationId: inferDynamicField
      tags:
        - Dynamic Fields
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required:
                - field_name
              properties:
                field_name:
                  type: string
                context:
                  type: string
                available_metrics:
                  type: array
                  items:
                    type: string
      responses:
        '200':
          description: Inferred field
          content:
            application/json:
              schema:
                type: object

  /governance/promotions:
    get:
      summary: Get Promotion Queue
      operationId: getPromotionQueue
      tags:
        - Governance
      responses:
        '200':
          description: Pending promotions
          content:
            application/json:
              schema:
                type: object

  /observability/llm-performance:
    get:
      summary: Get LLM Performance Metrics
      operationId: getLLMPerformance
      tags:
        - Observability
      parameters:
        - name: time_range
          in: query
          schema:
            type: string
            enum: [1h, 24h, 7d, 30d]
            default: 24h
      responses:
        '200':
          description: LLM performance metrics
          content:
            application/json:
              schema:
                type: object

  /health:
    get:
      summary: Health Check
      operationId: health
      tags:
        - System
      responses:
        '200':
          description: System healthy
          content:
            application/json:
              schema:
                type: object
                properties:
                  status:
                    type: string
                    enum: [healthy, degraded, down]
                  timestamp:
                    type: string
                    format: date-time
                  services:
                    type: object
                    properties:
                      database:
                        type: string
                      llm:
                        type: string
                      cache:
                        type: string
```

---

## Usage Examples

### Example 1: Create Forecast via cURL

```bash
curl -X POST https://api.frame.dev/v1/forecasts \
  -H "Authorization: Bearer $JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "scenario_name": "Series B Revenue",
    "user_intent": "Create 3 scenarios: conservative, base, aggressive with 50/100 new customers",
    "base_metric": "annual_recurring_revenue",
    "save_scenario": true
  }' \
  --stream
```

### Example 2: Create Forecast via Python

```python
import requests
import json

api_url = "https://api.frame.dev/v1"
headers = {
    "Authorization": f"Bearer {jwt_token}",
    "Content-Type": "application/json"
}

payload = {
    "scenario_name": "Q4 Burn Rate Forecast",
    "user_intent": "Forecast 12-month runway assuming we reduce burn 15% quarterly",
    "base_metric": "monthly_burn_rate",
    "monte_carlo_iterations": 10000,
    "save_scenario": True
}

response = requests.post(f"{api_url}/forecasts", json=payload, headers=headers)
result = response.json()

print(f"Scenario ID: {result['scenario_id']}")
print(f"Mean ARR: ${result['simulation_results']['mean']:,.0f}")
print(f"Execution time: {result['execution_time']['total_ms']}ms")
```

### Example 3: List & Share Forecast via Python

```python
# List forecasts
forecasts = requests.get(
    f"{api_url}/forecasts?base_metric=arr&limit=10",
    headers=headers
).json()

# Share a forecast
share_response = requests.post(
    f"{api_url}/forecasts/{forecast_id}/share",
    json={
        "share_type": "email",
        "recipients": ["cfo@venture.com"],
        "access_level": "view",
        "expires_in_days": 30
    },
    headers=headers
).json()

print(f"Share link: {share_response['share_link']}")
```

---

## API Versioning & Changelog

**Current Version**: 2.0.0  
**Release Date**: Q2 2026  

**Backwards Compatibility**:
- Old API versions remain available (v1, v1.1)
- Each version supported for 12 months after next version release
- Deprecation warnings sent 6 months before sunset
- Endpoint status communicated in `X-API-Deprecation` header

---

**API spec ready for implementation. Any questions or modifications needed?**
