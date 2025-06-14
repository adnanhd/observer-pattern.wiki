<html><head></head><body><h1>Installation Guide</h1>
<p>This guide covers everything you need to install and configure CallPyBack for different environments and use cases.</p>
<h2>📦 Basic Installation</h2>
<h3>PyPI Installation (Recommended)</h3>
<pre><code class="language-bash">pip install callpyback
</code></pre>
<h3>Verify Installation</h3>
<pre><code class="language-python">import callpyback
print(callpyback.__version__)

# Quick test
from callpyback import CallPyBack, on_success

@CallPyBack(observers=[on_success(lambda r: print(f"Success: {r.value}"))])
def test_install():
    return "CallPyBack is working!"

test_install()  # Should print: Success: CallPyBack is working!
</code></pre>
<h2>🔧 Development Installation</h2>
<h3>From Source</h3>
<pre><code class="language-bash"># Clone the repository
git clone https://github.com/adnanharundogan/callpyback.git
cd callpyback

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install in development mode
pip install -e .

# Install development dependencies
pip install -e ".[dev]"
</code></pre>
<h3>Development Dependencies</h3>
<pre><code class="language-bash"># Core development tools
pip install -e ".[dev]"

# Or install specific tool sets
pip install -e ".[test]"      # Testing tools
pip install -e ".[docs]"      # Documentation tools
pip install -e ".[lint]"      # Linting and formatting
pip install -e ".[benchmark]" # Performance testing
</code></pre>
<h2>🐍 Python Version Compatibility</h2>
<h3>Supported Versions</h3>

Python Version | Support Status | Notes
-- | -- | --
3.8 | ✅ Full Support | Minimum supported version
3.9 | ✅ Full Support | Recommended
3.10 | ✅ Full Support | Recommended
3.11 | ✅ Full Support | Latest features
3.12 | 🧪 Beta Support | Experimental


<h2>🐳 Docker Installation</h2>
<h3>Official Docker Image</h3>
<pre><code class="language-bash"># Pull the latest image
docker pull callpyback/callpyback:latest

# Run interactive container
docker run -it callpyback/callpyback:latest python
</code></pre>
<h3>Custom Dockerfile</h3>
<pre><code class="language-dockerfile">FROM python:3.11-slim

# Install CallPyBack
RUN pip install callpyback[all]

# Copy your application
COPY . /app
WORKDIR /app

# Install your app dependencies
RUN pip install -r requirements.txt

CMD ["python", "app.py"]
</code></pre>
<h3>Docker Compose Example</h3>
<pre><code class="language-yaml">version: '3.8'

services:
  app:
    build: .
    environment:
      - CALLPYBACK_LOG_LEVEL=INFO
      - CALLPYBACK_METRICS_ENABLED=true
    volumes:
      - ./logs:/app/logs
    depends_on:
      - redis

  redis:
    image: redis:alpine
    ports:
      - "6379:6379"

  monitoring:
    image: grafana/grafana
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
</code></pre>
<h2>☁️ Cloud Platform Installation</h2>
<h3>AWS Lambda</h3>
<pre><code class="language-python"># requirements.txt
callpyback==2.0.0

# lambda_function.py
import json
from callpyback import CallPyBack, on_success, on_failure
from callpyback.observers.builtin import LoggingObserver

# Configure for Lambda
logger = LoggingObserver()

@CallPyBack(
    observers=[logger, on_success(lambda r: print(f"Lambda success: {r.value}"))],
    exception_classes=(Exception,),
    default_return={"statusCode": 500, "body": "Error"}
)
def lambda_handler(event, context):
    # Your Lambda logic
    return {
        "statusCode": 200,
        "body": json.dumps({"message": "Success"})
    }
</code></pre>
<h3>Google Cloud Functions</h3>
<pre><code class="language-python"># requirements.txt
callpyback==2.0.0

# main.py
from callpyback import CallPyBack
from callpyback.observers.builtin import MetricsObserver

metrics = MetricsObserver()

@CallPyBack(observers=[metrics])
def hello_world(request):
    return f"Hello from CallPyBack!"
</code></pre>
<h3>Azure Functions</h3>
<pre><code class="language-python"># requirements.txt
callpyback==2.0.0

# __init__.py
import azure.functions as func
from callpyback import CallPyBack, on_success

@CallPyBack(observers=[on_success(lambda r: print(f"Azure success: {r.value}"))])
def main(req: func.HttpRequest) -&gt; func.HttpResponse:
    return func.HttpResponse("Hello from CallPyBack on Azure!")
