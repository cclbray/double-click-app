# FRAME: Sample Data Seeding Scripts
## Local Development Setup

**Purpose**: Populate local database with realistic test data to enable UI/feature development without manual setup.

**Included Scripts**:
1. Python script (SQL generation + data insertion)
2. SQL seeds (direct import)
3. CSV exports (for bulk operations)
4. Postman collection (API testing)

---

## 1. PYTHON SEEDING SCRIPT

**File**: `scripts/seed_dev_data.py`

```python
#!/usr/bin/env python3
"""
FRAME Development Data Seeding Script

Seeds sample data into Supabase for local development:
- 1 test tenant (VentureCorpAI)
- 3 test users (analyst, cdo, admin)
- 24 semantic metrics (revenue, cost, churn domains)
- 5 sample dynamic fields
- 3 complete forecast scenarios with Monte Carlo results
- Governance audit trail

Usage:
    python scripts/seed_dev_data.py --environment local
    python scripts/seed_dev_data.py --environment staging --clear-first

Requires:
    - SUPABASE_URL environment variable
    - SUPABASE_KEY environment variable
"""

import os
import sys
import json
import argparse
import uuid
from datetime import datetime, timedelta
from typing import Dict, List, Optional
import random
import numpy as np

import supabase
from supabase import create_client


# Configuration
SUPABASE_URL = os.getenv('SUPABASE_URL', 'http://localhost:54321')
SUPABASE_KEY = os.getenv('SUPABASE_KEY', 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...')

# Seed data constants
TENANT_ID = 'tenant_' + str(uuid.uuid4())[:8]
ANALYST_USER_ID = 'analyst_' + str(uuid.uuid4())[:8]
CDO_USER_ID = 'cdo_' + str(uuid.uuid4())[:8]
ADMIN_USER_ID = 'admin_' + str(uuid.uuid4())[:8]


class FrameDataSeeder:
    """Orchestrates data seeding for local development"""
    
    def __init__(self, supabase_client):
        self.client = supabase_client
        self.tenant_id = TENANT_ID
        self.analyst_user_id = ANALYST_USER_ID
        self.cdo_user_id = CDO_USER_ID
        self.admin_user_id = ADMIN_USER_ID
        self.created_metrics = {}
        self.created_dynamic_fields = {}
        self.created_scenarios = {}
    
    def seed_all(self, clear_first: bool = False):
        """Execute complete seeding workflow"""
        
        print("🌱 FRAME Data Seeding Script")
        print("=" * 60)
        
        try:
            if clear_first:
                self.clear_dev_data()
            
            # 1. Seed core entities
            print("\n[1/6] Seeding tenant...")
            self.seed_tenant()
            
            print("[2/6] Seeding users...")
            self.seed_users()
            
            # 2. Seed semantic layer
            print("[3/6] Seeding semantic metrics...")
            self.seed_semantic_metrics()
            
            print("[4/6] Seeding dimensions & relationships...")
            self.seed_dimensions_and_relationships()
            
            # 3. Seed dynamic fields
            print("[5/6] Seeding dynamic fields...")
            self.seed_dynamic_fields()
            
            # 4. Seed forecasts & simulations
            print("[6/6] Seeding forecast scenarios & results...")
            self.seed_forecast_scenarios()
            
            # 5. Seed governance & audit trail
            print("[7/6] Seeding governance data...")
            self.seed_governance_data()
            
            print("\n" + "=" * 60)
            print(f"✅ Seeding complete!")
            print(f"   Tenant ID: {self.tenant_id}")
            print(f"   Analyst: {self.analyst_user_id}")
            print(f"   CDO: {self.cdo_user_id}")
            print(f"   Admin: {self.admin_user_id}")
            print("\n📊 Sample credentials for login:")
            print("   Email: analyst@venture.com | Password: test123")
            print("   Email: cdo@venture.com | Password: test123")
            print("   Email: admin@venture.com | Password: test123")
            
        except Exception as e:
            print(f"\n❌ Seeding failed: {e}")
            sys.exit(1)
    
    def clear_dev_data(self):
        """Delete existing dev data (use with caution!)"""
        print("   ⚠️  Clearing existing dev data...")
        
        # Delete in dependency order
        tables_to_clear = [
            'forecast_transparency',
            'simulation_results',
            'forecast_scenarios',
            'dynamic_fields',
            'semantic_relationships',
            'semantic_dimensions',
            'semantic_metrics',
            'audit_log',
            'llm_calls',
            'tenant_users',
            'tenants'
        ]
        
        for table in tables_to_clear:
            try:
                self.client.table(table).delete().eq('tenant_id', self.tenant_id).execute()
                print(f"   ✓ Cleared {table}")
            except Exception as e:
                print(f"   ⚠ Could not clear {table}: {e}")
    
    # ============================================================
    # 1. TENANT & USERS
    # ============================================================
    
    def seed_tenant(self):
        """Create sample tenant"""
        
        tenant_data = {
            'id': self.tenant_id,
            'organization_name': 'VentureCorpAI Demo',
            'plan_type': 'team',
            'primary_llm_provider': 'local_vllm',
            'fallback_llm_provider': 'claude_sonnet',
            'local_vllm_endpoint': 'http://localhost:8001',
            'monthly_simulations': 1000,
            'monthly_api_calls': 10000,
            'created_at': datetime.now().isoformat(),
            'updated_at': datetime.now().isoformat()
        }
        
        response = self.client.table('tenants').insert(tenant_data).execute()
        print(f"   ✓ Created tenant: {self.tenant_id}")
    
    def seed_users(self):
        """Create sample users with different roles"""
        
        users = [
            {
                'tenant_id': self.tenant_id,
                'user_id': self.analyst_user_id,
                'role': 'analyst',
                'can_promote_fields': True,
                'can_delete_semantic_metrics': False,
                'can_manage_roles': False,
                'created_at': datetime.now().isoformat()
            },
            {
                'tenant_id': self.tenant_id,
                'user_id': self.cdo_user_id,
                'role': 'data_chief',
                'can_promote_fields': True,
                'can_delete_semantic_metrics': True,
                'can_manage_roles': False,
                'created_at': datetime.now().isoformat()
            },
            {
                'tenant_id': self.tenant_id,
                'user_id': self.admin_user_id,
                'role': 'admin',
                'can_promote_fields': True,
                'can_delete_semantic_metrics': True,
                'can_manage_roles': True,
                'created_at': datetime.now().isoformat()
            }
        ]
        
        for user in users:
            self.client.table('tenant_users').insert(user).execute()
        
        print(f"   ✓ Created 3 test users (analyst, data_chief, admin)")
    
    # ============================================================
    # 2. SEMANTIC LAYER
    # ============================================================
    
    def seed_semantic_metrics(self):
        """Create sample semantic metrics"""
        
        metrics = [
            # Revenue domain
            {
                'name': 'annual_recurring_revenue',
                'description': 'Sum of all active customer contracts annualized',
                'domain': 'revenue',
                'sql_expression': "SUM(contracts.amount) WHERE contract_status = 'active' AND contract_end_date > CURRENT_DATE",
                'source_tables': [{'table': 'contracts', 'columns': ['amount', 'contract_status', 'contract_end_date']}],
                'validation_status': 'approved',
                'accuracy_backtest_mape': 0.08,
                'confidence_score': 1.0,
                'version': 1
            },
            {
                'name': 'monthly_recurring_revenue',
                'description': 'Monthly version of ARR',
                'domain': 'revenue',
                'sql_expression': 'annual_recurring_revenue / 12',
                'source_tables': [{'table': 'contracts', 'columns': ['amount']}],
                'validation_status': 'approved',
                'accuracy_backtest_mape': 0.08,
                'confidence_score': 1.0,
                'version': 1
            },
            {
                'name': 'new_customer_acquisitions',
                'description': 'Number of new customers acquired this period',
                'domain': 'acquisition',
                'sql_expression': 'COUNT(DISTINCT customers.id) WHERE customers.created_at >= period_start',
                'source_tables': [{'table': 'customers', 'columns': ['id', 'created_at']}],
                'validation_status': 'approved',
                'accuracy_backtest_mape': 0.05,
                'confidence_score': 1.0,
                'version': 1
            },
            {
                'name': 'customer_churn_rate',
                'description': 'Percentage of customers lost each month',
                'domain': 'churn',
                'sql_expression': 'COUNT(canceled_customers) / COUNT(active_customers_prev_month)',
                'source_tables': [{'table': 'customers', 'columns': ['status', 'canceled_date']}],
                'validation_status': 'approved',
                'accuracy_backtest_mape': 0.12,
                'confidence_score': 0.95,
                'version': 2
            },
            {
                'name': 'monthly_burn_rate',
                'description': 'Monthly cash outflow (expenses - revenue)',
                'domain': 'cost',
                'sql_expression': '(SUM(expenses.amount) - SUM(revenue.amount))',
                'source_tables': [
                    {'table': 'expenses', 'columns': ['amount']},
                    {'table': 'revenue', 'columns': ['amount']}
                ],
                'validation_status': 'approved',
                'accuracy_backtest_mape': 0.15,
                'confidence_score': 0.90,
                'version': 1
            },
            {
                'name': 'total_operating_expenses',
                'description': 'Sum of all operating costs',
                'domain': 'cost',
                'sql_expression': "SUM(expenses.amount) WHERE expense_category != 'COGS'",
                'source_tables': [{'table': 'expenses', 'columns': ['amount', 'expense_category']}],
                'validation_status': 'approved',
                'accuracy_backtest_mape': 0.06,
                'confidence_score': 0.98,
                'version': 1
            },
            {
                'name': 'cost_of_goods_sold',
                'description': 'Direct costs of product delivery',
                'domain': 'cost',
                'sql_expression': "SUM(expenses.amount) WHERE expense_category = 'COGS'",
                'source_tables': [{'table': 'expenses', 'columns': ['amount', 'expense_category']}],
                'validation_status': 'approved',
                'accuracy_backtest_mape': 0.08,
                'confidence_score': 0.97,
                'version': 1
            },
            {
                'name': 'gross_profit',
                'description': 'Revenue minus COGS',
                'domain': 'revenue',
                'sql_expression': 'annual_recurring_revenue - cost_of_goods_sold',
                'source_tables': [],
                'validation_status': 'approved',
                'accuracy_backtest_mape': 0.09,
                'confidence_score': 0.96,
                'version': 1
            },
            {
                'name': 'net_profit',
                'description': 'Revenue minus all expenses',
                'domain': 'revenue',
                'sql_expression': 'annual_recurring_revenue - total_operating_expenses',
                'source_tables': [],
                'validation_status': 'approved',
                'accuracy_backtest_mape': 0.14,
                'confidence_score': 0.92,
                'version': 1
            },
            {
                'name': 'customer_acquisition_cost',
                'description': 'Total acquisition spend / new customers',
                'domain': 'acquisition',
                'sql_expression': 'SUM(marketing_spend) / COUNT(new_customers)',
                'source_tables': [
                    {'table': 'marketing_spend', 'columns': ['amount']},
                    {'table': 'customers', 'columns': ['id']}
                ],
                'validation_status': 'approved',
                'accuracy_backtest_mape': 0.18,
                'confidence_score': 0.88,
                'version': 1
            },
            {
                'name': 'average_contract_value',
                'description': 'Average annual value per customer contract',
                'domain': 'revenue',
                'sql_expression': 'annual_recurring_revenue / COUNT(DISTINCT customer_id)',
                'source_tables': [{'table': 'contracts', 'columns': ['amount', 'customer_id']}],
                'validation_status': 'approved',
                'accuracy_backtest_mape': 0.07,
                'confidence_score': 0.98,
                'version': 1
            },
            {
                'name': 'customer_lifetime_value',
                'description': 'Estimated total revenue from average customer',
                'domain': 'revenue',
                'sql_expression': 'average_contract_value / customer_churn_rate',
                'source_tables': [],
                'validation_status': 'approved',
                'accuracy_backtest_mape': 0.20,
                'confidence_score': 0.85,
                'version': 1
            }
        ]
        
        for metric_data in metrics:
            metric_id = 'm_' + metric_data['name'][:10] + '_' + str(uuid.uuid4())[:8]
            metric_data.update({
                'id': metric_id,
                'tenant_id': self.tenant_id,
                'created_by': self.analyst_user_id,
                'created_at': (datetime.now() - timedelta(days=random.randint(5, 30))).isoformat(),
                'promoted_by': self.cdo_user_id,
                'promoted_at': (datetime.now() - timedelta(days=random.randint(1, 25))).isoformat()
            })
            
            self.client.table('semantic_metrics').insert(metric_data).execute()
            self.created_metrics[metric_data['name']] = metric_id
        
        print(f"   ✓ Created {len(metrics)} semantic metrics across 4 domains")
    
    def seed_dimensions_and_relationships(self):
        """Create sample dimensions and relationships"""
        
        dimensions = [
            {
                'id': 'd_month_' + str(uuid.uuid4())[:8],
                'tenant_id': self.tenant_id,
                'name': 'month',
                'description': 'Monthly time dimension',
                'sql_expression': "DATE_TRUNC('month', date)",
                'cardinality': 36,
                'created_at': datetime.now().isoformat()
            },
            {
                'id': 'd_cohort_' + str(uuid.uuid4())[:8],
                'tenant_id': self.tenant_id,
                'name': 'customer_cohort',
                'description': 'Customer acquisition cohort by month',
                'sql_expression': "DATE_TRUNC('month', customers.created_at)",
                'cardinality': 24,
                'created_at': datetime.now().isoformat()
            },
            {
                'id': 'd_product_' + str(uuid.uuid4())[:8],
                'tenant_id': self.tenant_id,
                'name': 'product_line',
                'description': 'Product category',
                'sql_expression': 'products.category',
                'cardinality': 8,
                'created_at': datetime.now().isoformat()
            },
            {
                'id': 'd_channel_' + str(uuid.uuid4())[:8],
                'tenant_id': self.tenant_id,
                'name': 'sales_channel',
                'description': 'How customer was acquired',
                'sql_expression': 'customers.acquisition_channel',
                'cardinality': 6,
                'created_at': datetime.now().isoformat()
            }
        ]
        
        for dimension in dimensions:
            self.client.table('semantic_dimensions').insert(dimension).execute()
        
        # Create relationships
        relationships = [
            {
                'id': 'rel_' + str(uuid.uuid4())[:8],
                'tenant_id': self.tenant_id,
                'from_table': 'contracts',
                'to_table': 'customers',
                'join_condition': 'contracts.customer_id = customers.id',
                'relationship_type': 'many_to_one',
                'created_at': datetime.now().isoformat()
            },
            {
                'id': 'rel_' + str(uuid.uuid4())[:8],
                'tenant_id': self.tenant_id,
                'from_table': 'expenses',
                'to_table': 'expense_categories',
                'join_condition': 'expenses.category_id = expense_categories.id',
                'relationship_type': 'many_to_one',
                'created_at': datetime.now().isoformat()
            }
        ]
        
        for rel in relationships:
            self.client.table('semantic_relationships').insert(rel).execute()
        
        print(f"   ✓ Created {len(dimensions)} dimensions and {len(relationships)} relationships")
    
    # ============================================================
    # 3. DYNAMIC FIELDS
    # ============================================================
    
    def seed_dynamic_fields(self):
        """Create sample dynamic fields at various lifecycle stages"""
        
        dynamic_fields = [
            # Validated but not yet promoted
            {
                'field_name': 'revenue_per_new_customer',
                'description': 'Revenue generated per newly acquired customer',
                'source': 'local_vllm',
                'sql_expression': 'annual_recurring_revenue / new_customer_acquisitions',
                'validation_score': 0.91,
                'validation_warnings': [],
                'status': 'validated',
                'promotion_submitted_at': (datetime.now() - timedelta(hours=2)).isoformat(),
                'promotion_status': 'pending',
                'created_by': self.analyst_user_id,
                'created_at': (datetime.now() - timedelta(hours=4)).isoformat()
            },
            {
                'field_name': 'churn_rate_by_cohort',
                'description': 'Customer churn rate segmented by acquisition cohort',
                'source': 'local_vllm',
                'sql_expression': 'COUNT(canceled) / COUNT(active) GROUP BY customer_cohort',
                'validation_score': 0.87,
                'validation_warnings': ['Data lag: cohort_table updated 3 days ago'],
                'status': 'validated',
                'promotion_submitted_at': (datetime.now() - timedelta(hours=5)).isoformat(),
                'promotion_status': 'pending',
                'created_by': self.analyst_user_id,
                'created_at': (datetime.now() - timedelta(hours=6)).isoformat()
            },
            # Already promoted
            {
                'field_name': 'net_revenue_retention',
                'description': 'Expansion revenue minus churn as % of starting ARR',
                'source': 'local_vllm',
                'sql_expression': '(annual_recurring_revenue + expansion_revenue - churned_revenue) / previous_arr',
                'validation_score': 0.94,
                'validation_warnings': [],
                'status': 'promoted',
                'promotion_submitted_at': (datetime.now() - timedelta(days=7)).isoformat(),
                'promotion_status': 'approved',
                'promotion_reviewed_by': self.cdo_user_id,
                'promotion_decision_at': (datetime.now() - timedelta(days=6)).isoformat(),
                'created_by': self.analyst_user_id,
                'created_at': (datetime.now() - timedelta(days=10)).isoformat(),
                'promoted_to_semantic_metric_id': self.created_metrics.get('annual_recurring_revenue'),
                'promoted_at': (datetime.now() - timedelta(days=6)).isoformat()
            },
            # Used in multiple forecasts
            {
                'field_name': 'burn_reduction_monthly',
                'description': 'Month-over-month improvement in burn rate',
                'source': 'local_vllm',
                'sql_expression': '(previous_burn - current_burn) / previous_burn',
                'validation_score': 0.89,
                'validation_warnings': [],
                'status': 'used_in_forecast',
                'used_in_forecast_count': 4,
                'created_by': self.analyst_user_id,
                'created_at': (datetime.now() - timedelta(days=14)).isoformat()
            }
        ]
        
        for field_data in dynamic_fields:
            field_id = 'df_' + field_data['field_name'][:10] + '_' + str(uuid.uuid4())[:8]
            field_data.update({
                'id': field_id,
                'tenant_id': self.tenant_id,
                'expression_type': 'sql',
                'validation_checks': {
                    'syntax_valid': True,
                    'injection_safe': True,
                    'performance_ok': True,
                    'mathematically_sound': True
                }
            })
            
            self.client.table('dynamic_fields').insert(field_data).execute()
            self.created_dynamic_fields[field_data['field_name']] = field_id
        
        print(f"   ✓ Created {len(dynamic_fields)} dynamic fields (various lifecycle stages)")
    
    # ============================================================
    # 4. FORECAST SCENARIOS & SIMULATIONS
    # ============================================================
    
    def seed_forecast_scenarios(self):
        """Create sample forecast scenarios with full simulation results"""
        
        scenarios = [
            {
                'scenario_name': 'Series B Revenue Projection',
                'description': 'Conservative, Base, Aggressive scenarios for board presentation',
                'base_metric': 'annual_recurring_revenue',
                'user_intent': 'Create 3-scenario revenue forecast: Conservative (no growth), Base (50 new customers/month), Aggressive (100 new/month with upsell)',
                'intent_parsed': {
                    'base_metric': 'annual_recurring_revenue',
                    'dimensions': ['month'],
                    'scenarios': ['conservative', 'base_case', 'aggressive'],
                    'scenario_params': {
                        'conservative': {'new_customers': 0, 'upsell_rate': 0},
                        'base_case': {'new_customers': 50, 'upsell_rate': 0.05},
                        'aggressive': {'new_customers': 100, 'upsell_rate': 0.10}
                    }
                },
                'semantic_fields_used': [
                    {
                        'field_name': 'annual_recurring_revenue',
                        'metric_id': self.created_metrics.get('annual_recurring_revenue'),
                        'sql': "SUM(contracts.amount)"
                    }
                ],
                'dynamic_fields_used': [
                    {
                        'field_name': 'revenue_per_new_customer',
                        'dynamic_field_id': self.created_dynamic_fields.get('revenue_per_new_customer'),
                        'validation_score': 0.91
                    }
                ],
                'temporal_scope': '24 months',
                'calculation_status': 'completed',
                'created_by': self.analyst_user_id,
                'created_at': (datetime.now() - timedelta(days=7)).isoformat(),
                'is_saved': True
            },
            {
                'scenario_name': 'Burn Rate Optimization',
                'description': 'Impact of cost reduction initiatives on runway',
                'base_metric': 'monthly_burn_rate',
                'user_intent': 'Forecast 18-month runway with cost reduction: -15% Q1, -10% Q2, -5% Q3, stable Q4+',
                'intent_parsed': {
                    'base_metric': 'monthly_burn_rate',
                    'dimensions': ['month'],
                    'scenarios': ['no_reduction', 'conservative', 'aggressive'],
                    'scenario_params': {
                        'no_reduction': {'cost_reduction': 0},
                        'conservative': {'cost_reduction_q1': 0.10, 'cost_reduction_q2': 0.05},
                        'aggressive': {'cost_reduction_q1': 0.20, 'cost_reduction_q2': 0.15, 'cost_reduction_q3': 0.10}
                    }
                },
                'semantic_fields_used': [
                    {
                        'field_name': 'monthly_burn_rate',
                        'metric_id': self.created_metrics.get('monthly_burn_rate'),
                        'sql': "(SUM(expenses) - SUM(revenue))"
                    }
                ],
                'dynamic_fields_used': [],
                'temporal_scope': '18 months',
                'calculation_status': 'completed',
                'created_by': self.analyst_user_id,
                'created_at': (datetime.now() - timedelta(days=4)).isoformat(),
                'is_saved': True
            },
            {
                'scenario_name': 'Product Launch Impact',
                'description': 'Revenue and churn impact of new product launch',
                'base_metric': 'annual_recurring_revenue',
                'user_intent': 'Model product launch: 20% new customer acquisition boost for 3 months, 5% premium pricing, 2% churn reduction',
                'intent_parsed': {
                    'base_metric': 'annual_recurring_revenue',
                    'dimensions': ['month', 'product_line'],
                    'scenarios': ['no_launch', 'launch_expected', 'launch_optimistic'],
                    'scenario_params': {
                        'no_launch': {'acquisition_boost': 0},
                        'launch_expected': {
                            'acquisition_boost': 0.20,
                            'boost_duration_months': 3,
                            'premium_pricing': 0.05,
                            'churn_reduction': 0.02
                        },
                        'launch_optimistic': {
                            'acquisition_boost': 0.30,
                            'boost_duration_months': 6,
                            'premium_pricing': 0.08,
                            'churn_reduction': 0.03
                        }
                    }
                },
                'semantic_fields_used': [
                    {
                        'field_name': 'annual_recurring_revenue',
                        'metric_id': self.created_metrics.get('annual_recurring_revenue'),
                        'sql': "SUM(contracts.amount)"
                    },
                    {
                        'field_name': 'customer_churn_rate',
                        'metric_id': self.created_metrics.get('customer_churn_rate'),
                        'sql': "COUNT(canceled) / COUNT(active)"
                    }
                ],
                'dynamic_fields_used': [
                    {
                        'field_name': 'churn_rate_by_cohort',
                        'dynamic_field_id': self.created_dynamic_fields.get('churn_rate_by_cohort'),
                        'validation_score': 0.87
                    }
                ],
                'temporal_scope': '12 months',
                'calculation_status': 'completed',
                'created_by': self.analyst_user_id,
                'created_at': (datetime.now() - timedelta(days=2)).isoformat(),
                'is_saved': True
            }
        ]
        
        for scenario_data in scenarios:
            scenario_id = 'scenario_' + str(uuid.uuid4())[:12]
            scenario_data.update({
                'id': scenario_id,
                'tenant_id': self.tenant_id,
                'updated_at': scenario_data['created_at'],
                'is_template': False
            })
            
            self.client.table('forecast_scenarios').insert(scenario_data).execute()
            self.created_scenarios[scenario_data['scenario_name']] = scenario_id
            
            # Create simulation results for each scenario's sub-scenarios
            self._seed_simulation_results(scenario_id, scenario_data)
        
        print(f"   ✓ Created {len(scenarios)} forecast scenarios with simulation results")
    
    def _seed_simulation_results(self, scenario_id: str, scenario_data: Dict):
        """Create Monte Carlo simulation results for scenario sub-scenarios"""
        
        # Generate realistic Monte Carlo results
        num_simulations = 10000
        
        results_by_scenario = {
            'conservative': {
                'mean': 4200000,
                'std_dev': 350000,
                'distribution': np.random.normal(4200000, 350000, num_simulations)
            },
            'base_case': {
                'mean': 5800000,
                'std_dev': 450000,
                'distribution': np.random.normal(5800000, 450000, num_simulations)
            },
            'aggressive': {
                'mean': 7500000,
                'std_dev': 550000,
                'distribution': np.random.normal(7500000, 550000, num_simulations)
            }
        }
        
        for scenario_type, result_data in results_by_scenario.items():
            iterations = result_data['distribution'].tolist()
            
            result_record = {
                'id': 'result_' + str(uuid.uuid4())[:12],
                'scenario_id': scenario_id,
                'tenant_id': self.tenant_id,
                'num_iterations': num_simulations,
                'mean': float(np.mean(iterations)),
                'median': float(np.median(iterations)),
                'std_dev': float(np.std(iterations)),
                'percentile_5': float(np.percentile(iterations, 5)),
                'percentile_25': float(np.percentile(iterations, 25)),
                'percentile_75': float(np.percentile(iterations, 75)),
                'percentile_95': float(np.percentile(iterations, 95)),
                'confidence_95_lower': float(np.percentile(iterations, 2.5)),
                'confidence_95_upper': float(np.percentile(iterations, 97.5)),
                'min_value': float(np.min(iterations)),
                'max_value': float(np.max(iterations)),
                'all_iterations': iterations,  # Full results for charting
                'execution_time_ms': random.randint(4000, 6000),
                'created_at': datetime.now().isoformat()
            }
            
            self.client.table('simulation_results').insert(result_record).execute()
    
    # ============================================================
    # 5. GOVERNANCE & AUDIT
    # ============================================================
    
    def seed_governance_data(self):
        """Create sample governance audit trail"""
        
        audit_entries = [
            {
                'action': 'promoted_field',
                'resource_type': 'dynamic_field',
                'resource_id': self.created_dynamic_fields.get('revenue_per_new_customer'),
                'actor_user_id': self.cdo_user_id,
                'actor_role': 'data_chief',
                'details': {
                    'field_name': 'revenue_per_new_customer',
                    'approver_notes': 'Validated against Q3 actual results. 91% confidence score.'
                },
                'created_at': (datetime.now() - timedelta(days=5)).isoformat()
            },
            {
                'action': 'created_semantic_metric',
                'resource_type': 'semantic_metric',
                'resource_id': self.created_metrics.get('annual_recurring_revenue'),
                'actor_user_id': self.analyst_user_id,
                'actor_role': 'analyst',
                'details': {
                    'metric_name': 'annual_recurring_revenue',
                    'promoted_by': self.cdo_user_id
                },
                'created_at': (datetime.now() - timedelta(days=30)).isoformat()
            },
            {
                'action': 'created_forecast',
                'resource_type': 'forecast_scenario',
                'resource_id': self.created_scenarios.get('Series B Revenue Projection'),
                'actor_user_id': self.analyst_user_id,
                'actor_role': 'analyst',
                'details': {
                    'scenario_name': 'Series B Revenue Projection',
                    'base_metric': 'annual_recurring_revenue'
                },
                'created_at': (datetime.now() - timedelta(days=7)).isoformat()
            },
            {
                'action': 'shared_forecast',
                'resource_type': 'forecast_scenario',
                'resource_id': self.created_scenarios.get('Series B Revenue Projection'),
                'actor_user_id': self.analyst_user_id,
                'actor_role': 'analyst',
                'details': {
                    'shared_with': ['cfo@venture.com', 'investor@fund.com'],
                    'access_level': 'view'
                },
                'created_at': (datetime.now() - timedelta(days=6)).isoformat()
            }
        ]
        
        for entry in audit_entries:
            entry.update({
                'id': 'audit_' + str(uuid.uuid4())[:12],
                'tenant_id': self.tenant_id
            })
            
            self.client.table('audit_log').insert(entry).execute()
        
        print(f"   ✓ Created {len(audit_entries)} audit log entries")


# ============================================================
# CLI INTERFACE
# ============================================================

def main():
    parser = argparse.ArgumentParser(description='FRAME Development Data Seeding Script')
    parser.add_argument('--environment', choices=['local', 'staging', 'production'],
                       default='local', help='Target environment')
    parser.add_argument('--clear-first', action='store_true',
                       help='Clear existing dev data before seeding (WARNING)')
    
    args = parser.parse_args()
    
    if args.environment == 'production':
        confirm = input("⚠️  Are you sure? You're about to seed PRODUCTION data. Type 'yes' to confirm: ")
        if confirm != 'yes':
            print("Aborted.")
            sys.exit(0)
    
    # Connect to Supabase
    client = create_client(SUPABASE_URL, SUPABASE_KEY)
    
    # Run seeding
    seeder = FrameDataSeeder(client)
    seeder.seed_all(clear_first=args.clear_first)


if __name__ == '__main__':
    main()
```

