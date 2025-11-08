# FRAME SDK Examples
## Python & JavaScript Client Libraries

**Version**: 1.0  
**Status**: Production-ready reference implementation  
**Python Version**: 3.9+  
**JavaScript Version**: ES2020+, TypeScript 5.0+

---

## TABLE OF CONTENTS

1. Python SDK - Installation & Setup
2. Python SDK - Core Usage Examples
3. Python SDK - Advanced Patterns
4. JavaScript/TypeScript SDK - Installation & Setup
5. JavaScript/TypeScript SDK - Core Usage Examples
6. JavaScript/TypeScript SDK - Advanced Patterns
7. Error Handling & Retry Logic
8. Async Patterns & Streaming
9. Testing Examples
10. SDK Generation & Publishing

---

## PART 1: PYTHON SDK

### 1.1 Installation & Setup

**File**: `frame-python-sdk/setup.py`

```python
from setuptools import setup, find_packages

setup(
    name="frame-forecasting",
    version="1.0.0",
    description="Python SDK for FRAME AI Forecasting Platform",
    author="FRAME Team",
    author_email="sdk@frame.dev",
    url="https://github.com/frame-ai/frame-python-sdk",
    packages=find_packages(),
    python_requires=">=3.9",
    install_requires=[
        "requests>=2.31.0",
        "pydantic>=2.0",
        "pydantic-settings>=2.0",
        "httpx>=0.25.0",  # Async HTTP
        "python-dotenv>=1.0",
        "typing-extensions>=4.8.0",
    ],
    extras_require={
        "dev": [
            "pytest>=7.4",
            "pytest-asyncio>=0.21",
            "pytest-cov>=4.1",
            "black>=23.0",
            "mypy>=1.5",
            "flake8>=6.0",
        ]
    }
)
```

**File**: `frame-python-sdk/frame/__init__.py`

```python
"""
FRAME Python SDK

Example:
    from frame import Client
    
    client = Client(
        api_key="sk_live_abc123xyz",
        base_url="https://api.frame.dev/v1"
    )
    
    # Create a forecast
    result = client.forecasts.create(
        scenario_name="Q4 Revenue",
        user_intent="Create 3 scenarios: conservative, base, aggressive",
        base_metric="annual_recurring_revenue"
    )
    
    print(f"Forecast ID: {result.scenario_id}")
    print(f"Mean ARR: ${result.simulation_results['mean']:,.0f}")
"""

from .client import Client
from .models import (
    ForecastScenario,
    SimulationResult,
    SemanticMetric,
    DynamicField,
    TransparencyReport,
)
from .exceptions import (
    FrameError,
    AuthenticationError,
    RateLimitError,
    ValidationError,
)

__version__ = "1.0.0"
__all__ = [
    "Client",
    "ForecastScenario",
    "SimulationResult",
    "SemanticMetric",
    "DynamicField",
    "TransparencyReport",
    "FrameError",
    "AuthenticationError",
    "RateLimitError",
    "ValidationError",
]
```

**File**: `frame-python-sdk/frame/config.py`

```python
"""Configuration management for FRAME SDK"""

import os
from typing import Optional
from pydantic_settings import BaseSettings


class FrameConfig(BaseSettings):
    """SDK configuration from environment variables or direct instantiation"""
    
    api_key: Optional[str] = None
    api_url: str = "https://api.frame.dev/v1"
    timeout: int = 30  # seconds
    max_retries: int = 3
    retry_backoff_factor: float = 2.0
    
    # For local development
    local_vllm_endpoint: Optional[str] = None
    claude_api_key: Optional[str] = None
    
    class Config:
        env_prefix = "FRAME_"
        env_file = ".env"
        case_sensitive = False


def load_config() -> FrameConfig:
    """Load configuration from environment"""
    return FrameConfig()
```

### 1.2 Core Client Implementation

**File**: `frame-python-sdk/frame/client.py`

```python
"""Main FRAME SDK client"""

import os
from typing import Optional, Dict, Any, List
from urllib.parse import urljoin

import requests
from requests.adapters import HTTPAdapter
from urllib3.util.retry import Retry

from .config import FrameConfig
from .models import (
    ForecastScenario,
    SimulationResult,
    SemanticMetric,
    DynamicField,
)
from .exceptions import handle_response_error
from .resources import (
    ForecastsResource,
    SemanticLayerResource,
    DynamicFieldsResource,
    GovernanceResource,
    ObservabilityResource,
)


class Client:
    """
    Main FRAME API client.
    
    Usage:
        client = Client(api_key="sk_live_abc123xyz")
        
        # Create forecast
        forecast = client.forecasts.create(
            scenario_name="Q4 Revenue",
            user_intent="Create 3 scenarios..."
        )
        
        # Get semantic metrics
        metrics = client.semantic_layer.list_metrics(domain="revenue")
        
        # Promote dynamic field
        client.governance.approve_promotion(promotion_id)
    """
    
    def __init__(
        self,
        api_key: Optional[str] = None,
        api_url: Optional[str] = None,
        timeout: int = 30,
        max_retries: int = 3,
        **kwargs
    ):
        """
        Initialize FRAME client.
        
        Args:
            api_key: API key (defaults to FRAME_API_KEY env var)
            api_url: Base API URL (defaults to production)
            timeout: Request timeout in seconds
            max_retries: Number of retries for rate limits
            **kwargs: Additional config overrides
        """
        # Load config from environment
        config = FrameConfig(**kwargs)
        
        # Override with explicit parameters
        if api_key:
            config.api_key = api_key
        if api_url:
            config.api_url = api_url
        if timeout:
            config.timeout = timeout
        if max_retries:
            config.max_retries = max_retries
        
        self.config = config
        self.api_key = config.api_key or os.getenv("FRAME_API_KEY")
        self.base_url = config.api_url
        
        if not self.api_key:
            raise ValueError(
                "API key required. Pass api_key parameter or set FRAME_API_KEY env var"
            )
        
        # Create HTTP session with retry logic
        self.session = self._create_session()
        
        # Initialize resources
        self.forecasts = ForecastsResource(self)
        self.semantic_layer = SemanticLayerResource(self)
        self.dynamic_fields = DynamicFieldsResource(self)
        self.governance = GovernanceResource(self)
        self.observability = ObservabilityResource(self)
    
    def _create_session(self) -> requests.Session:
        """Create HTTP session with exponential backoff retry strategy"""
        session = requests.Session()
        
        # Retry strategy: exponential backoff on rate limits + server errors
        retry_strategy = Retry(
            total=self.config.max_retries,
            status_forcelist=[429, 500, 502, 503, 504],
            allowed_methods=["HEAD", "GET", "OPTIONS", "POST", "PUT", "DELETE"],
            backoff_factor=self.config.retry_backoff_factor,
        )
        
        adapter = HTTPAdapter(max_retries=retry_strategy)
        session.mount("http://", adapter)
        session.mount("https://", adapter)
        
        # Set default headers
        session.headers.update({
            "Authorization": f"Bearer {self.api_key}",
            "Content-Type": "application/json",
            "User-Agent": f"frame-python-sdk/1.0.0",
        })
        
        return session
    
    def _request(
        self,
        method: str,
        endpoint: str,
        **kwargs
    ) -> Dict[str, Any]:
        """
        Make authenticated HTTP request to FRAME API.
        
        Args:
            method: HTTP method (GET, POST, PUT, DELETE)
            endpoint: API endpoint (relative to base URL)
            **kwargs: Additional request parameters
            
        Returns:
            Response JSON as dict
            
        Raises:
            FrameError: On API errors
        """
        url = urljoin(self.base_url, endpoint)
        
        # Set timeout if not provided
        kwargs.setdefault("timeout", self.config.timeout)
        
        response = self.session.request(method, url, **kwargs)
        
        # Handle errors
        if response.status_code >= 400:
            handle_response_error(response)
        
        # Return JSON (or empty dict for 204 No Content)
        if response.status_code == 204:
            return {}
        
        return response.json()
    
    def _stream_request(
        self,
        method: str,
        endpoint: str,
        **kwargs
    ):
        """
        Make streaming HTTP request to FRAME API (Server-Sent Events).
        
        Usage:
            for event in client._stream_request("POST", "/forecasts", json={...}):
                print(event)
        """
        url = urljoin(self.base_url, endpoint)
        kwargs.setdefault("timeout", self.config.timeout)
        kwargs["stream"] = True
        
        response = self.session.request(method, url, **kwargs)
        
        if response.status_code >= 400:
            handle_response_error(response)
        
        # Parse SSE stream
        for line in response.iter_lines():
            if line:
                line = line.decode("utf-8")
                if line.startswith("data: "):
                    yield line[6:]  # Strip "data: " prefix
    
    def close(self):
        """Close HTTP session"""
        self.session.close()
    
    def __enter__(self):
        return self
    
    def __exit__(self, *args):
        self.close()
```

