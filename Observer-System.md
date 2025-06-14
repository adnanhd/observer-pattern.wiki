<html><head></head><body><h1>Observer System</h1>
<p>The Observer System is the heart of CallPyBack, implementing a formal observer pattern that allows multiple components to monitor function execution without tight coupling.</p>
<h2>🎯 Overview</h2>
<p>The observer pattern in CallPyBack provides:</p>
<ul>
<li><strong>Decoupled Monitoring</strong>: Observers operate independently without affecting function execution</li>
<li><strong>Thread-Safe Operations</strong>: Concurrent observer notification with error isolation</li>
<li><strong>Priority-Based Execution</strong>: Higher priority observers execute first</li>
<li><strong>State-Aware Filtering</strong>: Observers can subscribe to specific execution states</li>
<li><strong>Error Isolation</strong>: Observer failures don't impact function execution or other observers</li>
</ul>
<h2>🏗️ Architecture</h2>
<pre><code class="language-python">
┌─────────────────────────────────────────────────────────────┐
│                    Observer Pattern                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────┐      ┌─────────────────────────────┐   │
│  │   CallPyBack    │      │     Observer Manager        │   │
│  │   Decorator     │────▶│                             │   │
│  │                 │      │ • Add/Remove Observers      │   │
│  │ • Function Exec │      │ • Priority Sorting          │   │
│  │ • State Changes │      │ • Thread-Safe Notification  │   │
│  │ • Error Handling│      │ • Error Isolation           │   │
│  └─────────────────┘      └─────────────────────────────┘   │
│           │                              │                  │
│           │ ExecutionContext             │ notify()         │
│           ▼                              ▼                  │
│  ┌─────────────────────────────────────────────────────┐    │
│  │                 Observers                           │    │
│  │                                                     │    │
│  │ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐     │    │
│  │ │  Observer1  │ │  Observer2  │ │  Observer3  │     │    │
│  │ │ Priority:100│ │ Priority: 50│ │ Priority: 10│     │    │
│  │ │ States: ALL │ │ States:SUCC │ │ States:FAIL │     │    │
│  │ └─────────────┘ └─────────────┘ └─────────────┘     │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
</code></pre>
<h2>🔧 Observer Interface</h2>
<p>All observers must implement the <code>Observer</code> protocol:</p>
<pre><code class="language-python">from callpyback.protocols import Observer
from callpyback.core.context import ExecutionContext

class MyObserver:
    def __init__(self, priority: int = 0, name: str = "MyObserver"):
        self.priority = priority
        self.name = name
    
    def update(self, context: ExecutionContext) -&gt; None:
        """Handle execution context update."""
        print(f"Observer {self.name} received update: {context.state}")
</code></pre>
<h3>Required Attributes</h3>

Attribute | Type | Description
-- | -- | --
priority | int | Execution priority (higher = earlier)
name | str | Observer identifier for debugging


<h2>📊 Execution States</h2>
<p>Observers can subscribe to specific execution states:</p>
<pre><code class="language-python">from callpyback.core.state_machine import ExecutionState

# Available states
INITIALIZED     # Function decoration complete
PRE_EXECUTION   # Before function execution
EXECUTING       # During function execution
POST_SUCCESS    # After successful execution
POST_FAILURE    # After failed execution
COMPLETED       # Final state (always reached)
ERROR           # Unexpected error state
</code></pre>
<h3>State Transition Flow</h3>
<pre><code>INITIALIZED
     │
     ▼
PRE_EXECUTION
     │
     ▼
EXECUTING ─────┬─── POST_SUCCESS ─── COMPLETED
               │
               └─── POST_FAILURE ──── COMPLETED
               │
               └─── ERROR
</code></pre>
<h2>🏭 Observer Types</h2>
<h3>1. Built-in Observers</h3>
<p>CallPyBack provides several production-ready observers:</p>
<h4>MetricsObserver</h4>
<pre><code class="language-python">from callpyback.observers.builtin import MetricsObserver

metrics = MetricsObserver(priority=100)

@CallPyBack(observers=[metrics])
def monitored_function():
    return "result"

# Get metrics
data = metrics.get_metrics()
print(f"Total executions: {data['total_executions']}")
</code></pre>
<h4>LoggingObserver</h4>
<pre><code class="language-python">from callpyback.observers.builtin import LoggingObserver
import logging