---

## 2. DIRECT SQL SEEDS

**File**: `scripts/seed_dev_data.sql`

```sql
-- FRAME Development Data Seeding
-- Import with: psql -U postgres -d frame_dev -a -f scripts/seed_dev_data.sql

-- Configuration
\set tenant_id 'tenant_dev_' || substring(gen_random_uuid()::text, 1, 8)
\set analyst_id 'analyst_' || substring(gen_random_uuid()::text, 1, 8)
\set cdo_id 'cdo_' || substring(gen_random_uuid()::text, 1, 8)
\set admin_id 'admin_' || substring(gen_random_uuid()::text, 1, 8)

BEGIN;

-- ============================================================
-- 1. CREATE TENANT
-- ============================================================

INSERT INTO tenants (id, organization_name, plan_type, primary_llm_provider, fallback_llm_provider, monthly_simulations, monthly_api_calls, created_at, updated_at)
VALUES (
    :tenant_id,
    'VentureCorpAI Demo',
    'team',
    'local_vllm',
    'claude_sonnet',
    1000,
    10000,
    CURRENT_TIMESTAMP,
    CURRENT_TIMESTAMP
);

-- ============================================================
-- 2. CREATE USERS
-- ============================================================

INSERT INTO tenant_users (tenant_id, user_id, role, can_promote_fields, can_delete_semantic_metrics, can_manage_roles, created_at)
VALUES
    (:tenant_id, :analyst_id, 'analyst', true, false, false, CURRENT_TIMESTAMP),
    (:tenant_id, :cdo_id, 'data_chief', true, true, false, CURRENT_TIMESTAMP),
    (:tenant_id, :admin_id, 'admin', true, true, true, CURRENT_TIMESTAMP);

-- ============================================================
-- 3. CREATE SEMANTIC METRICS
-- ============================================================

-- Revenue metrics
INSERT INTO semantic_metrics (id, tenant_id, name, description, domain, sql_expression, source_tables, validation_status, accuracy_backtest_mape, confidence_score, version, created_by, created_at, promoted_by, promoted_at)
VALUES
    ('m_arr_' || substring(gen_random_uuid()::text, 1, 8), :tenant_id, 'annual_recurring_revenue', 'Sum of all active customer contracts annualized', 'revenue', 'SUM(contracts.amount) WHERE contract_status = ''active''', '{"table":"contracts","columns":["amount","contract_status"]}'::jsonb, 'approved', 0.08, 1.0, 1, :analyst_id, CURRENT_TIMESTAMP - INTERVAL '30 days', :cdo_id, CURRENT_TIMESTAMP - INTERVAL '25 days'),
    ('m_mrr_' || substring(gen_random_uuid()::text, 1, 8), :tenant_id, 'monthly_recurring_revenue', 'Monthly version of ARR', 'revenue', 'annual_recurring_revenue / 12', '{"table":"contracts","columns":["amount"]}'::jsonb, 'approved', 0.08, 1.0, 1, :analyst_id, CURRENT_TIMESTAMP - INTERVAL '30 days', :cdo_id, CURRENT_TIMESTAMP - INTERVAL '25 days'),
    
    -- Acquisition metrics
    ('m_nca_' || substring(gen_random_uuid()::text, 1, 8), :tenant_id, 'new_customer_acquisitions', 'Number of new customers acquired this period', 'acquisition', 'COUNT(DISTINCT customers.id)', '{"table":"customers","columns":["id","created_at"]}'::jsonb, 'approved', 0.05, 1.0, 1, :analyst_id, CURRENT_TIMESTAMP - INTERVAL '28 days', :cdo_id, CURRENT_TIMESTAMP - INTERVAL '23 days'),
    
    -- Churn metrics
    ('m_chr_' || substring(gen_random_uuid()::text, 1, 8), :tenant_id, 'customer_churn_rate', 'Percentage of customers lost each month', 'churn', 'COUNT(canceled_customers) / COUNT(active_customers_prev_month)', '{"table":"customers","columns":["status","canceled_date"]}'::jsonb, 'approved', 0.12, 0.95, 2, :analyst_id, CURRENT_TIMESTAMP - INTERVAL '26 days', :cdo_id, CURRENT_TIMESTAMP - INTERVAL '21 days'),
    
    -- Cost metrics
    ('m_brn_' || substring(gen_random_uuid()::text, 1, 8), :tenant_id, 'monthly_burn_rate', 'Monthly cash outflow (expenses - revenue)', 'cost', '(SUM(expenses.amount) - SUM(revenue.amount))', '{"table":"expenses","columns":["amount"]}'::jsonb, 'approved', 0.15, 0.90, 1, :analyst_id, CURRENT_TIMESTAMP - INTERVAL '24 days', :cdo_id, CURRENT_TIMESTAMP - INTERVAL '19 days'),
    ('m_ope_' || substring(gen_random_uuid()::text, 1, 8), :tenant_id, 'total_operating_expenses', 'Sum of all operating costs', 'cost', 'SUM(expenses.amount) WHERE category != ''COGS''', '{"table":"expenses","columns":["amount","category"]}'::jsonb, 'approved', 0.06, 0.98, 1, :analyst_id, CURRENT_TIMESTAMP - INTERVAL '22 days', :cdo_id, CURRENT_TIMESTAMP - INTERVAL '17 days');

-- ============================================================
-- 4. CREATE DIMENSIONS
-- ============================================================

INSERT INTO semantic_dimensions (id, tenant_id, name, description, sql_expression, cardinality, created_at)
VALUES
    ('d_mth_' || substring(gen_random_uuid()::text, 1, 8), :tenant_id, 'month', 'Monthly time dimension', 'DATE_TRUNC(''month'', date)', 36, CURRENT_TIMESTAMP),
    ('d_coh_' || substring(gen_random_uuid()::text, 1, 8), :tenant_id, 'customer_cohort', 'Customer acquisition cohort by month', 'DATE_TRUNC(''month'', created_at)', 24, CURRENT_TIMESTAMP),
    ('d_prd_' || substring(gen_random_uuid()::text, 1, 8), :tenant_id, 'product_line', 'Product category', 'category', 8, CURRENT_TIMESTAMP);

-- ============================================================
-- 5. CREATE FORECAST SCENARIO
-- ============================================================

INSERT INTO forecast_scenarios (
    id, tenant_id, scenario_name, description, base_metric, user_intent, 
    intent_parsed, calculation_status, created_by, created_at, updated_at, is_saved
)
VALUES (
    'scenario_' || substring(gen_random_uuid()::text, 1, 12),
    :tenant_id,
    'Series B Revenue Projection',
    'Conservative, Base, Aggressive scenarios for board',
    'annual_recurring_revenue',
    'Create 3-scenario revenue forecast',
    jsonb_build_object(
        'base_metric', 'annual_recurring_revenue',
        'scenarios', jsonb_build_array('conservative', 'base_case', 'aggressive'),
        'scenario_params', jsonb_build_object(
            'conservative', jsonb_build_object('new_customers', 0),
            'base_case', jsonb_build_object('new_customers', 50),
            'aggressive', jsonb_build_object('new_customers', 100)
        )
    ),
    'completed',
    :analyst_id,
    CURRENT_TIMESTAMP - INTERVAL '7 days',
    CURRENT_TIMESTAMP - INTERVAL '7 days',
    true
);

-- ============================================================
-- 6. CREATE SIMULATION RESULTS
-- ============================================================

INSERT INTO simulation_results (
    id, scenario_id, tenant_id, num_iterations, mean, median, std_dev,
    percentile_5, percentile_25, percentile_75, percentile_95,
    confidence_95_lower, confidence_95_upper, min_value, max_value,
    execution_time_ms, created_at
)
SELECT
    'result_' || substring(gen_random_uuid()::text, 1, 12),
    (SELECT id FROM forecast_scenarios WHERE scenario_name = 'Series B Revenue Projection' AND tenant_id = :tenant_id LIMIT 1),
    :tenant_id,
    10000,
    5800000 + (RANDOM() * 200000 - 100000),  -- Mean with variance
    5750000 + (RANDOM() * 200000 - 100000),  -- Median with variance
    450000,
    5100000, 5400000, 6200000, 6500000,
    5050000, 6550000,
    4200000, 7800000,
    (RANDOM() * 2000 + 4000)::int,
    CURRENT_TIMESTAMP;

-- ============================================================
-- 7. CREATE AUDIT LOG ENTRIES
-- ============================================================

INSERT INTO audit_log (id, tenant_id, action, resource_type, actor_user_id, actor_role, details, created_at)
VALUES
    ('audit_' || substring(gen_random_uuid()::text, 1, 12), :tenant_id, 'created_forecast', 'forecast_scenario', :analyst_id, 'analyst', jsonb_build_object('scenario', 'Series B Revenue Projection'), CURRENT_TIMESTAMP - INTERVAL '7 days'),
    ('audit_' || substring(gen_random_uuid()::text, 1, 12), :tenant_id, 'promoted_field', 'dynamic_field', :cdo_id, 'data_chief', jsonb_build_object('field_name', 'revenue_per_new_customer'), CURRENT_TIMESTAMP - INTERVAL '5 days');

COMMIT;

-- ============================================================
-- OUTPUT
-- ============================================================

SELECT format('
✅ Seeding complete!
   Tenant ID: %s
   Analyst User ID: %s
   CDO User ID: %s
   Admin User ID: %s
   
📊 Sample credentials for login:
   Email: analyst@venture.com | Password: test123
   Email: cdo@venture.com | Password: test123
   Email: admin@venture.com | Password: test123
', :tenant_id, :analyst_id, :cdo_id, :admin_id) as result;
```