</code></pre>
<h2>🏢 Enterprise Installation</h2>
<h3>Package Manager Integration</h3>
<h4>Conda</h4>
<pre><code class="language-bash"># Create conda environment
conda create -n callpyback python=3.11
conda activate callpyback

# Install via conda-forge (when available)
conda install -c conda-forge callpyback

# Or install via pip in conda environment
pip install callpyback
</code></pre>
<h4>Poetry</h4>
<pre><code class="language-toml"># pyproject.toml
[tool.poetry.dependencies]
python = "^3.8"
callpyback = "^2.0.0"

[tool.poetry.group.dev.dependencies]
callpyback = {extras = ["dev"], version = "^2.0.0"}
</code></pre>
<pre><code class="language-bash">poetry install
poetry add callpyback[monitoring,database]
</code></pre>
<h4>Pipenv</h4>
<pre><code class="language-bash"># Install basic package
pipenv install callpyback

# Install with extras
pipenv install callpyback[all]

# Development dependencies
pipenv install --dev callpyback[dev]
</code></pre>
<h3>Enterprise Configuration</h3>
<pre><code class="language-python"># config/callpyback_config.py
"""Enterprise CallPyBack configuration."""

import os
import logging
from callpyback.observers.builtin import LoggingObserver, MetricsObserver
from callpyback.management.error_handling import create_robust_error_chain

# Environment-based configuration
ENVIRONMENT = os.getenv('ENVIRONMENT', 'development')

# Logging configuration
def get_logger_config():
    if ENVIRONMENT == 'production':
        return LoggingObserver(
            logger=logging.getLogger('enterprise.callpyback'),
            log_level=logging.WARNING
        )
    else:
        return LoggingObserver(log_level=logging.DEBUG)

# Default observers for enterprise deployment
DEFAULT_OBSERVERS = [
    get_logger_config(),
    MetricsObserver(priority=100)
]

# Error handling configuration
ERROR_HANDLER = create_robust_error_chain(
    default_return={'status': 'error', 'environment': ENVIRONMENT}
)

# Export configuration
ENTERPRISE_CONFIG = {
    'observers': DEFAULT_OBSERVERS,
    'error_handler': ERROR_HANDLER,
    'max_observer_failures': 3,
    'enable_async_observers': True
}
</code></pre>
<h2>🚀 Framework Integration</h2>
<h3>Flask Integration</h3>
<pre><code class="language-python"># app.py
from flask import Flask, request, jsonify
from callpyback import CallPyBack, on_call, on_success, on_failure

app = Flask(__name__)

# Request logging observer
def log_request(context):
    print(f"Request to {context.function_signature.name}: {context.arguments}")

def log_response(result):
    print(f"Response: {result.value}")

def log_error(result):
    print(f"Error: {result.exception}")

@app.route('/api/users/&lt;int:user_id&gt;')
@CallPyBack(
    observers=[
        on_call(log_request),
        on_success(log_response), 
        on_failure(log_error)
    ],
    exception_classes=(ValueError, KeyError),
    default_return=jsonify({"error": "Internal server error"})
)
def get_user(user_id):
    # Your route logic
    return jsonify({"user_id": user_id, "name": "John Doe"})

if __name__ == '__main__':
    app.run(debug=True)
</code></pre>
<h3>Django Integration</h3>
<pre><code class="language-python"># settings.py
INSTALLED_APPS = [
    # ... your apps
    'callpyback.contrib.django',  # CallPyBack Django integration
]

CALLPYBACK_SETTINGS = {
    'DEFAULT_OBSERVERS': [
        'callpyback.observers.builtin.LoggingObserver',
        'callpyback.observers.builtin.MetricsObserver',
    ],
    'ERROR_HANDLING': {
        'exception_classes': ('ValueError', 'KeyError'),
        'default_return': {'error': 'Service unavailable'}
    }
}

# views.py
from django.http import JsonResponse
from callpyback import CallPyBack
from callpyback.contrib.django import django_observer

@CallPyBack(observers=[django_observer])
def api_view(request):
    # Your view logic
    return JsonResponse({"status": "success"})
</code></pre>
<h3>FastAPI Integration</h3>
<pre><code class="language-python"># main.py
from fastapi import FastAPI, HTTPException
from callpyback import CallPyBack, on_success, on_failure
from callpyback.observers.builtin import MetricsObserver

app = FastAPI()
metrics = MetricsObserver()

def log_api_success(result):
    print(f"API Success: {result.value}")

def handle_api_error(result):
    print(f"API Error: {result.exception}")