### 1.3 Resources & Models

**File**: `frame-python-sdk/frame/resources/forecasts.py`

```python
"""Forecasts resource - create and manage forecasts"""

from typing import Dict, Any, Optional, List
from dataclasses import dataclass
import json

from ..models import ForecastScenario, SimulationResult


@dataclass
class ForecastsResource:
    """Resource for forecast operations"""
    
    client: Any
    
    def create(
        self,
        scenario_name: str,
        user_intent: str,
        base_metric: str,
        temporal_scope: Optional[str] = None,
        monte_carlo_iterations: int = 10000,
        save_scenario: bool = True,
        stream: bool = False,
        return_transparency: bool = True,
        **kwargs
    ) -> ForecastScenario:
        """
        Create a forecast from natural language intent.
        
        Args:
            scenario_name: Name for this forecast scenario
            user_intent: Natural language description of forecast (e.g., "Create 3 scenarios...")
            base_metric: Base metric to forecast (e.g., "annual_recurring_revenue")
            temporal_scope: Time period (e.g., "24 months", "2026")
            monte_carlo_iterations: Number of simulation iterations
            save_scenario: Whether to save forecast for later
            stream: Whether to stream results (SSE) or wait for completion
            return_transparency: Include transparency report in response
            **kwargs: Additional parameters
            
        Returns:
            ForecastScenario object with results
            
        Example:
            forecast = client.forecasts.create(
                scenario_name="Series B Revenue",
                user_intent="Create conservative, base, aggressive scenarios",
                base_metric="annual_recurring_revenue",
                monte_carlo_iterations=10000
            )
            
            print(f"Mean: ${forecast.simulation_results['mean']:,.0f}")
            print(f"95% CI: ${forecast.simulation_results['confidence_95_lower']:,.0f} - "
                  f"${forecast.simulation_results['confidence_95_upper']:,.0f}")
        """
        
        payload = {
            "scenario_name": scenario_name,
            "user_intent": user_intent,
            "base_metric": base_metric,
            "temporal_scope": temporal_scope,
            "monte_carlo_iterations": monte_carlo_iterations,
            "save_scenario": save_scenario,
        }
        
        params = {
            "stream": str(stream).lower(),
            "return_transparency": str(return_transparency).lower(),
        }
        
        if stream:
            # Stream results as they arrive (SSE)
            events = []
            for event_data in self.client._stream_request(
                "POST",
                "/forecasts",
                json=payload,
                params=params
            ):
                event = json.loads(event_data)
                events.append(event)
                # Yield intermediate progress if needed
                # Could emit status updates here
            
            # Last event contains final result
            return ForecastScenario(**events[-1])
        else:
            # Wait for completion
            response = self.client._request(
                "POST",
                "/forecasts",
                json=payload,
                params=params,
            )
            return ForecastScenario(**response)
    
    def list(
        self,
        limit: int = 20,
        offset: int = 0,
        base_metric: Optional[str] = None,
        status: Optional[str] = None,
        saved_only: bool = False,
    ) -> Dict[str, Any]:
        """
        List forecasts with pagination and filtering.
        
        Args:
            limit: Number of results per page
            offset: Pagination offset
            base_metric: Filter by base metric
            status: Filter by status (completed, failed, etc.)
            saved_only: Show only saved scenarios
            
        Returns:
            Dict with 'forecasts' list and 'pagination' info
        """
        params = {
            "limit": limit,
            "offset": offset,
            "saved_only": saved_only,
        }
        
        if base_metric:
            params["base_metric"] = base_metric
        if status:
            params["status"] = status
        
        response = self.client._request("GET", "/forecasts", params=params)
        return response
    
    def get(
        self,
        scenario_id: str,
        include_transparency: bool = True,
        include_all_iterations: bool = False,
    ) -> ForecastScenario:
        """
        Get forecast details.
        
        Args:
            scenario_id: Forecast ID
            include_transparency: Include transparency report
            include_all_iterations: Include all 10K Monte Carlo samples
            
        Returns:
            ForecastScenario object
        """
        params = {
            "include_transparency": include_transparency,
            "include_all_iterations": include_all_iterations,
        }
        
        response = self.client._request(
            "GET",
            f"/forecasts/{scenario_id}",
            params=params
        )
        return ForecastScenario(**response)
    
    def update(
        self,
        scenario_id: str,
        scenario_name: Optional[str] = None,
        assumptions: Optional[Dict[str, Any]] = None,
    ) -> Dict[str, Any]:
        """
        Update forecast (name, assumptions).
        
        Args:
            scenario_id: Forecast ID
            scenario_name: New name
            assumptions: Updated assumptions dict
            
        Returns:
            Update response
        """
        payload = {}
        if scenario_name:
            payload["scenario_name"] = scenario_name
        if assumptions:
            payload["assumptions"] = assumptions
        
        response = self.client._request(
            "PUT",
            f"/forecasts/{scenario_id}",
            json=payload
        )
        return response
    
    def delete(self, scenario_id: str) -> None:
        """Delete a forecast"""
        self.client._request("DELETE", f"/forecasts/{scenario_id}")
    
    def export(
        self,
        scenario_id: str,
        format: str = "pdf",
        include_narrative: bool = True,
        include_charts: bool = True,
    ) -> bytes:
        """
        Export forecast as PDF or CSV.
        
        Args:
            scenario_id: Forecast ID
            format: 'pdf' or 'csv'
            include_narrative: Include AI narrative
            include_charts: Include visualizations
            
        Returns:
            File contents as bytes
        """
        params = {
            "format": format,
            "include_narrative": include_narrative,
            "include_charts": include_charts,
        }
        
        response = self.client.session.get(
            f"{self.client.base_url}/forecasts/{scenario_id}/export",
            params=params,
            timeout=self.client.config.timeout,
        )
        
        if response.status_code >= 400:
            from ..exceptions import handle_response_error
            handle_response_error(response)
        
        return response.content
    
    def share(
        self,
        scenario_id: str,
        share_type: str = "link",
        recipients: Optional[List[str]] = None,
        access_level: str = "view",
        expires_in_days: int = 30,
    ) -> Dict[str, Any]:
        """
        Share forecast with others.
        
        Args:
            scenario_id: Forecast ID
            share_type: 'link', 'email', or 'both'
            recipients: Email addresses to share with
            access_level: 'view', 'comment', or 'edit'
            expires_in_days: Link expiration time
            
        Returns:
            Share info with share_link
        """
        payload = {
            "share_type": share_type,
            "access_level": access_level,
            "expires_in_days": expires_in_days,
        }
        
        if recipients:
            payload["recipients"] = recipients
        
        response = self.client._request(
            "POST",
            f"/forecasts/{scenario_id}/share",
            json=payload
        )
        return response
```