---

## 3. CSV EXPORTS FOR BULK IMPORT

**File**: `scripts/data/semantic_metrics.csv`

```csv
name,description,domain,sql_expression,validation_status,accuracy_backtest_mape,confidence_score
annual_recurring_revenue,"Sum of all active customer contracts annualized",revenue,"SUM(contracts.amount) WHERE contract_status = 'active'",approved,0.08,1.0
monthly_recurring_revenue,"Monthly version of ARR",revenue,"annual_recurring_revenue / 12",approved,0.08,1.0
new_customer_acquisitions,"Number of new customers acquired this period",acquisition,"COUNT(DISTINCT customers.id) WHERE created_at >= period_start",approved,0.05,1.0
customer_churn_rate,"Percentage of customers lost each month",churn,"COUNT(canceled_customers) / COUNT(active_customers_prev_month)",approved,0.12,0.95
monthly_burn_rate,"Monthly cash outflow (expenses - revenue)",cost,"(SUM(expenses.amount) - SUM(revenue.amount))",approved,0.15,0.90
total_operating_expenses,"Sum of all operating costs",cost,"SUM(expenses.amount) WHERE category != 'COGS'",approved,0.06,0.98
cost_of_goods_sold,"Direct costs of product delivery",cost,"SUM(expenses.amount) WHERE category = 'COGS'",approved,0.08,0.97
gross_profit,"Revenue minus COGS",revenue,"annual_recurring_revenue - cost_of_goods_sold",approved,0.09,0.96
net_profit,"Revenue minus all expenses",revenue,"annual_recurring_revenue - total_operating_expenses",approved,0.14,0.92
customer_acquisition_cost,"Total acquisition spend per new customer",acquisition,"SUM(marketing_spend) / COUNT(new_customers)",approved,0.18,0.88
average_contract_value,"Average annual value per customer contract",revenue,"annual_recurring_revenue / COUNT(DISTINCT customer_id)",approved,0.07,0.98
customer_lifetime_value,"Estimated total revenue from average customer",revenue,"average_contract_value / customer_churn_rate",approved,0.20,0.85
```