@app.get("/items/{item_id}")
@CallPyBack(
    observers=[metrics, on_success(log_api_success), on_failure(handle_api_error)],
    exception_classes=(ValueError, HTTPException),
    default_return={"error": "Service unavailable"}
)
async def read_item(item_id: int):
    if item_id &lt; 0:
        raise ValueError("Invalid item ID")
    return {"item_id": item_id, "name": f"Item {item_id}"}

@app.get("/metrics")
async def get_metrics():
    return metrics.get_metrics()
</code></pre>
<h2>🧪 Testing Installation</h2>
<h3>Verify Core Functionality</h3>
<pre><code class="language-python"># test_installation.py
"""Test script to verify CallPyBack installation."""

import sys
import time
from callpyback import CallPyBack, on_success, on_failure, on_completion
from callpyback.observers.builtin import MetricsObserver, TimingObserver

def test_basic_functionality():
    """Test basic decorator functionality."""
    results = []
    
    @CallPyBack(observers=[on_success(lambda r: results.append(r.value))])
    def basic_function():
        return "basic_test_passed"
    
    result = basic_function()
    assert result == "basic_test_passed"
    assert len(results) == 1
    print("✅ Basic functionality test passed")

def test_error_handling():
    """Test error handling."""
    errors = []
    
    @CallPyBack(
        observers=[on_failure(lambda r: errors.append(str(r.exception)))],
        exception_classes=(ValueError,),
        default_return="error_handled"
    )
    def error_function():
        raise ValueError("Test error")
    
    result = error_function()
    assert result == "error_handled"
    assert len(errors) == 1
    print("✅ Error handling test passed")

def test_observers():
    """Test built-in observers."""
    metrics = MetricsObserver()
    timing = TimingObserver(threshold=0.01)
    
    @CallPyBack(observers=[metrics, timing])
    def monitored_function():
        time.sleep(0.02)  # Should trigger timing alert
        return "monitored"
    
    result = monitored_function()
    assert result == "monitored"
    
    metrics_data = metrics.get_metrics()
    assert metrics_data['total_executions'] == 1
    
    slow_executions = timing.get_slow_executions()
    assert len(slow_executions) == 1
    print("✅ Observer test passed")

def test_variable_extraction():
    """Test variable extraction."""
    captured = []
    
    @CallPyBack(
        observers=[on_completion(lambda vars: captured.append(vars))],
        variable_names=['local_var']
    )
    def variable_function():
        local_var = "extracted_value"
        return "done"
    
    result = variable_function()
    assert result == "done"
    assert len(captured) == 1
    assert captured[0]['local_var'] == "extracted_value"
    print("✅ Variable extraction test passed")

if __name__ == "__main__":
    print("Testing CallPyBack installation...")
    print(f"Python version: {sys.version}")
    
    try:
        test_basic_functionality()
        test_error_handling()
        test_observers()
        test_variable_extraction()
        
        print("\n🎉 All installation tests passed!")
        print("CallPyBack is ready to use.")
        
    except Exception as e:
        print(f"\n❌ Installation test failed: {e}")
        sys.exit(1)
</code></pre>
<p>Run the test:</p>
<pre><code class="language-bash">python test_installation.py
</code></pre>
<h3>Performance Benchmark</h3>
<pre><code class="language-python"># benchmark_installation.py
"""Benchmark CallPyBack overhead."""

import time
import statistics
from callpyback import CallPyBack
from callpyback.observers.builtin import MetricsObserver

def benchmark_overhead():
    """Measure observer overhead."""
    # Baseline function
    def baseline_function():
        return "result"
    
    # Decorated function
    metrics = MetricsObserver()
    
    @CallPyBack(observers=[metrics])
    def decorated_function():
        return "result"
    
    # Measure baseline
    baseline_times = []
    for _ in range(1000):
        start = time.perf_counter()
        baseline_function()
        baseline_times.append(time.perf_counter() - start)
    
    # Measure decorated
    decorated_times = []
    for _ in range(1000):
        start = time.perf_counter()
        decorated_function()
        decorated_times.append(time.perf_counter() - start)
    
    # Calculate overhead
    baseline_avg = statistics.mean(baseline_times)
    decorated_avg = statistics.mean(decorated_times)
    overhead = decorated_avg - baseline_avg
    
    print(f"Baseline average: {baseline_avg*1000:.3f}ms")
    print(f"Decorated average: {decorated_avg*1000:.3f}ms")
    print(f"Observer overhead: {overhead*1000:.3f}ms")
    print(f"Overhead percentage: {(overhead/baseline_avg)*100:.1f}%")
    
    # Performance assertion
    assert overhead &lt; 0.001, f"Overhead too high: {overhead*1000:.3f}ms"
    print("✅ Performance benchmark passed")

if __name__ == "__main__":
    benchmark_overhead()