**File**: `frame-python-sdk/frame/models.py`

```python
"""Data models for FRAME SDK"""

from typing import Dict, Any, List, Optional
from dataclasses import dataclass, asdict
from datetime import datetime
import json


@dataclass
class SimulationResult:
    """Monte Carlo simulation result"""
    
    mean: float
    median: float
    std_dev: float
    percentile_5: float
    percentile_25: float
    percentile_75: float
    percentile_95: float
    confidence_95_lower: float
    confidence_95_upper: float
    min_value: float
    max_value: float
    num_iterations: int
    execution_time_ms: int
    
    def to_dict(self) -> Dict[str, Any]:
        return asdict(self)


@dataclass
class TransparencyReport:
    """Forecast transparency and lineage"""
    
    semantic_layer_used: List[Dict[str, Any]]
    dynamic_fields_used: List[Dict[str, Any]]
    data_freshness_assessment: Dict[str, Any]
    assumptions_summary: Dict[str, Any]
    fields_promoted: Optional[List[Dict[str, Any]]] = None


@dataclass
class ForecastScenario:
    """Complete forecast scenario with results"""
    
    id: str
    scenario_name: str
    base_metric: str
    user_intent: str
    calculation_status: str
    created_at: str
    execution_time: Dict[str, int]
    
    # Results
    simulation_results: Dict[str, Dict[str, float]]
    
    # Optional
    transparency: Optional[TransparencyReport] = None
    intent_extracted: Optional[Dict[str, Any]] = None
    fields_status: Optional[Dict[str, Any]] = None
    
    def get_mean(self, scenario_name: str = "base_case") -> float:
        """Get mean result for specific scenario"""
        return self.simulation_results[scenario_name]["mean"]
    
    def get_confidence_interval(self, scenario_name: str = "base_case"):
        """Get 95% confidence interval"""
        result = self.simulation_results[scenario_name]
        return (result["confidence_95_lower"], result["confidence_95_upper"])
    
    def to_dict(self) -> Dict[str, Any]:
        return asdict(self)


@dataclass
class SemanticMetric:
    """Semantic layer metric definition"""
    
    id: str
    name: str
    description: str
    domain: str
    sql_expression: str
    validation_status: str
    accuracy_backtest_mape: float
    confidence_score: float
    version: int
    created_at: str
    promoted_at: Optional[str] = None
    source_tables: Optional[List[Dict[str, Any]]] = None


@dataclass
class DynamicField:
    """Dynamic field (inferred, pending promotion)"""
    
    id: str
    field_name: str
    sql_expression: str
    validation_score: float
    status: str
    created_at: str
    promotion_status: Optional[str] = None
    promotion_submitted_at: Optional[str] = None
    validation_warnings: Optional[List[str]] = None
```

**File**: `frame-python-sdk/frame/exceptions.py`

```python
"""Exception handling for FRAME SDK"""

import json
from typing import Dict, Any
import requests


class FrameError(Exception):
    """Base exception for FRAME SDK"""
    
    def __init__(self, message: str, status_code: int = None, response_body: Dict[str, Any] = None):
        self.message = message
        self.status_code = status_code
        self.response_body = response_body
        super().__init__(self.message)
    
    def __str__(self):
        if self.status_code:
            return f"[{self.status_code}] {self.message}"
        return self.message


class AuthenticationError(FrameError):
    """Authentication failed (401, 403)"""
    pass


class ValidationError(FrameError):
    """Request validation failed (400)"""
    pass


class RateLimitError(FrameError):
    """Rate limit exceeded (429)"""
    
    def __init__(self, message: str, retry_after: int = None, **kwargs):
        super().__init__(message, **kwargs)
        self.retry_after = retry_after


class ServerError(FrameError):
    """Server error (5xx)"""
    pass


def handle_response_error(response: requests.Response) -> None:
    """Parse response and raise appropriate exception"""
    
    try:
        body = response.json()
    except:
        body = {"error": response.text}
    
    error_code = body.get("error", "unknown_error")
    message = body.get("message", "An error occurred")
    
    if response.status_code == 401:
        raise AuthenticationError(message, response.status_code, body)
    elif response.status_code == 403:
        raise AuthenticationError(f"Forbidden: {message}", response.status_code, body)
    elif response.status_code == 400:
        raise ValidationError(message, response.status_code, body)
    elif response.status_code == 429:
        retry_after = int(response.headers.get("Retry-After", 60))
        raise RateLimitError(message, retry_after, response.status_code, body)
    elif response.status_code >= 500:
        raise ServerError(message, response.status_code, body)
    else:
        raise FrameError(message, response.status_code, body)
```

### 1.4 Python Usage Examples

**File**: `examples/01_basic_forecast.py`