logger = LoggingObserver(
    logger=logging.getLogger("myapp"),
    log_level=logging.INFO,
    priority=50
)

@CallPyBack(observers=[logger])
def logged_function():
    return "result"
</code></pre>
<h4>TimingObserver</h4>
<pre><code class="language-python">from callpyback.observers.builtin import TimingObserver

timing = TimingObserver(
    threshold=0.1,  # 100ms threshold
    priority=75
)

@CallPyBack(observers=[timing])
def timed_function():
    time.sleep(0.2)  # Will trigger slow execution alert
    return "result"
</code></pre>
<h3>2. Callback Observers</h3>
<p>Simple function-based observers using the factory pattern:</p>
<pre><code class="language-python">from callpyback import on_call, on_success, on_failure, on_completion

def before_execution(context):
    print(f"Starting {context.function_signature.name}")

def after_success(result):
    print(f"Success: {result.value}")

def after_failure(result):
    print(f"Error: {result.exception}")

def always_execute(context):
    print(f"Completed with state: {context.state}")

@CallPyBack(observers=[
    on_call(before_execution),
    on_success(after_success),
    on_failure(after_failure),
    on_completion(always_execute)
])
def example_function():
    return "hello world"
</code></pre>
<h3>3. Custom Observers</h3>
<p>Create domain-specific observers by extending <code>BaseObserver</code>:</p>
<pre><code class="language-python">from callpyback.observers.base import BaseObserver
from callpyback.core.state_machine import ExecutionState

class DatabaseAuditObserver(BaseObserver):
    def __init__(self):
        super().__init__(priority=90, name="DatabaseAudit")
        self.queries = []
        self.connection_pool = None
    
    def update(self, context):
        if context.state == ExecutionState.COMPLETED:
            query_info = {
                'function': context.function_signature.name,
                'timestamp': context.timestamp,
                'success': context.is_successful,
                'execution_time': getattr(context.result, 'execution_time', 0)
            }
            
            # Log to database
            self._log_to_database(query_info)
            
            # Keep in-memory for analysis
            self.queries.append(query_info)
    
    def _log_to_database(self, query_info):
        # Implementation for database logging
        pass

# Usage
db_audit = DatabaseAuditObserver()

@CallPyBack(observers=[db_audit])
def database_operation():
    return "query result"
</code></pre>
<h2>⚙️ Observer Configuration</h2>
<h3>Priority System</h3>
<p>Observers execute in priority order (highest first):</p>
<pre><code class="language-python">high_priority = MyObserver(priority=100)    # Executes first
medium_priority = MyObserver(priority=50)   # Executes second  
low_priority = MyObserver(priority=10)      # Executes last

@CallPyBack(observers=[low_priority, high_priority, medium_priority])
def prioritized_function():
    return "result"
</code></pre>
<h3>State Filtering</h3>
<p>Subscribe observers to specific execution states:</p>
<pre><code class="language-python"># Manual state registration
decorator = CallPyBack()

# Observer only for successful executions
decorator.add_observer(
    success_observer,
    states={ExecutionState.POST_SUCCESS}
)

# Observer for both success and failure
decorator.add_observer(
    completion_observer, 
    states={ExecutionState.POST_SUCCESS, ExecutionState.POST_FAILURE}
)

@decorator
def stateful_function():
    return "result"
</code></pre>
<h3>Error Isolation</h3>
<p>Observer errors are automatically isolated:</p>
<pre><code class="language-python">def failing_observer(context):
    raise RuntimeError("Observer error")

def working_observer(context):
    print("This observer still works!")

@CallPyBack(observers=[failing_observer, working_observer])
def resilient_function():
    return "result"  # Function succeeds despite observer failure
</code></pre>
<h2>🧵 Thread Safety</h2>
<h3>Concurrent Observer Manager</h3>
<p>CallPyBack uses thread-safe observer management:</p>
<pre><code class="language-python">from concurrent.futures import ThreadPoolExecutor
import threading

metrics = MetricsObserver()

@CallPyBack(observers=[metrics])
def concurrent_function(worker_id):
    time.sleep(0.01)  # Simulate work
    return f"Worker {worker_id} completed"

# Execute concurrently
with ThreadPoolExecutor(max_workers=10) as executor:
    futures = [
        executor.submit(concurrent_function, i) 
        for i in range(100)
    ]
    
    results = [f.result() for f in futures]