</code></pre>
<h2>🔧 Troubleshooting</h2>
<h3>Common Installation Issues</h3>
<h4>Issue: Module Not Found</h4>
<pre><code class="language-bash"># Error
ModuleNotFoundError: No module named 'callpyback'

# Solutions
pip install callpyback  # Basic installation
pip install --upgrade callpyback  # Upgrade existing
pip install --force-reinstall callpyback  # Force reinstall
</code></pre>
<h4>Issue: Permission Denied</h4>
<pre><code class="language-bash"># Error
Permission denied: '/usr/local/lib/python3.x/site-packages/'

# Solutions
pip install --user callpyback  # User installation
sudo pip install callpyback     # System-wide (not recommended)
# Or use virtual environment (recommended)
</code></pre>
<h4>Issue: Version Conflicts</h4>
<pre><code class="language-bash"># Error
ERROR: pip's dependency resolver does not currently consider...

# Solutions
pip install --upgrade pip  # Upgrade pip first
pip install callpyback --no-deps  # Skip dependency checks
pip install callpyback --force-reinstall  # Force reinstall
</code></pre>
<h4>Issue: Python Version Compatibility</h4>
<pre><code class="language-python"># Error
SyntaxError: f-strings require Python 3.6+

# Solution: Upgrade Python or use compatible version
python --version  # Check current version
pyenv install 3.11.0  # Install newer Python (if using pyenv)
</code></pre>
<h3>Environment-Specific Issues</h3>
<h4>Virtual Environment Problems</h4>
<pre><code class="language-bash"># Create clean environment
python -m venv fresh_env
source fresh_env/bin/activate
pip install --upgrade pip setuptools wheel
pip install callpyback
</code></pre>
<h4>Docker Issues</h4>
<pre><code class="language-bash"># Build with no cache
docker build --no-cache -t my-callpyback-app .

# Check Python version in container
docker run -it my-callpyback-app python --version
</code></pre>
<h4>Import Path Issues</h4>
<pre><code class="language-python"># Add to Python path if needed
import sys
sys.path.insert(0, '/path/to/callpyback')
import callpyback
</code></pre>
<h3>Getting Help</h3>
<p>If you encounter installation issues:</p>
<ol>
<li><strong>Check Requirements</strong>: Ensure Python 3.8+ is installed</li>
<li><strong>Update Tools</strong>: Upgrade pip, setuptools, and wheel</li>
<li><strong>Clean Install</strong>: Use fresh virtual environment</li>
<li><strong>Check Logs</strong>: Review pip install output for specific errors</li>
<li><strong>Search Issues</strong>: Check <a href="https://github.com/adnanharundogan/callpyback/issues">GitHub Issues</a></li>
<li><strong>Ask Community</strong>: Use <a href="https://github.com/adnanharundogan/callpyback/discussions">GitHub Discussions</a></li>
</ol>
<h3>Diagnostic Script</h3>
<pre><code class="language-python"># diagnose_installation.py
"""Diagnostic script for CallPyBack installation issues."""

import sys
import platform
import pkg_resources

def diagnose_environment():
    """Diagnose Python environment."""
    print("=== Environment Diagnosis ===")
    print(f"Python version: {sys.version}")
    print(f"Platform: {platform.platform()}")
    print(f"Architecture: {platform.architecture()}")
    print(f"Python path: {sys.executable}")
    
    try:
        import callpyback
        print(f"CallPyBack version: {callpyback.__version__}")
        print(f"CallPyBack location: {callpyback.__file__}")
    except ImportError as e:
        print(f"❌ CallPyBack import failed: {e}")
        return False
    
    # Check dependencies
    print("\n=== Dependencies ===")
    try:
        requirements = ['typing-extensions']
        for req in requirements:
            version = pkg_resources.get_distribution(req).version
            print(f"✅ {req}: {version}")
    except pkg_resources.DistributionNotFound as e:
        print(f"❌ Missing dependency: {e}")
        return False
    
    return True

if __name__ == "__main__":
    if diagnose_environment():
        print("\n✅ Installation appears healthy")
    else:
        print("\n❌ Installation issues detected")
</code></pre>
<h2>🚀 Next Steps</h2>
<p>After successful installation:</p>
<ol>
<li><strong>Follow the <a>Quick Start Tutorial</a></strong> to learn basic usage</li>
<li><strong>Explore <a>Basic Examples</a></strong> for common patterns</li>
<li><strong>Read the <a>Observer System</a></strong> documentation</li>
<li><strong>Check out <a>Custom Observers</a></strong> for advanced usage</li>
<li><strong>Join the community</strong> via GitHub Discussions</li>
</ol>
<hr>
<p><strong>Ready to start?</strong> Head over to the <a>Quick Start Tutorial</a> to begin your CallPyBack journey!</p></body></html># Installation Guide