```python
"""Basic forecast creation"""

from frame import Client
import os


def main():
    # Initialize client (uses FRAME_API_KEY env var)
    client = Client()
    
    # Create a simple forecast
    forecast = client.forecasts.create(
        scenario_name="Q4 Revenue Forecast",
        user_intent="Create a revenue forecast with 50 new customers/month",
        base_metric="annual_recurring_revenue",
        save_scenario=True,
    )
    
    # Display results
    print(f"✅ Forecast created: {forecast.scenario_name}")
    print(f"   ID: {forecast.id}")
    print()
    
    # Get mean result
    mean_arr = forecast.get_mean("base_case")
    lower, upper = forecast.get_confidence_interval("base_case")
    
    print(f"📊 Results:")
    print(f"   Mean ARR: ${mean_arr:,.0f}")
    print(f"   95% CI: ${lower:,.0f} - ${upper:,.0f}")
    print(f"   Execution time: {forecast.execution_time['total_ms']}ms")
    print()
    
    # Save for later
    print(f"💾 Forecast saved (ID: {forecast.id})")


if __name__ == "__main__":
    main()
```

**File**: `examples/02_multi_scenario.py`

```python
"""Multi-scenario comparison"""

from frame import Client


def main():
    client = Client()
    
    # Create 3-scenario forecast
    forecast = client.forecasts.create(
        scenario_name="Series B Planning",
        user_intent="""
        Create 3 scenarios for Series B planning:
        - Conservative: No growth, 3% churn
        - Base Case: 50 new customers/month, 2% churn
        - Aggressive: 100 new customers/month, 1% churn
        """,
        base_metric="annual_recurring_revenue",
    )
    
    # Compare scenarios
    scenarios = ["conservative", "base_case", "aggressive"]
    
    print("📊 Scenario Comparison:")
    print()
    print(f"{'Scenario':<15} {'Mean':<15} {'5th %ile':<15} {'95th %ile':<15}")
    print("-" * 60)
    
    for scenario in scenarios:
        result = forecast.simulation_results[scenario]
        print(
            f"{scenario:<15} "
            f"${result['mean']:>12,.0f}  "
            f"${result['percentile_5']:>12,.0f}  "
            f"${result['percentile_95']:>12,.0f}  "
        )
    
    print()
    
    # Calculate spread
    conservative_mean = forecast.get_mean("conservative")
    aggressive_mean = forecast.get_mean("aggressive")
    upside = ((aggressive_mean - conservative_mean) / conservative_mean) * 100
    
    print(f"📈 Upside potential: {upside:.1f}%")


if __name__ == "__main__":
    main()
```

**File**: `examples/03_semantic_layer.py`

```python
"""Interact with semantic layer"""

from frame import Client


def main():
    client = Client()
    
    # List all semantic metrics
    metrics_response = client.semantic_layer.list_metrics(domain="revenue")
    
    print("📋 Available Revenue Metrics:")
    print()
    
    for metric in metrics_response["metrics"]:
        print(f"  • {metric['name']}")
        print(f"    Description: {metric['description']}")
        print(f"    Accuracy (MAPE): {metric['accuracy_backtest_mape']:.1%}")
        print()
    
    # Get specific metric details
    metric_id = metrics_response["metrics"][0]["id"]
    metric_detail = client.semantic_layer.get_metric(metric_id)
    
    print(f"📊 Metric Details: {metric_detail.name}")
    print(f"   SQL: {metric_detail.sql_expression}")
    print(f"   Domain: {metric_detail.domain}")
    print(f"   Version: {metric_detail.version}")
    print(f"   Confidence: {metric_detail.confidence_score:.0%}")


if __name__ == "__main__":
    main()
```

**File**: `examples/04_governance_workflow.py`

```python
"""Promote dynamic field through governance workflow"""

from frame import Client


def main():
    client = Client()
    
    # 1. Infer a dynamic field
    print("1️⃣  Inferring dynamic field...")
    
    field = client.dynamic_fields.infer(
        field_name="profit_margin_percentage",
        context="What percentage of revenue is profit?",
        available_metrics=["annual_recurring_revenue", "total_operating_expenses"]
    )
    
    print(f"   Inferred: {field['inferred_expression']}")
    print(f"   Validation score: {field['validation']['score']:.0%}")
    print()
    
    # 2. Create dynamic field
    print("2️⃣  Creating dynamic field...")
    
    dynamic = client.dynamic_fields.create(
        field_name=field['field_name'],
        sql_expression=field['inferred_expression'],
        validation_score=field['validation']['score']
    )
    
    print(f"   Created: {dynamic['dynamic_field_id']}")
    print()
    
    # 3. Submit for promotion
    print("3️⃣  Submitting for promotion...")
    
    promotion = client.dynamic_fields.promote(
        dynamic_field_id=dynamic['dynamic_field_id'],
        reason_for_promotion="Used in multiple forecasts; validated against Q3 actuals"
    )
    
    print(f"   Status: {promotion['promotion_status']}")
    print(f"   Submitted at: {promotion['promoted_at']}")
    print()
    
    # 4. Data team approves (simulated)
    print("4️⃣  Governance team review...")
    print("   ⏳ Waiting for approval...")
    print()
    
    # 5. Check promotion queue
    queue = client.governance.get_promotion_queue()
    
    for promo in queue["pending_promotions"]:
        if promo["dynamic_field_id"] == dynamic['dynamic_field_id']:
            print(f"5️⃣  ✅ Field in promotion queue!")
            print(f"   Submitted by: {promo['submitted_by']}")
            print(f"   Validation score: {promo['validation_score']:.0%}")


if __name__ == "__main__":
    main()
```

**File**: `examples/05_observability.py`

```python
"""Monitor platform observability"""

from frame import Client


def main():
    client = Client()
    
    # Get LLM performance metrics
    perf = client.observability.get_llm_performance(time_range="24h")
    
    print("📊 LLM Performance (Last 24 Hours):")
    print()
    print(f"Total LLM calls: {perf['summary']['total_llm_calls']}")
    print(f"Success rate: {perf['summary']['success_rate']:.1%}")
    print(f"Avg latency: {perf['summary']['average_latency_ms']}ms")
    print()
    
    # By provider
    print("By Provider:")
    for provider, stats in perf["by_provider"].items():
        print(f"  {provider}:")
        print(f"    Calls: {stats['calls']}")
        print(f"    Success rate: {stats['success_rate']:.1%}")
        print(f"    Cost: ${stats['cost_usd']:.2f}")
    print()
    
    # Data freshness
    freshness = client.observability.get_data_freshness()
    
    print("🔄 Data Freshness Status:")
    for table_status in freshness["data_freshness"]:
        status_emoji = "✅" if table_status["status"] == "fresh" else "⚠️"
        print(f"  {status_emoji} {table_status['table_name']}: {table_status['age_hours']}h old")
    
    print(f"\nOverall freshness score: {freshness['overall_freshness_score']:.0%}")


if __name__ == "__main__":
    main()
```