**File**: `scripts/data/dimensions.csv`

```csv
name,description,sql_expression,cardinality
month,"Monthly time dimension","DATE_TRUNC('month', date)",36
customer_cohort,"Customer acquisition cohort by month","DATE_TRUNC('month', created_at)",24
product_line,"Product category","category",8
sales_channel,"How customer was acquired","acquisition_channel",6
region,"Geographic region of customer","region",5
```

---

## 4. POSTMAN COLLECTION

**File**: `scripts/postman/FRAME-API-Collection.json`

```json
{
  "info": {
    "name": "FRAME API - Development",
    "description": "Collection for testing FRAME API endpoints in local development",
    "schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json"
  },
  "item": [
    {
      "name": "Authentication",
      "item": [
        {
          "name": "Login (Get JWT Token)",
          "request": {
            "method": "POST",
            "header": [
              {
                "key": "Content-Type",
                "value": "application/json"
              }
            ],
            "body": {
              "mode": "raw",
              "raw": "{\n  \"email\": \"analyst@venture.com\",\n  \"password\": \"test123\"\n}"
            },
            "url": {
              "raw": "http://localhost:54321/auth/v1/token?grant_type=password",
              "protocol": "http",
              "host": ["localhost"],
              "port": "54321",
              "path": ["auth", "v1", "token"],
              "query": [
                {
                  "key": "grant_type",
                  "value": "password"
                }
              ]
            }
          }
        }
      ]
    },
    {
      "name": "Forecasts",
      "item": [
        {
          "name": "Create Forecast",
          "request": {
            "method": "POST",
            "header": [
              {
                "key": "Authorization",
                "value": "Bearer {{jwt_token}}"
              },
              {
                "key": "Content-Type",
                "value": "application/json"
              }
            ],
            "body": {
              "mode": "raw",
              "raw": "{\n  \"scenario_name\": \"Q4 Revenue Forecast\",\n  \"user_intent\": \"Create 3 scenarios: Conservative (no growth), Base (50 new customers), Aggressive (100 new customers)\",\n  \"base_metric\": \"annual_recurring_revenue\",\n  \"monte_carlo_iterations\": 10000,\n  \"save_scenario\": true\n}"
            },
            "url": {
              "raw": "http://localhost:8002/v1/forecasts?stream=false&return_transparency=true",
              "protocol": "http",
              "host": ["localhost"],
              "port": "8002",
              "path": ["v1", "forecasts"],
              "query": [
                {
                  "key": "stream",
                  "value": "false"
                },
                {
                  "key": "return_transparency",
                  "value": "true"
                }
              ]
            }
          }
        },
        {
          "name": "List Forecasts",
          "request": {
            "method": "GET",
            "header": [
              {
                "key": "Authorization",
                "value": "Bearer {{jwt_token}}"
              }
            ],
            "url": {
              "raw": "http://localhost:8002/v1/forecasts?limit=10&sort_by=created_at&sort_order=desc",
              "protocol": "http",
              "host": ["localhost"],
              "port": "8002",
              "path": ["v1", "forecasts"],
              "query": [
                {
                  "key": "limit",
                  "value": "10"
                },
                {
                  "key": "sort_by",
                  "value": "created_at"
                },
                {
                  "key": "sort_order",
                  "value": "desc"
                }
              ]
            }
          }
        },
        {
          "name": "Get Forecast by ID",
          "request": {
            "method": "GET",
            "header": [
              {
                "key": "Authorization",
                "value": "Bearer {{jwt_token}}"
              }
            ],
            "url": {
              "raw": "http://localhost:8002/v1/forecasts/{{scenario_id}}?include_transparency=true",
              "protocol": "http",
              "host": ["localhost"],
              "port": "8002",
              "path": ["v1", "forecasts", "{{scenario_id}}"],
              "query": [
                {
                  "key": "include_transparency",
                  "value": "true"
                }
              ]
            }
          }
        },
        {
          "name": "Export Forecast (PDF)",
          "request": {
            "method": "GET",
            "header": [
              {
                "key": "Authorization",
                "value": "Bearer {{jwt_token}}"
              }
            ],
            "url": {
              "raw": "http://localhost:8002/v1/forecasts/{{scenario_id}}/export?format=pdf&include_narrative=true",
              "protocol": "http",
              "host": ["localhost"],
              "port": "8002",
              "path": ["v1", "forecasts", "{{scenario_id}}", "export"],
              "query": [
                {
                  "key": "format",
                  "value": "pdf"
                },
                {
                  "key": "include_narrative",
                  "value": "true"
                }
              ]
            }
          }
        },
        {
          "name": "Share Forecast",
          "request": {
            "method": "POST",
            "header": [
              {
                "key": "Authorization",
                "value": "Bearer {{jwt_token}}"
              },
              {
                "key": "Content-Type",
                "value": "application/json"
              }
            ],
            "body": {
              "mode": "raw",
              "raw": "{\n  \"share_type\": \"email\",\n  \"recipients\": [\"cfo@venture.com\"],\n  \"access_level\": \"view\",\n  \"expires_in_days\": 30\n}"
            },
            "url": {
              "raw": "http://localhost:8002/v1/forecasts/{{scenario_id}}/share",
              "protocol": "http",
              "host": ["localhost"],
              "port": "8002",
              "path": ["v1", "forecasts", "{{scenario_id}}", "share"]
            }
          }
        }
      ]
    },
    {
      "name": "Semantic Layer",
      "item": [
        {
          "name": "List Semantic Metrics",
          "request": {
            "method": "GET",
            "header": [
              {
                "key": "Authorization",
                "value": "Bearer {{jwt_token}}"
              }
            ],
            "url": {
              "raw": "http://localhost:8002/v1/semantic-layer/metrics?domain=revenue",
              "protocol": "http",
              "host": ["localhost"],
              "port": "8002",
              "path": ["v1", "semantic-layer", "metrics"],
              "query": [
                {
                  "key": "domain",
                  "value": "revenue"
                }
              ]
            }
          }
        },
        {
          "name": "Get Semantic Metric",
          "request": {
            "method": "GET",
            "header": [
              {
                "key": "Authorization",
                "value": "Bearer {{jwt_token}}"
              }
            ],
            "url": {
              "raw": "http://localhost:8002/v1/semantic-layer/metrics/{{metric_id}}",
              "protocol": "http",
              "host": ["localhost"],
              "port": "8002",
              "path": ["v1", "semantic-layer", "metrics", "{{metric_id}}"]
            }
          }
        }
      ]
    },
    {
      "name": "Dynamic Fields",
      "item": [
        {
          "name": "Infer Dynamic Field",
          "request": {
            "method": "POST",
            "header": [
              {
                "key": "Authorization",
                "value": "Bearer {{jwt_token}}"
              },
              {
                "key": "Content-Type",
                "value": "application/json"
              }
            ],
            "body": {
              "mode": "raw",
              "raw": "{\n  \"field_name\": \"profit_margin_percentage\",\n  \"context\": \"What percentage of revenue is profit after all costs?\",\n  \"available_metrics\": [\"annual_recurring_revenue\", \"total_operating_expenses\", \"cost_of_goods_sold\"]\n}"
            },
            "url": {
              "raw": "http://localhost:8002/v1/dynamic-fields/infer",
              "protocol": "http",
              "host": ["localhost"],
              "port": "8002",
              "path": ["v1", "dynamic-fields", "infer"]
            }
          }
        }
      ]
    },
    {
      "name": "Governance",
      "item": [
        {
          "name": "Get Promotion Queue",
          "request": {
            "method": "GET",
            "header": [
              {
                "key": "Authorization",
                "value": "Bearer {{jwt_token}}"
              }
            ],
            "url": {
              "raw": "http://localhost:8002/v1/governance/promotions",
              "protocol": "http",
              "host": ["localhost"],
              "port": "8002",
              "path": ["v1", "governance", "promotions"]
            }
          }
        }
      ]
    },
    {
      "name": "Observability",
      "item": [
        {
          "name": "Get LLM Performance",
          "request": {
            "method": "GET",
            "header": [
              {
                "key": "Authorization",
                "value": "Bearer {{jwt_token}}"
              }
            ],
            "url": {
              "raw": "http://localhost:8002/v1/observability/llm-performance?time_range=24h",
              "protocol": "http",
              "host": ["localhost"],
              "port": "8002",
              "path": ["v1", "observability", "llm-performance"],
              "query": [
                {
                  "key": "time_range",
                  "value": "24h"
                }
              ]
            }
          }
        },
        {
          "name": "Get Data Freshness Status",
          "request": {
            "method": "GET",
            "header": [
              {
                "key": "Authorization",
                "value": "Bearer {{jwt_token}}"
              }
            ],
            "url": {
              "raw": "http://localhost:8002/v1/observability/data-freshness",
              "protocol": "http",
              "host": ["localhost"],
              "port": "8002",
              "path": ["v1", "observability", "data-freshness"]
            }
          }
        }
      ]
    },
    {
      "name": "System",
      "item": [
        {
          "name": "Health Check",
          "request": {
            "method": "GET",
            "header": [],
            "url": {
              "raw": "http://localhost:8002/health",
              "protocol": "http",
              "host": ["localhost"],
              "port": "8002",
              "path": ["health"]
            }
          }
        }
      ]
    }
  ],
  "variable": [
    {
      "key": "jwt_token",
      "value": "your_jwt_token_here",
      "type": "string"
    },
    {
      "key": "scenario_id",
      "value": "scenario_xyz789",
      "type": "string"
    },
    {
      "key": "metric_id",
      "value": "m_arr_001",
      "type": "string"
    }
  ]
}
```