This guide covers everything you need to install and configure CallPyBack for different environments and use cases.

## 📦 Basic Installation

### PyPI Installation (Recommended)

```bash
pip install callpyback
```

### Verify Installation

```python
import callpyback
print(callpyback.__version__)

# Quick test
from callpyback import CallPyBack, on_success

@CallPyBack(observers=[on_success(lambda r: print(f"Success: {r.value}"))])
def test_install():
    return "CallPyBack is working!"

test_install()  # Should print: Success: CallPyBack is working!
```

## 🔧 Development Installation

### From Source

```bash
# Clone the repository
git clone https://github.com/adnanharundogan/callpyback.git
cd callpyback

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install in development mode
pip install -e .

# Install development dependencies
pip install -e ".[dev]"
```

### Development Dependencies

```bash
# Core development tools
pip install -e ".[dev]"

# Or install specific tool sets
pip install -e ".[test]"      # Testing tools
pip install -e ".[docs]"      # Documentation tools
pip install -e ".[lint]"      # Linting and formatting
pip install -e ".[benchmark]" # Performance testing
```

## 🐍 Python Version Compatibility

### Supported Versions

| Python Version | Support Status | Notes |
|----------------|----------------|-------|
| 3.8 | ✅ Full Support | Minimum supported version |
| 3.9 | ✅ Full Support | Recommended |
| 3.10 | ✅ Full Support | Recommended |
| 3.11 | ✅ Full Support | Latest features |
| 3.12 | 🧪 Beta Support | Experimental |

### Version-Specific Features

```python
# Python 3.8+ - Basic functionality
from callpyback import CallPyBack

# Python 3.9+ - Enhanced type hints
from typing import Dict, List  # Improved generics

# Python 3.10+ - Pattern matching in custom observers
def advanced_observer(context):
    match context.state:
        case ExecutionState.PRE_EXECUTION:
            print("Starting execution")
        case ExecutionState.POST_SUCCESS:
            print("Execution succeeded")
        case _:
            print("Other state")

# Python 3.11+ - Exception groups (for advanced error handling)
from typing import Optional
```

## 📋 Dependencies

### Core Dependencies

CallPyBack has minimal dependencies for maximum compatibility:

```txt
# Required dependencies (automatically installed)
typing-extensions>=3.10.0  # Type system backports
```

### Optional Dependencies

Install additional features as needed:

```bash
# For advanced performance monitoring
pip install callpyback[monitoring]

# For database integration
pip install callpyback[database]

# For distributed systems support
pip install callpyback[distributed]

# For machine learning workflows
pip install callpyback[ml]

# All optional features
pip install callpyback[all]
```

#### Optional Dependency Details

| Feature | Dependencies | Purpose |
|---------|-------------|---------|
| `monitoring` | `psutil`, `memory-profiler` | Advanced system monitoring |
| `database` | `sqlalchemy`, `sqlite3` | Database observer backends |
| `distributed` | `redis`, `celery` | Distributed tracing support |
| `ml` | `numpy`, `pandas` | ML workflow observers |
| `web` | `flask`, `fastapi` | Web framework integrations |

## 🐳 Docker Installation

### Official Docker Image

```bash
# Pull the latest image
docker pull callpyback/callpyback:latest

# Run interactive container
docker run -it callpyback/callpyback:latest python
```

### Custom Dockerfile

```dockerfile
FROM python:3.11-slim

# Install CallPyBack
RUN pip install callpyback[all]

# Copy your application
COPY . /app
WORKDIR /app

# Install your app dependencies
RUN pip install -r requirements.txt

CMD ["python", "app.py"]
```

### Docker Compose Example

```yaml
version: '3.8'

services:
  app:
    build: .
    environment:
      - CALLPYBACK_LOG_LEVEL=INFO
      - CALLPYBACK_METRICS_ENABLED=true
    volumes:
      - ./logs:/app/logs
    depends_on:
      - redis

  redis:
    image: redis:alpine
    ports:
      - "6379:6379"

  monitoring:
    image: grafana/grafana
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
```

## ☁️ Cloud Platform Installation

### AWS Lambda

```python
# requirements.txt
callpyback==2.0.0

# lambda_function.py
import json
from callpyback import CallPyBack, on_success, on_failure
from callpyback.observers.builtin import LoggingObserver

# Configure for Lambda
logger = LoggingObserver()

@CallPyBack(
    observers=[logger, on_success(lambda r: print(f"Lambda success: {r.value}"))],
    exception_classes=(Exception,),
    default_return={"statusCode": 500, "body": "Error"}
)
def lambda_handler(event, context):
    # Your Lambda logic
    return {
        "statusCode": 200,
        "body": json.dumps({"message": "Success"})
    }
```