---

## PART 2: JAVASCRIPT/TYPESCRIPT SDK

### 2.1 Installation & Setup

**File**: `frame-js-sdk/package.json`

```json
{
  "name": "@frame-ai/forecasting",
  "version": "1.0.0",
  "description": "JavaScript/TypeScript SDK for FRAME AI Forecasting Platform",
  "main": "dist/index.js",
  "types": "dist/index.d.ts",
  "exports": {
    ".": {
      "import": "./dist/index.mjs",
      "require": "./dist/index.js",
      "types": "./dist/index.d.ts"
    }
  },
  "scripts": {
    "build": "tsc && esbuild dist/index.js --bundle --format=esm --outfile=dist/index.mjs",
    "dev": "tsc --watch",
    "test": "jest",
    "lint": "eslint src --ext .ts",
    "format": "prettier --write src"
  },
  "dependencies": {
    "axios": "^1.6.0",
    "zod": "^3.22.0"
  },
  "devDependencies": {
    "@types/node": "^20.0.0",
    "typescript": "^5.2.0",
    "esbuild": "^0.19.0",
    "jest": "^29.7.0",
    "ts-jest": "^29.1.0",
    "eslint": "^8.50.0",
    "@typescript-eslint/eslint-plugin": "^6.0.0",
    "prettier": "^3.0.0"
  },
  "keywords": [
    "frame",
    "forecasting",
    "ai",
    "scenario-planning",
    "monte-carlo"
  ],
  "author": "FRAME Team",
  "license": "MIT",
  "repository": {
    "type": "git",
    "url": "https://github.com/frame-ai/frame-js-sdk.git"
  }
}
```

### 2.2 Core Client Implementation

**File**: `frame-js-sdk/src/client.ts`

```typescript
/**
 * FRAME TypeScript/JavaScript SDK
 * 
 * Example:
 * ```typescript
 * import { FrameClient } from '@frame-ai/forecasting';
 * 
 * const client = new FrameClient({
 *   apiKey: 'sk_live_abc123xyz',
 * });
 * 
 * const forecast = await client.forecasts.create({
 *   scenarioName: 'Q4 Revenue',
 *   userIntent: 'Create 3 scenarios...',
 *   baseMetric: 'annual_recurring_revenue',
 * });
 * 
 * console.log(`Mean ARR: $${forecast.simulationResults.base_case.mean}`);
 * ```
 */

import axios, { AxiosInstance, AxiosError } from 'axios';
import { z } from 'zod';

import { ForecastsResource } from './resources/forecasts';
import { SemanticLayerResource } from './resources/semanticLayer';
import { DynamicFieldsResource } from './resources/dynamicFields';
import { GovernanceResource } from './resources/governance';
import { ObservabilityResource } from './resources/observability';
import { 
  FrameError, 
  AuthenticationError, 
  ValidationError, 
  RateLimitError,
  handleAxiosError 
} from './exceptions';


/**
 * Configuration for FrameClient
 */
export interface FrameClientConfig {
  apiKey?: string;
  apiUrl?: string;
  timeout?: number;
  maxRetries?: number;
}


/**
 * Main FRAME API client
 */
export class FrameClient {
  private axiosInstance: AxiosInstance;
  private config: Required<FrameClientConfig>;
  
  // Resources
  public forecasts: ForecastsResource;
  public semanticLayer: SemanticLayerResource;
  public dynamicFields: DynamicFieldsResource;
  public governance: GovernanceResource;
  public observability: ObservabilityResource;
  
  constructor(config?: FrameClientConfig) {
    const apiKey = config?.apiKey || process.env.FRAME_API_KEY;
    
    if (!apiKey) {
      throw new Error(
        'API key required. Pass apiKey config or set FRAME_API_KEY environment variable'
      );
    }
    
    this.config = {
      apiKey,
      apiUrl: config?.apiUrl || 'https://api.frame.dev/v1',
      timeout: config?.timeout || 30000,
      maxRetries: config?.maxRetries || 3,
    };
    
    // Create axios instance with default config
    this.axiosInstance = axios.create({
      baseURL: this.config.apiUrl,
      timeout: this.config.timeout,
      headers: {
        'Authorization': `Bearer ${this.config.apiKey}`,
        'Content-Type': 'application/json',
        'User-Agent': 'frame-js-sdk/1.0.0',
      },
    });
    
    // Add retry interceptor
    this.setupRetryInterceptor();
    
    // Initialize resources
    this.forecasts = new ForecastsResource(this);
    this.semanticLayer = new SemanticLayerResource(this);
    this.dynamicFields = new DynamicFieldsResource(this);
    this.governance = new GovernanceResource(this);
    this.observability = new ObservabilityResource(this);
  }
  
  /**
   * Setup retry logic for rate limits and server errors
   */
  private setupRetryInterceptor() {
    this.axiosInstance.interceptors.response.use(
      response => response,
      async (error: AxiosError) => {
        const config = error.config;
        
        // Check if we should retry
        const retryCount = (config as any).retryCount || 0;
        const shouldRetry = 
          retryCount < this.config.maxRetries &&
          (error.response?.status === 429 || 
           error.response?.status === 503 ||
           error.response?.status === 504);
        
        if (shouldRetry) {
          (config as any).retryCount = retryCount + 1;
          
          // Exponential backoff
          const delay = Math.pow(2, retryCount) * 1000;
          await new Promise(resolve => setTimeout(resolve, delay));
          
          return this.axiosInstance(config);
        }
        
        // Re-throw with proper error handling
        throw handleAxiosError(error);
      }
    );
  }
  
  /**
   * Make a GET request
   */
  public async get<T>(endpoint: string, params?: Record<string, any>): Promise<T> {
    try {
      const response = await this.axiosInstance.get<T>(endpoint, { params });
      return response.data;
    } catch (error) {
      if (error instanceof FrameError) throw error;
      throw handleAxiosError(error as AxiosError);
    }
  }
  
  /**
   * Make a POST request
   */
  public async post<T>(
    endpoint: string,
    data?: Record<string, any>,
    params?: Record<string, any>
  ): Promise<T> {
    try {
      const response = await this.axiosInstance.post<T>(endpoint, data, { params });
      return response.data;
    } catch (error) {
      if (error instanceof FrameError) throw error;
      throw handleAxiosError(error as AxiosError);
    }
  }
  
  /**
   * Make a PUT request
   */
  public async put<T>(
    endpoint: string,
    data?: Record<string, any>
  ): Promise<T> {
    try {
      const response = await this.axiosInstance.put<T>(endpoint, data);
      return response.data;
    } catch (error) {
      if (error instanceof FrameError) throw error;
      throw handleAxiosError(error as AxiosError);
    }
  }
  
  /**
   * Make a DELETE request
   */
  public async delete<T>(endpoint: string): Promise<T> {
    try {
      const response = await this.axiosInstance.delete<T>(endpoint);
      return response.data;
    } catch (error) {
      if (error instanceof FrameError) throw error;
      throw handleAxiosError(error as AxiosError);
    }
  }
  
  /**
   * Stream SSE response
   */
  public async *stream(
    method: 'GET' | 'POST',
    endpoint: string,
    data?: Record<string, any>
  ): AsyncGenerator<any> {
    const response = await this.axiosInstance({
      method,
      url: endpoint,
      data,
      responseType: 'stream',
    });
    
    const { data: stream } = response;
    
    // Parse Server-Sent Events
    let buffer = '';
    
    return new Promise((resolve, reject) => {
      stream.on('data', (chunk: Buffer) => {
        buffer += chunk.toString();
        
        const lines = buffer.split('\n');
        buffer = lines.pop() || '';
        
        for (const line of lines) {
          if (line.startsWith('data: ')) {
            try {
              const event = JSON.parse(line.substring(6));
              yield event;
            } catch (e) {
              // Ignore parse errors for incomplete JSON
            }
          }
        }
      });
      
      stream.on('end', () => resolve(undefined));
      stream.on('error', (error: Error) => reject(error));
    });
  }
}
```