# All executions are safely tracked
print(f"Total executions: {metrics.get_metrics()['total_executions']}")
</code></pre>
<h3>Error Isolating Observer Manager</h3>
<p>Advanced error isolation with circuit breaker pattern:</p>
<pre><code class="language-python">from callpyback.management.observer_manager import ErrorIsolatingObserverManager

# Create decorator with error isolation
decorator = CallPyBack(max_observer_failures=3)

# Failing observer will be disabled after 3 failures
class FlakyObserver(BaseObserver):
    def __init__(self):
        super().__init__(priority=50, name="FlakyObserver")
        self.call_count = 0
    
    def update(self, context):
        self.call_count += 1
        if self.call_count % 2 == 0:  # Fail every other call
            raise RuntimeError("Flaky observer error")
        print(f"Observer call {self.call_count} succeeded")

flaky = FlakyObserver()
decorator.add_observer(flaky)

@decorator
def protected_function():
    return "result"

# Execute multiple times - observer gets disabled
for i in range(10):
    protected_function()
</code></pre>
<h2>📊 Monitoring and Debugging</h2>
<h3>Observer Metrics</h3>
<p>Track observer performance and health:</p>
<pre><code class="language-python"># Get observer statistics
decorator = CallPyBack()
metrics = decorator.get_metrics()

print(f"Active observers: {metrics['observer_count']}")

# Check observer manager state
manager = decorator._observer_manager
if hasattr(manager, '_disabled_observers'):
    print(f"Disabled observers: {len(manager._disabled_observers)}")
</code></pre>
<h3>Debug Observer</h3>
<p>Create observers for debugging and development:</p>
<pre><code class="language-python">class DebugObserver(BaseObserver):
    def __init__(self):
        super().__init__(priority=999, name="Debug")  # Highest priority
    
    def update(self, context):
        print(f"""
        🐛 DEBUG INFO:
        Function: {context.function_signature.name}
        State: {context.state.name}
        Arguments: {context.arguments}
        Success: {context.is_successful if context.result else 'N/A'}
        Timestamp: {context.timestamp}
        """)

# Enable debug mode
debug = DebugObserver()

@CallPyBack(observers=[debug])
def debugged_function(x, y):
    return x + y
</code></pre>
<h2>🎯 Best Practices</h2>
<h3>1. Observer Design</h3>
<ul>
<li><strong>Single Responsibility</strong>: Each observer should have one clear purpose</li>
<li><strong>Error Resilience</strong>: Handle exceptions gracefully within observers</li>
<li><strong>Minimal Overhead</strong>: Keep observer logic lightweight</li>
<li><strong>Thread Safety</strong>: Use locks when modifying shared state</li>
</ul>
<h3>2. Priority Assignment</h3>
<pre><code class="language-python"># Recommended priority ranges
CRITICAL_OBSERVERS = 900-999    # Security, audit logging
BUSINESS_OBSERVERS = 800-899    # Domain-specific logic  
MONITORING_OBSERVERS = 100-199  # Metrics, performance
DEBUG_OBSERVERS = 1-99          # Development, testing
</code></pre>
<h3>3. State Selection</h3>
<ul>
<li>Use <code>PRE_EXECUTION</code> for setup and validation</li>
<li>Use <code>POST_SUCCESS</code> for success-specific logic</li>
<li>Use <code>POST_FAILURE</code> for error handling and cleanup</li>
<li>Use <code>COMPLETED</code> for always-executing cleanup</li>
</ul>
<h3>4. Memory Management</h3>
<pre><code class="language-python"># Use weak references for large observer sets
from weakref import WeakSet

class LargeScaleObserver(BaseObserver):
    def __init__(self):
        super().__init__(priority=50, name="LargeScale")
        self.tracked_functions = WeakSet()  # Won't prevent GC
    
    def update(self, context):
        self.tracked_functions.add(context.function_signature.name)
</code></pre>
<h2>🔗 Related Documentation</h2>
<ul>
<li><a>State Machine</a> - Understanding execution flow</li>
<li><a>Built-in Observers</a> - Ready-to-use observer implementations</li>
<li><a>Custom Observers</a> - Building domain-specific monitors</li>
<li><a>Error Handling</a> - Exception management strategies</li>
<li><a>Performance Monitoring</a> - Production monitoring patterns</li>
</ul>
<hr>
<p><strong>Next</strong>: Learn about the <a>State Machine</a> that drives observer notifications.</p></body></html>