### Google Cloud Functions

```python
# requirements.txt
callpyback==2.0.0

# main.py
from callpyback import CallPyBack
from callpyback.observers.builtin import MetricsObserver

metrics = MetricsObserver()

@CallPyBack(observers=[metrics])
def hello_world(request):
    return f"Hello from CallPyBack!"
```

### Azure Functions

```python
# requirements.txt
callpyback==2.0.0

# __init__.py
import azure.functions as func
from callpyback import CallPyBack, on_success

@CallPyBack(observers=[on_success(lambda r: print(f"Azure success: {r.value}"))])
def main(req: func.HttpRequest) -> func.HttpResponse:
    return func.HttpResponse("Hello from CallPyBack on Azure!")
```

## 🏢 Enterprise Installation

### Package Manager Integration

#### Conda

```bash
# Create conda environment
conda create -n callpyback python=3.11
conda activate callpyback

# Install via conda-forge (when available)
conda install -c conda-forge callpyback

# Or install via pip in conda environment
pip install callpyback
```

#### Poetry

```toml
# pyproject.toml
[tool.poetry.dependencies]
python = "^3.8"
callpyback = "^2.0.0"

[tool.poetry.group.dev.dependencies]
callpyback = {extras = ["dev"], version = "^2.0.0"}
```

```bash
poetry install
poetry add callpyback[monitoring,database]
```

#### Pipenv

```bash
# Install basic package
pipenv install callpyback

# Install with extras
pipenv install callpyback[all]

# Development dependencies
pipenv install --dev callpyback[dev]
```

### Enterprise Configuration

```python
# config/callpyback_config.py
"""Enterprise CallPyBack configuration."""

import os
import logging
from callpyback.observers.builtin import LoggingObserver, MetricsObserver
from callpyback.management.error_handling import create_robust_error_chain

# Environment-based configuration
ENVIRONMENT = os.getenv('ENVIRONMENT', 'development')

# Logging configuration
def get_logger_config():
    if ENVIRONMENT == 'production':
        return LoggingObserver(
            logger=logging.getLogger('enterprise.callpyback'),
            log_level=logging.WARNING
        )
    else:
        return LoggingObserver(log_level=logging.DEBUG)

# Default observers for enterprise deployment
DEFAULT_OBSERVERS = [
    get_logger_config(),
    MetricsObserver(priority=100)
]

# Error handling configuration
ERROR_HANDLER = create_robust_error_chain(
    default_return={'status': 'error', 'environment': ENVIRONMENT}
)

# Export configuration
ENTERPRISE_CONFIG = {
    'observers': DEFAULT_OBSERVERS,
    'error_handler': ERROR_HANDLER,
    'max_observer_failures': 3,
    'enable_async_observers': True
}
```

## 🚀 Framework Integration

### Flask Integration

```python
# app.py
from flask import Flask, request, jsonify
from callpyback import CallPyBack, on_call, on_success, on_failure

app = Flask(__name__)

# Request logging observer
def log_request(context):
    print(f"Request to {context.function_signature.name}: {context.arguments}")

def log_response(result):
    print(f"Response: {result.value}")

def log_error(result):
    print(f"Error: {result.exception}")

@app.route('/api/users/<int:user_id>')
@CallPyBack(
    observers=[
        on_call(log_request),
        on_success(log_response), 
        on_failure(log_error)
    ],
    exception_classes=(ValueError, KeyError),
    default_return=jsonify({"error": "Internal server error"})
)
def get_user(user_id):
    # Your route logic
    return jsonify({"user_id": user_id, "name": "John Doe"})

if __name__ == '__main__':
    app.run(debug=True)
```

### Django Integration

```python
# settings.py
INSTALLED_APPS = [
    # ... your apps
    'callpyback.contrib.django',  # CallPyBack Django integration
]

CALLPYBACK_SETTINGS = {
    'DEFAULT_OBSERVERS': [
        'callpyback.observers.builtin.LoggingObserver',
        'callpyback.observers.builtin.MetricsObserver',
    ],
    'ERROR_HANDLING': {
        'exception_classes': ('ValueError', 'KeyError'),
        'default_return': {'error': 'Service unavailable'}
    }
}

# views.py
from django.http import JsonResponse
from callpyback import CallPyBack
from callpyback.contrib.django import django_observer

@CallPyBack(observers=[django_observer])
def api_view(request):
    # Your view logic
    return JsonResponse({"status": "success"})
```