### 2.3 Resources Implementation

**File**: `frame-js-sdk/src/resources/forecasts.ts`

```typescript
/**
 * Forecasts resource - create and manage forecasts
 */

import { FrameClient } from '../client';
import { ForecastScenarioSchema, SimulationResultSchema } from '../models';
import { z } from 'zod';


export interface CreateForecastOptions {
  scenarioName: string;
  userIntent: string;
  baseMetric: string;
  temporalScope?: string;
  monteCarloIterations?: number;
  saveScenario?: boolean;
  stream?: boolean;
  returnTransparency?: boolean;
}


export interface ListForecastsOptions {
  limit?: number;
  offset?: number;
  baseMetric?: string;
  status?: string;
  savedOnly?: boolean;
}


export class ForecastsResource {
  constructor(private client: FrameClient) {}
  
  /**
   * Create a forecast from natural language intent
   * 
   * @example
   * ```typescript
   * const forecast = await client.forecasts.create({
   *   scenarioName: 'Series B Revenue',
   *   userIntent: 'Create 3 scenarios: conservative, base, aggressive',
   *   baseMetric: 'annual_recurring_revenue'
   * });
   * 
   * console.log(`Mean: $${forecast.simulationResults.base_case.mean}`);
   * ```
   */
  async create(options: CreateForecastOptions) {
    const payload = {
      scenario_name: options.scenarioName,
      user_intent: options.userIntent,
      base_metric: options.baseMetric,
      temporal_scope: options.temporalScope,
      monte_carlo_iterations: options.monteCarloIterations || 10000,
      save_scenario: options.saveScenario !== false,
    };
    
    const params = {
      stream: options.stream || false,
      return_transparency: options.returnTransparency !== false,
    };
    
    if (options.stream) {
      // Stream results as they arrive (Server-Sent Events)
      const events: any[] = [];
      
      for await (const event of this.client.stream('POST', '/forecasts', payload)) {
        events.push(event);
      }
      
      // Last event contains final result
      return ForecastScenarioSchema.parse(events[events.length - 1]);
    } else {
      // Wait for completion
      const response = await this.client.post('/forecasts', payload, params);
      return ForecastScenarioSchema.parse(response);
    }
  }
  
  /**
   * List forecasts with pagination and filtering
   */
  async list(options?: ListForecastsOptions) {
    const params = {
      limit: options?.limit || 20,
      offset: options?.offset || 0,
      saved_only: options?.savedOnly || false,
      ...(options?.baseMetric && { base_metric: options.baseMetric }),
      ...(options?.status && { status: options.status }),
    };
    
    return this.client.get('/forecasts', params);
  }
  
  /**
   * Get forecast details
   */
  async get(
    scenarioId: string,
    options?: {
      includeTransparency?: boolean;
      includeAllIterations?: boolean;
    }
  ) {
    const params = {
      include_transparency: options?.includeTransparency !== false,
      include_all_iterations: options?.includeAllIterations || false,
    };
    
    const response = await this.client.get(`/forecasts/${scenarioId}`, params);
    return ForecastScenarioSchema.parse(response);
  }
  
  /**
   * Update forecast
   */
  async update(
    scenarioId: string,
    options?: {
      scenarioName?: string;
      assumptions?: Record<string, any>;
    }
  ) {
    const payload: Record<string, any> = {};
    if (options?.scenarioName) payload.scenario_name = options.scenarioName;
    if (options?.assumptions) payload.assumptions = options.assumptions;
    
    return this.client.put(`/forecasts/${scenarioId}`, payload);
  }
  
  /**
   * Delete a forecast
   */
  async delete(scenarioId: string): Promise<void> {
    await this.client.delete(`/forecasts/${scenarioId}`);
  }
  
  /**
   * Export forecast as PDF or CSV
   */
  async export(
    scenarioId: string,
    options?: {
      format?: 'pdf' | 'csv';
      includeNarrative?: boolean;
      includeCharts?: boolean;
    }
  ): Promise<Blob> {
    const params = {
      format: options?.format || 'pdf',
      include_narrative: options?.includeNarrative !== false,
      include_charts: options?.includeCharts !== false,
    };
    
    const response = await this.client.axiosInstance.get(
      `/forecasts/${scenarioId}/export`,
      { params, responseType: 'blob' }
    );
    
    return response.data;
  }
  
  /**
   * Share forecast with others
   */
  async share(
    scenarioId: string,
    options: {
      shareType?: 'link' | 'email' | 'both';
      recipients?: string[];
      accessLevel?: 'view' | 'comment' | 'edit';
      expiresInDays?: number;
    }
  ) {
    const payload = {
      share_type: options.shareType || 'link',
      access_level: options.accessLevel || 'view',
      expires_in_days: options.expiresInDays || 30,
      ...(options.recipients && { recipients: options.recipients }),
    };
    
    return this.client.post(`/forecasts/${scenarioId}/share`, payload);
  }
}
```

### 2.4 Models & Validation

**File**: `frame-js-sdk/src/models.ts`