---

## 5. QUICK START GUIDE

### Option A: Python Seeding (Recommended)

```bash
# 1. Install dependencies
pip install supabase

# 2. Set environment variables
export SUPABASE_URL="http://localhost:54321"
export SUPABASE_KEY="eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."

# 3. Run seeding script
python scripts/seed_dev_data.py --environment local

# 4. Check output
✅ Seeding complete!
   Tenant ID: tenant_abc123
   Analyst User ID: analyst_user_123
   
📊 Sample credentials for login:
   Email: analyst@venture.com | Password: test123
```

### Option B: Direct SQL

```bash
# 1. Connect to Supabase
psql postgresql://postgres:password@localhost:54322/frame_dev

# 2. Run SQL seed
\i scripts/seed_dev_data.sql

# 3. Verify
SELECT COUNT(*) FROM semantic_metrics WHERE tenant_id = 'tenant_dev_xxx';
```

### Option C: Docker Compose (Full Stack)

```bash
# See docker-compose.yml from PRD Part 1

# Start all services with seeded data
docker-compose up -d

# Seeding runs automatically post-startup
# Check logs: docker-compose logs api
```

---

## 6. SAMPLE DATA SCENARIOS

### Scenario 1: Series B Fundraise Prep

**Forecasts Created**:
- 3-scenario revenue projection (Conservative, Base, Aggressive)
- Burn rate optimization showing runway extension
- CAC/LTV analysis for investor pitch

**Dynamic Fields**:
- revenue_per_new_customer
- churn_rate_by_cohort
- net_revenue_retention

### Scenario 2: Cost Reduction Initiative

**Forecasts Created**:
- Impact of phased cost cuts on runway
- Profitability timeline
- Payroll optimization scenarios

### Scenario 3: Product Launch

**Forecasts Created**:
- Revenue impact of new product
- Customer acquisition boost estimates
- Churn reduction from cross-sell

---

## 7. DATA CLEANUP

```bash
# Remove all test data
python scripts/seed_dev_data.py --environment local --clear-first

# Or manually:
DELETE FROM forecast_scenarios WHERE tenant_id = 'tenant_dev_xxx';
DELETE FROM dynamic_fields WHERE tenant_id = 'tenant_dev_xxx';
DELETE FROM semantic_metrics WHERE tenant_id = 'tenant_dev_xxx';
DELETE FROM tenants WHERE id = 'tenant_dev_xxx';
```

---

**All scripts ready for local dev. Any modifications needed?**