### FastAPI Integration

```python
# main.py
from fastapi import FastAPI, HTTPException
from callpyback import CallPyBack, on_success, on_failure
from callpyback.observers.builtin import MetricsObserver

app = FastAPI()
metrics = MetricsObserver()

def log_api_success(result):
    print(f"API Success: {result.value}")

def handle_api_error(result):
    print(f"API Error: {result.exception}")

@app.get("/items/{item_id}")
@CallPyBack(
    observers=[metrics, on_success(log_api_success), on_failure(handle_api_error)],
    exception_classes=(ValueError, HTTPException),
    default_return={"error": "Service unavailable"}
)
async def read_item(item_id: int):
    if item_id < 0:
        raise ValueError("Invalid item ID")
    return {"item_id": item_id, "name": f"Item {item_id}"}

@app.get("/metrics")
async def get_metrics():
    return metrics.get_metrics()
```

## 🧪 Testing Installation

### Verify Core Functionality

```python
# test_installation.py
"""Test script to verify CallPyBack installation."""

import sys
import time
from callpyback import CallPyBack, on_success, on_failure, on_completion
from callpyback.observers.builtin import MetricsObserver, TimingObserver

def test_basic_functionality():
    """Test basic decorator functionality."""
    results = []
    
    @CallPyBack(observers=[on_success(lambda r: results.append(r.value))])
    def basic_function():
        return "basic_test_passed"
    
    result = basic_function()
    assert result == "basic_test_passed"
    assert len(results) == 1
    print("✅ Basic functionality test passed")

def test_error_handling():
    """Test error handling."""
    errors = []
    
    @CallPyBack(
        observers=[on_failure(lambda r: errors.append(str(r.exception)))],
        exception_classes=(ValueError,),
        default_return="error_handled"
    )
    def error_function():
        raise ValueError("Test error")
    
    result = error_function()
    assert result == "error_handled"
    assert len(errors) == 1
    print("✅ Error handling test passed")

def test_observers():
    """Test built-in observers."""
    metrics = MetricsObserver()
    timing = TimingObserver(threshold=0.01)
    
    @CallPyBack(observers=[metrics, timing])
    def monitored_function():
        time.sleep(0.02)  # Should trigger timing alert
        return "monitored"
    
    result = monitored_function()
    assert result == "monitored"
    
    metrics_data = metrics.get_metrics()
    assert metrics_data['total_executions'] == 1
    
    slow_executions = timing.get_slow_executions()
    assert len(slow_executions) == 1
    print("✅ Observer test passed")

def test_variable_extraction():
    """Test variable extraction."""
    captured = []
    
    @CallPyBack(
        observers=[on_completion(lambda vars: captured.append(vars))],
        variable_names=['local_var']
    )
    def variable_function():
        local_var = "extracted_value"
        return "done"
    
    result = variable_function()
    assert result == "done"
    assert len(captured) == 1
    assert captured[0]['local_var'] == "extracted_value"
    print("✅ Variable extraction test passed")

if __name__ == "__main__":
    print("Testing CallPyBack installation...")
    print(f"Python version: {sys.version}")
    
    try:
        test_basic_functionality()
        test_error_handling()
        test_observers()
        test_variable_extraction()
        
        print("\n🎉 All installation tests passed!")
        print("CallPyBack is ready to use.")
        
    except Exception as e:
        print(f"\n❌ Installation test failed: {e}")
        sys.exit(1)
```

Run the test:

```bash
python test_installation.py
```

### Performance Benchmark

```python
# benchmark_installation.py
"""Benchmark CallPyBack overhead."""

import time
import statistics
from callpyback import CallPyBack
from callpyback.observers.builtin import MetricsObserver

def benchmark_overhead():
    """Measure observer overhead."""
    # Baseline function
    def baseline_function():
        return "result"
    
    # Decorated function
    metrics = MetricsObserver()
    
    @CallPyBack(observers=[metrics])
    def decorated_function():
        return "result"
    
    # Measure baseline
    baseline_times = []
    for _ in range(1000):
        start = time.perf_counter()
        baseline_function()
        baseline_times.append(time.perf_counter() - start)
    
    # Measure decorated
    decorated_times = []
    for _ in range(1000):
        start = time.perf_counter()
        decorated_function()
        decorated_times.append(time.perf_counter() - start)
    
    # Calculate overhead
    baseline_avg = statistics.mean(baseline_times)
    decorated_avg = statistics.mean(decorated_times)
    overhead = decorated_avg - baseline_avg
    
    print(f"Baseline average: {baseline_avg*1000:.3f}ms")
    print(f"Decorated average: {decorated_avg*1000:.3f}ms")
    print(f"Observer overhead: {overhead*1000:.3f}ms")
    print(f"Overhead percentage: {(overhead/baseline_avg)*100:.1f}%")
    
    # Performance assertion
    assert overhead < 0.001, f"Overhead too high: {overhead*1000:.3f}ms"
    print("✅ Performance benchmark passed")

if __name__ == "__main__":
    benchmark_overhead()
```