```typescript
/**
 * Zod schemas for FRAME API models
 */

import { z } from 'zod';


export const SimulationResultSchema = z.object({
  mean: z.number(),
  median: z.number(),
  std_dev: z.number(),
  percentile_5: z.number(),
  percentile_25: z.number(),
  percentile_75: z.number(),
  percentile_95: z.number(),
  confidence_95_lower: z.number(),
  confidence_95_upper: z.number(),
  min_value: z.number(),
  max_value: z.number(),
  num_iterations: z.number(),
  execution_time_ms: z.number(),
});

export type SimulationResult = z.infer<typeof SimulationResultSchema>;


export const ForecastScenarioSchema = z.object({
  id: z.string(),
  scenario_name: z.string(),
  base_metric: z.string(),
  user_intent: z.string(),
  calculation_status: z.string(),
  created_at: z.string(),
  execution_time: z.record(z.number()),
  simulation_results: z.record(SimulationResultSchema),
  transparency: z.optional(z.any()),
  intent_extracted: z.optional(z.any()),
  fields_status: z.optional(z.any()),
});

export type ForecastScenario = z.infer<typeof ForecastScenarioSchema>;


export const SemanticMetricSchema = z.object({
  id: z.string(),
  name: z.string(),
  description: z.string(),
  domain: z.string(),
  sql_expression: z.string(),
  validation_status: z.string(),
  accuracy_backtest_mape: z.number(),
  confidence_score: z.number(),
  version: z.number(),
  created_at: z.string(),
  promoted_at: z.optional(z.string()),
  source_tables: z.optional(z.array(z.any())),
});

export type SemanticMetric = z.infer<typeof SemanticMetricSchema>;
```

### 2.5 Exception Handling

**File**: `frame-js-sdk/src/exceptions.ts`

```typescript
/**
 * Exception handling for FRAME SDK
 */

import { AxiosError } from 'axios';


export class FrameError extends Error {
  constructor(
    public message: string,
    public statusCode?: number,
    public responseBody?: Record<string, any>
  ) {
    super(message);
    this.name = 'FrameError';
  }
}


export class AuthenticationError extends FrameError {
  name = 'AuthenticationError';
}


export class ValidationError extends FrameError {
  name = 'ValidationError';
}


export class RateLimitError extends FrameError {
  name = 'RateLimitError';
  
  constructor(
    message: string,
    public retryAfter: number = 60,
    statusCode?: number,
    responseBody?: Record<string, any>
  ) {
    super(message, statusCode, responseBody);
  }
}


export class ServerError extends FrameError {
  name = 'ServerError';
}


export function handleAxiosError(error: AxiosError): FrameError {
  const status = error.response?.status;
  const body = error.response?.data as Record<string, any> || {};
  const message = body.message || error.message || 'Unknown error';
  
  switch (status) {
    case 401:
    case 403:
      return new AuthenticationError(message, status, body);
    
    case 400:
      return new ValidationError(message, status, body);
    
    case 429:
      const retryAfter = parseInt(
        error.response?.headers['retry-after'] || '60'
      );
      return new RateLimitError(message, retryAfter, status, body);
    
    case 500:
    case 502:
    case 503:
    case 504:
      return new ServerError(message, status, body);
    
    default:
      return new FrameError(message, status, body);
  }
}
```

### 2.6 JavaScript Usage Examples

**File**: `examples/01_basic_forecast.ts`

```typescript
/**
 * Basic forecast creation with TypeScript
 */

import { FrameClient } from '@frame-ai/forecasting';


async function main() {
  // Initialize client
  const client = new FrameClient({
    apiKey: process.env.FRAME_API_KEY,
  });
  
  try {
    // Create forecast
    const forecast = await client.forecasts.create({
      scenarioName: 'Q4 Revenue Forecast',
      userIntent: 'Create a revenue forecast with 50 new customers/month',
      baseMetric: 'annual_recurring_revenue',
      saveScenario: true,
    });
    
    console.log(`✅ Forecast created: ${forecast.scenario_name}`);
    console.log(`   ID: ${forecast.id}`);
    console.log();
    
    // Display results
    const baseResult = forecast.simulation_results.base_case;
    console.log('📊 Results:');
    console.log(`   Mean ARR: $${baseResult.mean.toLocaleString()}`);
    console.log(
      `   95% CI: $${baseResult.confidence_95_lower.toLocaleString()} - ` +
      `$${baseResult.confidence_95_upper.toLocaleString()}`
    );
    console.log(`   Execution time: ${forecast.execution_time.total_ms}ms`);
    
  } catch (error) {
    console.error('Error creating forecast:', error);
    process.exit(1);
  }
}

main();
```

**File**: `examples/02_multi_scenario.ts`

```typescript
/**
 * Multi-scenario comparison
 */

import { FrameClient } from '@frame-ai/forecasting';


async function main() {
  const client = new FrameClient();
  
  // Create 3-scenario forecast
  const forecast = await client.forecasts.create({
    scenarioName: 'Series B Planning',
    userIntent: `
      Create 3 scenarios for Series B planning:
      - Conservative: No growth, 3% churn
      - Base Case: 50 new customers/month, 2% churn
      - Aggressive: 100 new customers/month, 1% churn
    `,
    baseMetric: 'annual_recurring_revenue',
  });
  
  // Compare scenarios
  console.log('📊 Scenario Comparison:\n');
  console.log(
    `${'Scenario':<15} ${'Mean':<15} ${'5th %ile':<15} ${'95th %ile':<15}`
  );
  console.log('-'.repeat(60));
  
  const scenarios = ['conservative', 'base_case', 'aggressive'] as const;
  
  for (const scenario of scenarios) {
    const result = forecast.simulation_results[scenario];
    console.log(
      `${scenario:<15} ` +
      `$${result.mean.toLocaleString():<14} ` +
      `$${result.percentile_5.toLocaleString():<14} ` +
      `$${result.percentile_95.toLocaleString():<14}`
    );
  }
  
  // Calculate spread
  const conservative = forecast.simulation_results.conservative.mean;
  const aggressive = forecast.simulation_results.aggressive.mean;
  const upside = ((aggressive - conservative) / conservative) * 100;
  
  console.log(`\n📈 Upside potential: ${upside.toFixed(1)}%`);
}

main().catch(console.error);
```

**File**: `examples/03_streaming_forecast.ts`

```typescript
/**
 * Stream forecast results as they arrive
 */

import { FrameClient } from '@frame-ai/forecasting';


async function main() {
  const client = new FrameClient();
  
  console.log('Creating forecast with streaming...\n');
  
  // Create forecast with streaming
  const forecast = await client.forecasts.create({
    scenarioName: 'Real-time Forecast',
    userIntent: 'Create revenue forecast',
    baseMetric: 'annual_recurring_revenue',
    stream: true,  // Enable streaming
  });
  
  console.log('✅ Forecast complete!');
  console.log(`Mean: $${forecast.simulation_results.base_case.mean.toLocaleString()}`);
}

main().catch(console.error);
```

**File**: `examples/04_error_handling.ts`

```typescript
/**
 * Error handling examples
 */

import { 
  FrameClient, 
  ValidationError, 
  RateLimitError,
  AuthenticationError 
} from '@frame-ai/forecasting';


async function main() {
  const client = new FrameClient();
  
  try {
    // Create forecast with invalid parameters
    const forecast = await client.forecasts.create({
      scenarioName: '',  // Invalid: empty name
      userIntent: 'test',
      baseMetric: 'unknown_metric',  // Invalid: metric doesn't exist
    });
  } catch (error) {
    if (error instanceof ValidationError) {
      console.error('❌ Validation error:', error.message);
      console.error('Details:', error.responseBody);
    } else if (error instanceof RateLimitError) {
      console.error('⏳ Rate limited. Retry after:', error.retryAfter, 'seconds');
    } else if (error instanceof AuthenticationError) {
      console.error('🔐 Authentication failed:', error.message);
    } else {
      console.error('Unknown error:', error);
    }
  }
}

main();
```

**File**: `examples/05_react_hook.tsx`

```typescript
/**
 * React hook for FRAME forecasts
 */

import { useState, useCallback, useEffect } from 'react';
import { FrameClient, ForecastScenario } from '@frame-ai/forecasting';


interface UseForecastOptions {
  apiKey?: string;
}


export function useForecast(options?: UseForecastOptions) {
  const [client] = useState(() => new FrameClient({
    apiKey: options?.apiKey,
  }));
  
  const [forecast, setForecast] = useState<ForecastScenario | null>(null);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<Error | null>(null);
  
  const create = useCallback(async (
    scenarioName: string,
    userIntent: string,
    baseMetric: string
  ) => {
    setLoading(true);
    setError(null);
    
    try {
      const result = await client.forecasts.create({
        scenarioName,
        userIntent,
        baseMetric,
      });
      setForecast(result);
      return result;
    } catch (err) {
      setError(err as Error);
      throw err;
    } finally {
      setLoading(false);
    }
  }, [client]);
  
  return { forecast, loading, error, create };
}


// Usage in a React component
export function ForecastForm() {
  const { forecast, loading, create } = useForecast();
  
  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    
    await create(
      'Q4 Revenue',
      'Create 3-scenario revenue forecast',
      'annual_recurring_revenue'
    );
  };
  
  return (
    <form onSubmit={handleSubmit}>
      <button type="submit" disabled={loading}>
        {loading ? 'Creating...' : 'Create Forecast'}
      </button>
      
      {forecast && (
        <div>
          <p>Mean: ${forecast.simulation_results.base_case.mean.toLocaleString()}</p>
        </div>
      )}
    </form>
  );
}
```

---

## 3. ERROR HANDLING & RETRY LOGIC

**Shared Retry Strategy**:

```python
# Python
import time
from frame.exceptions import RateLimitError

def retry_with_backoff(func, max_retries=3):
    """Retry with exponential backoff"""
    for attempt in range(max_retries):
        try:
            return func()
        except RateLimitError as e:
            if attempt == max_retries - 1:
                raise
            wait_time = (2 ** attempt) + (random.random() * 0.1)
            print(f"Rate limited. Retrying in {wait_time:.1f}s...")
            time.sleep(wait_time)
```

```typescript
// TypeScript
async function retryWithBackoff<T>(
  fn: () => Promise<T>,
  maxRetries = 3
): Promise<T> {
  for (let attempt = 0; attempt < maxRetries; attempt++) {
    try {
      return await fn();
    } catch (error) {
      if (attempt === maxRetries - 1) throw error;
      
      const wait = Math.pow(2, attempt) + Math.random() * 0.1;
      console.log(`Rate limited. Retrying in ${wait.toFixed(1)}s...`);
      await new Promise(r => setTimeout(r, wait * 1000));
    }
  }
  throw new Error('Max retries exceeded');
}
```

---

## 4. ASYNC PATTERNS & STREAMING

**Python Async**:

```python
import asyncio
import httpx
from frame import AsyncClient

async def main():
    async with AsyncClient(api_key="sk_live_...") as client:
        # Streaming forecast
        async for event in client.forecasts.create_stream(
            scenario_name="Q4",
            user_intent="...",
            base_metric="arr"
        ):
            print(f"Progress: {event.get('status')}")
        
        print(f"Complete: Mean = ${event['simulation_results']['mean']}")

asyncio.run(main())
```

**JavaScript Promises & Async/Await**:

```typescript
// Promise-based
client.forecasts.create({...})
  .then(forecast => console.log(forecast.simulation_results))
  .catch(error => console.error(error));

// Async/await
const forecast = await client.forecasts.create({...});
console.log(forecast.simulation_results);

// Streaming with generators
for await (const event of client.stream('POST', '/forecasts', payload)) {
  console.log('Event:', event);
}
```

---

## 5. TESTING EXAMPLES

**Python Tests**:

```python
# tests/test_client.py
import pytest
from frame import Client, ValidationError
from unittest.mock import Mock, patch


@pytest.fixture
def client():
    return Client(api_key="test_key_123")


def test_create_forecast(client):
    """Test forecast creation"""
    with patch.object(client.session, 'request') as mock_request:
        mock_request.return_value.status_code = 200
        mock_request.return_value.json.return_value = {
            'id': 'scenario_123',
            'scenario_name': 'Test',
            'simulation_results': {
                'base_case': {'mean': 5000000}
            }
        }
        
        forecast = client.forecasts.create(
            scenario_name="Test",
            user_intent="test",
            base_metric="arr"
        )
        
        assert forecast.id == 'scenario_123'
        assert forecast.get_mean() == 5000000


def test_invalid_api_key():
    """Test missing API key"""
    with pytest.raises(ValueError):
        Client()
```

**JavaScript Tests**:

```typescript
// tests/client.test.ts
import { FrameClient, ValidationError } from '@frame-ai/forecasting';


describe('FrameClient', () => {
  it('should create a forecast', async () => {
    const client = new FrameClient({ apiKey: 'test_key_123' });
    
    // Mock axios response
    jest.spyOn(client, 'post').mockResolvedValue({
      id: 'scenario_123',
      scenario_name: 'Test',
      simulation_results: {
        base_case: { mean: 5000000 }
      }
    });
    
    const forecast = await client.forecasts.create({
      scenarioName: 'Test',
      userIntent: 'test',
      baseMetric: 'annual_recurring_revenue'
    });
    
    expect(forecast.id).toBe('scenario_123');
    expect(forecast.simulation_results.base_case.mean).toBe(5000000);
  });
  
  it('should throw on missing API key', () => {
    expect(() => new FrameClient()).toThrow('API key required');
  });
});
```

---

## 6. SDK PUBLISHING

**Python Publication**:

```bash
# Build
python setup.py sdist bdist_wheel

# Publish to PyPI
twine upload dist/frame_forecasting-1.0.0*

# Install
pip install frame-forecasting
```

**JavaScript Publication**:

```bash
# Build
npm run build

# Test
npm test

# Publish to npm
npm publish --access public

# Install
npm install @frame-ai/forecasting
```

---

**SDKs ready for implementation. Any modifications or additional patterns needed?**