## 🔧 Troubleshooting

### Common Installation Issues

#### Issue: Module Not Found

```bash
# Error
ModuleNotFoundError: No module named 'callpyback'

# Solutions
pip install callpyback  # Basic installation
pip install --upgrade callpyback  # Upgrade existing
pip install --force-reinstall callpyback  # Force reinstall
```

#### Issue: Permission Denied

```bash
# Error
Permission denied: '/usr/local/lib/python3.x/site-packages/'

# Solutions
pip install --user callpyback  # User installation
sudo pip install callpyback     # System-wide (not recommended)
# Or use virtual environment (recommended)
```

#### Issue: Version Conflicts

```bash
# Error
ERROR: pip's dependency resolver does not currently consider...

# Solutions
pip install --upgrade pip  # Upgrade pip first
pip install callpyback --no-deps  # Skip dependency checks
pip install callpyback --force-reinstall  # Force reinstall
```

#### Issue: Python Version Compatibility

```python
# Error
SyntaxError: f-strings require Python 3.6+

# Solution: Upgrade Python or use compatible version
python --version  # Check current version
pyenv install 3.11.0  # Install newer Python (if using pyenv)
```

### Environment-Specific Issues

#### Virtual Environment Problems

```bash
# Create clean environment
python -m venv fresh_env
source fresh_env/bin/activate
pip install --upgrade pip setuptools wheel
pip install callpyback
```

#### Docker Issues

```bash
# Build with no cache
docker build --no-cache -t my-callpyback-app .

# Check Python version in container
docker run -it my-callpyback-app python --version
```

#### Import Path Issues

```python
# Add to Python path if needed
import sys
sys.path.insert(0, '/path/to/callpyback')
import callpyback
```

### Getting Help

If you encounter installation issues:

1. **Check Requirements**: Ensure Python 3.8+ is installed
2. **Update Tools**: Upgrade pip, setuptools, and wheel
3. **Clean Install**: Use fresh virtual environment
4. **Check Logs**: Review pip install output for specific errors
5. **Search Issues**: Check [[GitHub Issues](https://github.com/adnanharundogan/callpyback/issues)](https://github.com/adnanharundogan/callpyback/issues)
6. **Ask Community**: Use [[GitHub Discussions](https://github.com/adnanharundogan/callpyback/discussions)](https://github.com/adnanharundogan/callpyback/discussions)

### Diagnostic Script

```python
# diagnose_installation.py
"""Diagnostic script for CallPyBack installation issues."""

import sys
import platform
import pkg_resources

def diagnose_environment():
    """Diagnose Python environment."""
    print("=== Environment Diagnosis ===")
    print(f"Python version: {sys.version}")
    print(f"Platform: {platform.platform()}")
    print(f"Architecture: {platform.architecture()}")
    print(f"Python path: {sys.executable}")
    
    try:
        import callpyback
        print(f"CallPyBack version: {callpyback.__version__}")
        print(f"CallPyBack location: {callpyback.__file__}")
    except ImportError as e:
        print(f"❌ CallPyBack import failed: {e}")
        return False
    
    # Check dependencies
    print("\n=== Dependencies ===")
    try:
        requirements = ['typing-extensions']
        for req in requirements:
            version = pkg_resources.get_distribution(req).version
            print(f"✅ {req}: {version}")
    except pkg_resources.DistributionNotFound as e:
        print(f"❌ Missing dependency: {e}")
        return False
    
    return True

if __name__ == "__main__":
    if diagnose_environment():
        print("\n✅ Installation appears healthy")
    else:
        print("\n❌ Installation issues detected")
```

## 🚀 Next Steps

After successful installation:

1. **Follow the [Quick Start Tutorial](Quick-Start-Tutorial)** to learn basic usage
2. **Explore [Basic Examples](Basic-Examples)** for common patterns  
3. **Read the [Observer System](Observer-System)** documentation
4. **Check out [Custom Observers](Custom-Observers)** for advanced usage
5. **Join the community** via GitHub Discussions

---

**Ready to start?** Head over to the [Quick Start Tutorial](Quick-Start-Tutorial) to begin your CallPyBack journey!