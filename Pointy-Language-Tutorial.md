Pointy Language is a powerful domain-specific language (DSL) designed for creating event-based workflows and pipeline orchestration. This tutorial will guide you from basic concepts to advanced features across all versions.

## Table of Contents

1. [Quick Start](#quick-start)
2. [Getting Started (v1.0.0)](#part-1-getting-started-v100)
3. [Advanced Features (v1.1.0)](#part-2-advanced-features-v110)
4. [Data Types & Variables (v1.1.1)](#part-3-data-types--variables-v111)
5. [Meta Events (v1.2.0)](#part-4-meta-events-v120)
   1. [Data Abstraction & Error Handling](#part-4.5-data-abstraction-&-error-handling)
6. [Namespace System](#namespace-system)
7. [Practical Guide](#part-5-practical-guide)
8. [Reference](#part-6-reference)
9. [Next Steps](#part-7-next-steps)

---

## Quick Start (30 Seconds)

Install Volnux:
```bash
pip install volnux

volnux startproject my_proj

cd my_proj

volnux startworkflow my_workflow
```

Update `my_workflow.pty`:
```pointy
@retries = $env.MAX_RETRIES ?? 3

FetchData[retry_attempts=$retries] -> 
ProcessData -> 
SaveResults
```

Run it:
```bash
volnux run my_workflow
```

Now let's learn the syntax in detail...

---

## Part 1: Getting Started (v1.0.0)

### What is Pointy Language?

Pointy Language allows you to define workflows using an intuitive arrow-based syntax. Think of it as a visual way to connect tasks together, similar to drawing a flowchart but in code.

### Your First Pipeline

Let's start with the simplest possible workflow:

```python
ReceiveOrder
```

This represents a single event called `ReceiveOrder`. An event is a unit of work - a task that needs to be executed.

### Sequential Execution

Connect events with the arrow operator `->` to execute them in sequence:

```python
ReceiveOrder -> ValidateInventory -> ProcessPayment -> FulfillOrder
```

What happens here:

1. `ReceiveOrder` executes first
2. Only if successful, `ValidateInventory` runs
3. Then `ProcessPayment`
4. Finally, `FulfillOrder`

If any step fails, the pipeline stops.

### Parallel Execution

Use the parallel operator `||` to run events at the same time:

```python
FetchUserData || FetchPreferences || FetchHistory
```

All three events start simultaneously and run in parallel.

### Result Piping

Pass data between events using the pipe operator `|->`:

```python
FetchUserData |-> ProcessUserData |-> SaveToDatabase
```

The output of `FetchUserData` becomes the input for `ProcessUserData`, and so on.

### Conditional Branching

Handle different outcomes with descriptors (numeric codes):

```python
ValidatePayment (
    0 -> LogError -> NotifyCustomer,
    1 -> ProcessOrder
)
```

- **Descriptor 0**: Failure path (error occurred)
- **Descriptor 1**: Success path (validation passed)
- **Descriptors 2-9**: Custom conditions you define

### Retry Mechanism

Add retry logic with the `*` operator:

```python
ConnectToDatabase * 3
```

This will retry up to 3 times if the connection fails.

You can also combine retry with conditional branching:

```python
ConnectToDatabase * 3 (
    0 -> UseCache -> NotifyAdmin,  # After all 3 retries failed
    1 -> ExecuteQuery              # Succeeded within 3 tries
)
```

### Combining Operators

Build complex workflows by combining operators:

```python
SubmitApplication -> 
ValidateInformation * 2 (
    0 -> RequestCorrections |-> NotifyApplicant,
    1 -> PerformCreditCheck (
        0 -> RejectApplication,
        1 -> ApproveApplication
    )
)
```

### Comments

Add comments to document your workflow:

```python
# Validate the order before processing
ValidateOrder -> ProcessOrder  # This step charges the customer
```

---

## Part 2: Advanced Features (v1.1.0)

### What Are Directives?

Directives are special configuration commands that control how the Pointy parser interprets and executes your workflow. Think of them as "settings" for your pipeline that you declare at the very beginning of your script.

Directives always:
- Start with the `@` symbol
- Must appear before any event expressions
- Affect the entire workflow globally

### Directive Syntax

The basic syntax for directives is:

```python
@directive_name:value
```

Examples:

```python
@mode: "DAG"
@recursive-depth:3000
```

### The Two Core Directives

#### 1. Mode Directive (@mode)

The mode directive tells Pointy how to interpret the structure of your workflow.

**Syntax:**

```python
@mode: "DAG"   # or
@mode: "CFG"
```

You can also use more intuitive aliases:

```python
@mode:"strict"      # Alias for DAG
@mode:"flexible"    # Alias for CFG
```

**DAG Mode**

DAG stands for "Directed Acyclic Graph" - fancy way of saying "no event reuse allowed."

```python
@mode: "DAG"

FetchData -> ProcessData -> SaveData -> SendNotification
```

What DAG mode prevents:

```python
@mode: "DAG"

A -> B (
    0 -> C,
    1 -> A  # ERROR! Cannot reuse event A
)
```

**CFG Mode (Default)**

CFG stands for "Control Flow Graph" - this mode allows event reuse within the workflow.

```python
@mode: "CFG"

InitCounter -> ProcessItem (
    0 -> Finalize,                    # Exit condition
    1 -> TransformItem -> IncCounter -> ProcessItem  # Reuse ProcessItem
)
```

**Important:** Event reuse does NOT create infinite loops. Each execution is discrete:

```python
@mode: "CFG"

# Retry pattern: FetchData can be reused
FetchData -> ValidateData (
    0 -> LogError -> FetchData,  # Try again
    1 -> ProcessData
)

# Executes: FetchData → ValidateData → (fail) → LogError → FetchData → (success) → ProcessData
# This is NOT an infinite loop - it executes each event once per path
```

**Choosing Between DAG and CFG:**

| Scenario | Recommended Mode | Why |
|----------|-----------------|-----|
| Data pipeline | DAG | Linear flow, no event reuse needed |
| ETL process | DAG | Sequential extract, transform, load |
| Polling with retries | CFG | Needs to reuse events until success |
| Batch processor with pagination | CFG | Loop through pages |
| Approval workflow | DAG | Linear approval chain |
| Game loop | CFG | Continuous state transitions |

#### 2. Recursive Depth Directive (@recursive-depth)

This directive controls how deep your workflow can nest before the parser gives up.

**NOTE:** This directive will be deprecated as the runtime algorithm has been changed to be iterative and hence does not require any recursion.

**Syntax:**

```python
@recursive-depth:number
```

Default: 1000 (implementation-specific)

**What Is Recursion Depth?**

Think of it as how many "levels deep" your workflow can go. Each time you nest conditionals or have events call other events, you go one level deeper.

**Example: Why You Might Need More Depth**

```python
@mode: "DAG"
@recursive-depth:3000

Level1 -> Level2 (
    0 -> ErrorPath1 -> ErrorPath2 -> ErrorPath3 -> ErrorPath4,
    1 -> Level3 (
        0 -> FallbackA -> FallbackB -> FallbackC,
        1 -> Level4 (
            0 -> Recovery1 -> Recovery2 -> Recovery3,
            1 -> Level5 -> Level6 (
                0 -> AltPath1 -> AltPath2,
                1 -> Level7 -> Level8 -> Level9 -> Level10
            )
        )
    )
)
```

**Production Workflow Example:**

```python
@mode: "DAG"
@recursive-depth:2500

# Production pipeline with extensive error handling
local::FetchOrders * 3
    -> pypi::ValidateOrders (
        0 -> local::LogValidationError -> github::NotifyTeam,
        1 -> pypi::EnrichOrderData || local::CalculateTaxes
             |-> github::GenerateInvoice (
                 0 -> local::RetryInvoiceGeneration * 2,
                 1 -> pypi::SendToCustomer -> local::UpdateDatabase
             )
    )
```

### Common Mistakes and How to Fix Them

#### ❌ Mistake 1: Putting Directives After Events

```python
# WRONG!
LoadData -> ProcessData

@mode: "DAG"  # ERROR: Directive must come first!
```

**✅ Fix:**

```python
@mode: "DAG"

LoadData -> ProcessData
```

#### ❌ Mistake 2: Using DAG Mode with Event Reuse

```python
@mode: "DAG"

# This will cause an error!
StartLoop -> ProcessItem (
    0 -> EndLoop,
    1 -> DoWork -> StartLoop  # ERROR: Event reuse in DAG mode!
)
```

**✅ Fix:**

```python
@mode: "CFG"  # Use CFG mode for event reuse

StartLoop -> ProcessItem (
    0 -> EndLoop,
    1 -> DoWork -> StartLoop  # OK in CFG mode
)
```

#### ❌ Mistake 3: Specifying the Same Directive Twice

```python
@mode: "DAG"
@recursive-depth:2000
@mode:"CFG"  # WARNING: Duplicate directive!
```

What happens: The last value wins (CFG), but you'll get a warning.

**✅ Fix:** Specify each directive only once.

#### ❌ Mistake 4: Invalid Mode Values

```python
@mode:"GRAPH"  # ERROR: Invalid mode value!
```

**✅ Fix:** Use only "DAG", "CFG", "strict", or "flexible".

### Event Attributes

Attributes configure how events execute. They're specified in square brackets:

```python
ProcessData[retry_attempts=3, executor="ThreadPoolExecutor"]
```

#### Standard Attributes

**1. Executor Selection**

Choose how events run:

```python
# Run in a thread pool
A[executor="ThreadPoolExecutor"]

# Run in a separate process
B[executor="ProcessExecutor"]

# Run via XML-RPC
C[executor="XMLRPCExecutor"]
```

**2. Retry Configuration**

```python
UnreliableService[retry_attempts=5]
```

**3. Executor Configuration**

Pass configuration to the executor:

```python
RemoteService[
    executor="XMLRPCExecutor",
    executor_config="{'host':'localhost', 'port':8090}"
]
```

**4. Execution Evaluation State**

Control success/failure evaluation:

```python
ProcessBatch[result_evaluation_strategy="ALL_MUST_SUCCEED"]
```

Options:
- `ALL_MUST_SUCCEED` (default)
- `ANY_MUST_SUCCEED`
- `MAJORITY_MUST_SUCCEED`
- `NO_FAILURES_ALLOWED`

### Grouped Execution

Group events to share attributes using curly braces `{}`:

```python
{LoadData -> ProcessData -> SaveData}[
    retry_attempts=3,
    executor="ThreadPoolExecutor"
]
```

All three events inherit `retry_attempts=3` and use `ThreadPoolExecutor`.

**What Does Grouping Do?**

Grouping creates a **sub-engine** with shared execution context:

```python
# These share a ThreadPool instance (sub-engine)
{A -> B -> C}[executor="ThreadPoolExecutor"]

# These each get their own executor instance
A[executor="ThreadPoolExecutor"] -> 
B[executor="ThreadPoolExecutor"] -> 
C[executor="ThreadPoolExecutor"]
```

### Execution Chains

Events connected by `->` within `{}` share the same execution context:

```python
# These run in the same context
{A -> B -> C}[executor="ThreadPoolExecutor"]

# These run in separate contexts
A -> B -> C
```

### Broadcast-Sink Pattern

Combine sequential and parallel execution:

```python
A -> B || C -> D
```

Execution flow:

1. `A` executes
2. `B` and `C` execute in parallel
3. `D` waits for both `B` and `C` to complete
4. `D` executes

### Parallel Chains

Different chains can run in parallel:

```python
{A -> B}[retry_attempts=3] || {C -> D}[retry_attempts=1]
```

### Complex Example

```python
Initialize -> 
{DataProcessing -> Validation}[retry_attempts=3] || 
{LogSetup -> MonitoringSetup}[executor="XMLRPCExecutor"] -> 
Finalize[retry_attempts=1]
```

---

## Part 3: Data Types & Variables (v1.1.1)

### Scalar Types

#### Integers

```python
@count = 42
@negative = -17
```

#### Floats

```python
@pi = 3.14159
@rate = 2.5
```

#### Booleans

```python
@enabled = true
@debug_mode = false
```

#### Strings

```python
@service_name = "UserAuthentication"
@environment = "production"
```

### Collection Types

#### Lists

```python
@numbers = [1, 2, 3, 4, 5]
@names = ["Alice", "Bob", "Charlie"]
@mixed = [1, "text", true, 3.14]
```

#### Maps (Dictionaries)

```python
@config = {
    "host": "localhost",
    "port": 8080,
    "ssl": true
}

@user = {
    "name": "John",
    "age": 30,
    "active": true
}
```

#### Nested Structures

```python
@database_config = {
    "primary": {
        "host": "db1.example.com",
        "port": 5432
    },
    "replica": {
        "host": "db2.example.com",
        "port": 5432
    },
    "pool_size": 10
}
```

### Variable Declaration

Declare variables with `@`:

```python
@retries = 4
@timeout = 30.5
@debug = true
@service = "DataProcessor"
```

### Variable References

Reference variables with `$`:

```python
@max_retries = 3
@delay = 1.5

FetchData[retry_attempts=$max_retries, delay=$delay]
```

### Variable Assignment

Copy values between variables:

```python
@original = 10
@copy = $original
@backup = $copy
```

**Evaluation Order:**

Variables are evaluated in **declaration order**. Later variables can reference earlier ones, but circular references are not allowed:

```python
@a = 5
@b = $a + 10  # Error: Cannot perform arithmetic
@c = $b       # OK: References earlier variable

# ❌ Circular reference - Not allowed
@x = $y
@y = $x
```

### Environment Variables

Access environment variables using the `$env` namespace:

```python
@api_key = $env.API_KEY
@max_retries = $env.MAX_RETRIES
@debug_mode = $env.DEBUG
@database_url = $env.DATABASE_URL
```

Environment variables are resolved at workflow execution time by the Volnux runtime.

**Example:**

```python
@timeout = $env.SERVICE_TIMEOUT
@retries = $env.MAX_RETRIES

CallExternalService[
    timeout=$timeout,
    retry_attempts=$retries
]
```

### Null Coalescing Operator

Provide defaults for potentially undefined variables using `??`:

```python
# If TIMEOUT is undefined, use 30
@timeout = $env.TIMEOUT ?? 30

# Chain multiple fallbacks
@host = $env.PRIMARY_HOST ?? $env.SECONDARY_HOST ?? "localhost"

# With other variables
@retries = $env.MAX_RETRIES ?? $default_retries ?? 3
```

**Practical Example:**

```python
@api_timeout = $env.API_TIMEOUT ?? 30.0
@max_retries = $env.MAX_RETRIES ?? 3
@enable_cache = $env.ENABLE_CACHE ?? true
@log_level = $env.LOG_LEVEL ?? "INFO"

CallExternalAPI[
    timeout=$api_timeout,
    retry_attempts=$max_retries,
    use_cache=$enable_cache,
    log_level=$log_level
]
```

### Ternary Expressions

Conditional assignment based on comparisons:

```python
# Basic ternary
@retries = $env.ENABLE_RETRIES == "true" ? 5 : 0

# With null check
@timeout = $env.TIMEOUT == NULL ? 30 : $env.TIMEOUT

# Comparing numbers
@batch_size = $env.LOAD_LEVEL == "high" ? 100 : 10
```

**More Examples:**

```python
@environment = $env.DEPLOY_ENV ?? "development"
@workers = $environment == "production" ? 16 : 4
@cache_enabled = $environment == "production" ? true : false

ProcessData[
    worker_count=$workers,
    enable_cache=$cache_enabled
]
```

### Comparison Operators

Available operators for ternary expressions:

- `==` - Equal to
- `!=` - Not equal to
- `>` - Greater than
- `<` - Less than
- `>=` - Greater than or equal
- `<=` - Less than or equal

**Examples:**

```python
@cpu_count = $env.CPU_COUNT ?? 4
@workers = $cpu_count > 8 ? 16 : 4
@use_cache = $env.CACHE_SIZE >= 1000 ? true : false
@priority = $env.QUEUE_SIZE < 100 ? "low" : "high"
```

### Expression Limitations

Pointy is designed for workflow orchestration, not computation. Complex logic belongs in events.

**What You CANNOT Do:**

```pointy
# ❌ Cannot do arithmetic on variables
@total = $count + 10  # Not supported
@result = $a * $b     # Not supported

# ❌ Cannot call functions
@uppercase = uppercase($name)  # Not supported
@length = len($list)           # Not supported

# ❌ Cannot do complex boolean logic
@result = $a > 5 && $b < 10   # Not supported
@flag = !$enabled             # Not supported

# ❌ Cannot concatenate strings
@full_name = $first + " " + $last  # Not supported
```

**What You CAN Do:**

```pointy
# ✅ Simple comparisons
@is_production = $env.ENV == "production" ? true : false

# ✅ Null coalescing with multiple fallbacks
@value = $env.VAR1 ?? $env.VAR2 ?? $default ?? 0

# ✅ Nested ternary (use sparingly)
@level = $env.ENV == "prod" ? "high" : ($env.ENV == "staging" ? "medium" : "low")
```

**Rationale:** Pointy focuses on workflow orchestration. For complex data transformations or calculations, implement them in your event code.

### Variable Scope

Variables have two scopes: **global** and **local**.

#### Global Variables

Variables declared outside event attributes are **global** and accessible everywhere:

```python
# Global variables
@global_retries = 3
@global_timeout = 30
@global_executor = "ThreadPoolExecutor"

# Accessible in all events
FetchData[retry_attempts=$global_retries, timeout=$global_timeout]
ProcessData[retry_attempts=$global_retries, executor=$global_executor]
SaveData[timeout=$global_timeout]
```

#### Local Attributes

Attributes defined within `[]` are **local** to that event and cannot be referenced elsewhere:

```python
@global_retries = 3

FetchData[
    retry_attempts=$global_retries,
    buffer_size=1024  # Local to FetchData
]

ProcessData[
    retry_attempts=$global_retries,
    buffer_size=2048,  # Different local value, no conflict
    chunk_size=512     # Local to ProcessData
]

# ❌ Cannot reference local attributes
SaveData[size=$buffer_size]  # Error: buffer_size is not a global variable
```

#### Variable Mutability

All variables in Pointy are **read-only** (immutable):

```python
@counter = 0

# ❌ Events cannot modify variables
IncrementCounter  # Cannot change @counter from within event

# ❌ Cannot reassign variables
@counter = $counter + 1  # Not supported
```

**Rationale:** Immutability prevents race conditions and makes workflows predictable and easier to debug.

### Practical Examples

**Configuration with Fallbacks:**

```python
@api_timeout = $env.API_TIMEOUT ?? 30.0
@max_retries = $env.MAX_RETRIES ?? 3
@enable_cache = $env.ENABLE_CACHE ?? true

CallExternalAPI[
    timeout=$api_timeout,
    retry_attempts=$max_retries,
    use_cache=$enable_cache
]
```

**Environment-Specific Behaviour:**

```python
@environment = $env.DEPLOY_ENV ?? "development"
@batch_size = $environment == "production" ? 1000 : 10
@log_level = $environment == "production" ? "WARNING" : "DEBUG"
@workers = $environment == "production" ? 16 : 4

ProcessData[
    batch_size=$batch_size,
    log_level=$log_level,
    worker_count=$workers
]
```

**Safe Null Handling:**

```python
# ❌ Avoid this - will fail if undefined
@timeout = $env.TIMEOUT  

# ✅ Do this - safe with default
@timeout = $env.TIMEOUT ?? 30

# ✅ Or this - explicit null check
@timeout = $env.TIMEOUT == NULL ? 30 : $env.TIMEOUT
```

**Complex Configuration:**

```python
@env_name = $env.ENVIRONMENT ?? "dev"
@is_prod = $env_name == "production" ? true : false
@is_staging = $env_name == "staging" ? true : false

@db_pool_size = $is_prod ? 50 : ($is_staging ? 20 : 5)
@cache_ttl = $is_prod ? 3600 : 300
@rate_limit = $is_prod ? 1000 : 100

{
    ConnectDatabase[pool_size=$db_pool_size] ->
    SetupCache[ttl=$cache_ttl] ->
    ConfigureRateLimit[limit=$rate_limit]
}[executor="ThreadPoolExecutor"]
```

### Using Variables in Workflows

```python
@batch_size = 50
@retry_count = 3
@executor_type = "ThreadPoolExecutor"

{
    LoadData -> 
    ProcessData -> 
    SaveData
}[
    batch_size=$batch_size,
    retry_attempts=$retry_count,
    executor=$executor_type
]
```

### Variable Naming Rules

**Valid names:**
- `retries`
- `TIMEOUT_VALUE`
- `_global_config`
- `server1_url`
- `isActive`

**Invalid names:**
- `1variable` (starts with a number)
- `my-variable` (contains hyphen)
- `config.timeout` (contains dot)

---

## Part 4: Meta Events (v1.2.0)

Meta Events are powerful abstractions for dynamic, data-driven workflows. They allow you to process collections of data with familiar functional programming patterns.

### What are Meta Events?

A Meta Event wraps a Template Event and executes it multiple times based on input data. Think of it as a loop or map operation, but declarative.

**Syntax:**

```python
MODE<TemplateEvent>[attributes]
```

**Key Concept:** Meta Events are **mini-orchestrators** that follow a monadic design:

```
Collection → [Meta Event + Template] → Collection → [Next Meta Event]
```

Each Meta Event:
1. Takes a collection as input
2. Applies a Template Event to items in the collection
3. Outputs a (potentially transformed) collection
4. Passes it to the next stage

This is why **nested Meta Events are not allowed** - it would be semantically ambiguous:

```python
# ❌ Invalid - What would this even mean?
MAP<FILTER<ProcessItem>>  # Filter what? The item or items within?

# ✅ Valid - Clear sequential composition
MAP<Transform> |-> FILTER<Validate>
```

### MAP Mode

Execute a Template Event for each item in a collection:

```python
@items = [1, 2, 3, 4, 5]

LoadItems[items=$items] |-> MAP<ProcessItem> |-> SaveResults
```

**What happens:**
1. `ProcessItem` runs 5 times (once per item)
2. Each execution gets one item as input
3. Results are collected into a list
4. The output list is passed to `SaveResults`

**With attributes:**

```python
MAP<ProcessItem>[
    batch_size=10,
    concurrent=true,
    retry_attempts=3
]
```

### FILTER Mode

Keep only items that match a condition:

```python
@users = [
    {"name": "Alice", "age": 25},
    {"name": "Bob", "age": 17},
    {"name": "Charlie", "age": 30}
]

LoadUsers |-> FILTER<IsAdult> |-> ProcessAdults
```

**What happens:**
1. `IsAdult` runs for each user
2. Returns descriptor `1` (include) or `0` (exclude)
3. Output contains only users where `IsAdult` returned `1`
4. Filtered list is passed to `ProcessAdults`

### REDUCE Mode

Combine all items into a single result:

```python
@numbers = [1, 2, 3, 4, 5]

REDUCE<Sum>[initial_value=0, collection=$numbers] -> DisplayTotal
```

**What happens:**
1. Start with `initial_value` (0)
2. Process first item: 0 + 1 = 1
3. Process second item: 1 + 2 = 3
4. Process third item: 3 + 3 = 6
5. Continue until final result: 15
6. Single result (15) is passed to `DisplayTotal`

### FOREACH Mode

Execute for side effects without changing the data:

```python
@users = [{"id": 1}, {"id": 2}, {"id": 3}]

LoadUsers[collection=$users] |-> FOREACH<SendNotification> |-> LogCompletion
```

**What happens:**
1. `SendNotification` runs for each user
2. Results are ignored
3. Original users list passes through unchanged
4. Useful for logging, notifications, updates

### FLATMAP Mode

Transform items and flatten nested results:

```python
@categories = ["electronics", "books", "clothing"]

LoadCategories[collection=$categories] |-> 
FLATMAP<FetchProductsInCategory> |-> 
ProcessAllProducts
```

**What happens:**
1. `FetchProductsInCategory` returns a list for each category
2. All lists are flattened into a single list
3. Example: `[[prod1, prod2], [prod3], [prod4, prod5]]` → `[prod1, prod2, prod3, prod4, prod5]`
4. Flattened list is passed to `ProcessAllProducts`

### FANOUT Mode

Broadcast the same input to N instances:

```python
@request = {"data": "payload"}

PrepareRequest[request=$request] |-> 
FANOUT<SendToReplica>[count=3, concurrent=true] -> 
AggregateResponses
```

**What happens:**
1. Same request sent to 3 replica instances
2. All execute in parallel (if `concurrent=true`)
3. Results collected from all instances
4. All results passed to `AggregateResponses`

**Example:** Send to 3 different replicas:
```pointy
# Sends to:
# - replica instance 1
# - replica instance 2  
# - replica instance 3
FANOUT<SendToReplica>[count=3]
```

### Passing Collections to Meta Events

There are three ways to pass collections to Meta Events:

**Option 1: Pipe from previous event**

```python
LoadUsers |-> MAP<ProcessUser> |-> SaveResults
```

**Option 2: Explicit collection attribute**

```python
@users = [{"id": 1}, {"id": 2}]

MAP<ProcessUser>[collection=$users]
```

**Option 3: Both (collection attribute overrides piped input)**

```python
@explicit_users = [{"id": 99}]

LoadUsers |-> MAP<ProcessUser>[collection=$explicit_users]
# Uses $explicit_users, not output from LoadUsers
```

**Precedence:** Explicit `collection` attribute takes priority over piped input.

### Meta Event Attributes

Meta Events support two levels of attributes:

#### Meta-Level Attributes (Control the Meta Event)

- `batch_size`: Items per batch
- `concurrent`: Enable parallel execution
- `max_concurrency`: Max parallel tasks
- `count`: Number of instances (FANOUT only)
- `initial_value`: Starting value (REDUCE only)
- `collection`: Collection of items to process
- `partial_success`: Allow partial failures (default: `false`)
- `concurrent`: Execute tasks in parallel (default: True)
- `concurrency_mode`: Mode of concurrent execution (thread, process)
- `max_workers`: Maximum parallel executions (default: 4)

#### Template-Level Attributes (Inherited by instances)

- `retry_attempts`: Retry count per instance
- `executor`: Executor type
- `stop_condition`: The condition under which the workflow should stop
- `bypass_event_checks`: Check skip condition if it is met, skip the event (default: false)
- `result_evaluation_strategy`: The strategy to use for task result evaluation

**Example:**

```pointy
MAP<ProcessItem>[
    batch_size=10,                    # Meta-level
    concurrent=true,                  # Meta-level
    retry_attempts=3,                 # Template-level (inherited by each ProcessItem)
    executor="ThreadPoolExecutor",    # Template-level (inherited by each ProcessItem)
]
```

### Chaining Meta Events

Combine multiple Meta Events in sequence:

```python
LoadData |-> 
MAP<Parse> |-> 
FILTER<Validate> |-> 
REDUCE<Aggregate> -> 
PublishResults
```

**Flow:**
1. `LoadData` returns a collection
2. `MAP<Parse>` transforms each item
3. `FILTER<Validate>` keeps only valid items
4. `REDUCE<Aggregate>` combines into single result
5. `PublishResults` receives the final result

### Error Handling with Meta Events

Control how failures are handled:

```python
MAP<ProcessItem>[partial_success=true, retry_attempts=3] (
    0 -> HandleErrors,     # Some or all items failed
    1 -> SaveResults       # All items succeeded
)
```

**Options:**

- `partial_success=false` (default): Fail if **any** item fails
- `partial_success=true`: Succeed with partial results, even if some items fail

**Example with detailed error handling:**

```pointy
@items = [1, 2, 3, 4, 5]

LoadItems[items=$items] |->
MAP<ProcessItem>[
    concurrent=true,
    partial_success=true,
    retry_attempts=2
] (
    0 -> LogFailures -> NotifyAdmin,
    1 -> ValidateResults -> SaveToDatabase
)
```

### Important Restrictions

**No Nested Meta Events:**

```python
# ❌ INVALID - Cannot nest Meta Events
MAP<FILTER<ProcessItem>>

# ✅ VALID - Use sequential composition
MAP<Transform> |-> FILTER<Validate>
```

**Reason:** Meta Events follow a monadic design where each Meta Event:
- Takes a collection
- Applies a template to items
- Returns a collection

Nesting would create ambiguity: should the inner Meta Event operate on the whole item or items within the item?

### Complex Example

```python
@batch_size = 50
@retry_count = 3

# ETL Pipeline
FetchRawData |->
MAP<ParseRecord>[
    batch_size=$batch_size,
    concurrent=true,
    retry_attempts=$retry_count
] (
    0 -> LogParseErrors -> NotifyDataTeam,
    1 -> FILTER<ValidateSchema>[concurrent=true] |->
         MAP<TransformToTargetFormat>[concurrent=true] |->
         REDUCE<BatchInsert>[batch_size=100] (
             0 -> RollbackChanges -> AlertAdmin,
             1 -> CommitTransaction -> SendSuccessNotification
         )
)
```

---

## Namespace System

Differentiate events from different sources using the namespace syntax:

```python
namespace::EventName
```

### Supported Namespaces

**local** - Local project (default)
```pointy
local::ValidateInput -> local::ProcessLocally
```

**pypi** - Python Package Index
```python
pypi::LoadData -> pypi::ProcessData
```

**github** - GitHub repositories
```python
github::FetchConfig -> github::ApplyConfig
```

**Custom registries** - Your organisation's event registry

### Using Namespaces

```python
# Load from PyPI package
pypi::LoadData -> pypi::ProcessData

# Load from GitHub repo
github::FetchConfig -> github::ApplyConfig

# Load from local project (default)
local::ValidateInput -> ProcessLocally  # 'local::' is implicit

# Mixed sources
pypi::FetchUserData || github::FetchPreferences || local::FetchHistory
```

### Why Use Namespaces?

**Clarity:**
```python
# ✅ Good - Explicit sources
pypi::StandardProcessor -> local::CustomValidator -> github::SharedUtility

# ❌ Risky - Ambiguous sources
StandardProcessor -> CustomValidator -> SharedUtility
```

**Reusability:**
- Pull standard events from PyPI packages
- Share team events via GitHub
- Override with local implementations when needed

**Example:**

```python
@retries = $env.MAX_RETRIES ?? 3

# Use standard validation from PyPI
pypi::ValidateEmail[retry_attempts=$retries] ->

# Use custom business logic locally
local::ApplyBusinessRules ->

# Use shared utility from GitHub
github::SendNotification
```

## Part 4.5: Data Abstraction & Error Handling

### The Unified Data Model

Volnux provides a **queryset-like abstraction** for all data flowing through Pointy workflows, whether it's success data or error data.

#### What Is a Queryset?

Similar to Django's ORM querysets, Volnux querysets provide:
- **Filtering**: Select subsets of data
- **Mapping**: Transform items
- **Aggregation**: Combine data
- **Lazy evaluation**: Operations are optimized

#### Success Data as Querysets
```pointy
FetchUsers |->           # Returns UserQuerySet
FilterActive |->         # Event filters the queryset  
MAP<Transform> |->       # Meta Event works on queryset
SaveResults
```

#### Error Data as Querysets

Errors are **also** querysets, enabling powerful error handling:
```pointy
ProcessBatch (
    0 |-> FilterRetryable |->    # Filter error queryset
          MAP<RetryItem>,         # Retry filtered errors
    1 -> Continue
)
```

### Working with Querysets in Events
```python
from volnux import Event

class FilterCriticalErrors(Event):
    def process(self, *args, **kwargs):
        # Filter errors by type
        critical = self.previous_result.filter(content__severity="critical")
        
        # Chain filters
        recent_critical = (
            critical
            .filter(timestamp__gte=datetime.now() - timedelta(hours=1))
        )
        
        return True, recent_critical
```

### Queryset Methods

| Method | Example | Description |
|--------|---------|-------------|
| `filter()` | `qs.filter(type="TimeoutError")` | Keep matching items |
| `first()` | `qs.first()` | Get first item |
| `all()` | `qs.all()` | Get all items |

### Advanced Error Handling Patterns

#### Pattern 1: Error Classification and Routing
```pointy
MAP<ProcessItem>[partial_success=true] (
    0 |-> ClassifyErrors (
        0 |-> HandleTimeout -> RetryWithBackoff,
        1 |-> HandleAuth -> RefreshToken -> Retry,
        2 |-> HandleRateLimit -> WaitAndRetry,
        3 |-> HandleFatal -> LogAndFail
    ),
    1 -> ValidateResults -> Commit
)
```
```python
class ClassifyErrors(Event):
    def process(self, *args, **kwargs):
        timeout_error_qs = self.previous_results.filter(type="TimeoutError")
        auth_error_qs = self.previous_results.filter(type="AuthError")
        if not timeout_error_qs.is_empty():
            self.goto(descriptor=0, result=timeout_error_qs.content)
        elif not auth_error_qs.is_empty():
            self.goto(descriptor=1, result=auth_error_qs.content)
        # ... etc
```

#### Pattern 2: Intelligent Retry with Limits
```pointy
@max_retries = 3

MAP<ProcessOrder>[partial_success=true] (
    0 |-> 
    FILTER<IsTransient> |->
    FILTER<BelowRetryLimit>[max=$max_retries] |->
    MAP<IncrementRetryCount> |->
    MAP<ProcessOrder>,
    1 -> CommitSuccessful
)
```

#### Pattern 3: Error Aggregation and Analysis
```pointy
MAP<ProcessBatch>[partial_success=true] (
    0 |-> 
    MAP<EnrichErrorContext> |->
    REDUCE<GroupByErrorType> |->
    MAP<CalculateErrorRate> |->
    FILTER<ExceedsThreshold> (
        0 -> ContinueMonitoring,
        1 -> TriggerAlert -> PageOnCall
    ),
    1 -> ProcessSuccess
)
```

### Combining Success and Error Handling
```pointy
ProcessOrders |->
MAP<ValidateOrder>[partial_success=true] (
    # Handle errors
    0 |-> 
    MAP<ExtractOrderId> |->
    FOREACH<MarkAsFailed> |->
    REDUCE<CountFailures> |->
    NotifyIfThresholdExceeded,
    
    # Handle successes  
    1 |->
    MAP<ChargePayment>[partial_success=true] (
        0 |-> HandlePaymentFailures,
        1 |-> FulfillOrders
    )
)
```

### Best Practices

**1. Always use `|->` when you need error details:**
```pointy
# ❌ Error details lost
ProcessData (0 -> LogError)

# ✅ Error available for inspection  
ProcessData (0 |-> InspectError -> TakeAction)
```

**2. Filter early, process less:**
```pointy
# ✅ Good - filter first
MAP<Process>[partial_success=true] (
    0 |-> FILTER<IsRetryable> |-> MAP<Retry>
)

# ❌ Less efficient - processes all errors
MAP<Process>[partial_success=true] (
    0 |-> MAP<AttemptRetry>  # Processes non-retryable too
)
```

**3. Use Meta Events for error collections:**
```pointy
# ✅ Good - declarative
ProcessBatch (
    0 |-> FILTER<Critical> |-> FOREACH<Alert>
)

# ❌ More complex - custom event logic
ProcessBatch (
    0 |-> CustomErrorHandler  # Has to iterate manually
)
```

---

## Part 5: Practical Guide

### Real-World Examples

#### Example 1: E-Commerce Order Processing

```python
# Order processing with payment validation
@retry_count = 3
@timeout = 30.0

ReceiveOrder ->
ValidateOrder[timeout=$timeout] (
    0 -> LogInvalidOrder -> NotifyCustomer,
    1 -> CheckInventory (
        0 -> SendOutOfStockNotice,
        1 -> ProcessPayment[retry_attempts=$retry_count] (
            0 -> RefundIfNeeded -> NotifyPaymentFailed,
            1 -> ReserveInventory -> 
                 ShipOrder || GenerateInvoice || UpdateAnalytics ->
                 SendConfirmationEmail
        )
    )
)
```

#### Example 2: Data Processing Pipeline

```python
@workers = 10
@batch = 100

# ETL with parallel processing
ExtractFromDatabase |->
MAP<CleanRecord>[
    concurrent=true,
    max_concurrency=$workers,
    batch_size=$batch
] |->
FILTER<ValidateSchema> |->
MAP<EnrichWithExternalData>[concurrent=true] |->
REDUCE<AggregateByCategory> ->
LoadToDataWarehouse (
    0 -> RollbackTransaction -> AlertDataTeam,
    1 -> CommitAndNotify
)
```

#### Example 3: Microservice Orchestration

```python
@service_timeout = 5.0

# User registration across services
ValidateRegistration ->
{
    CreateUserAccount[timeout=$service_timeout] ||
    SetupUserProfile[timeout=$service_timeout] ||
    InitializePreferences[timeout=$service_timeout]
}[
    executor="ThreadPoolExecutor",
    retry_attempts=2
] (
    0 -> RollbackAll -> SendErrorEmail,
    1 -> GenerateWelcomeEmail || 
         SendWelcomeSMS || 
         CreateOnboardingTask ->
         ScheduleFollowUp
)
```

#### Example 4: Batch Notification System

```python
@recipients = [
    {"email": "alice@example.com", "name": "Alice"},
    {"email": "bob@example.com", "name": "Bob"},
    {"email": "charlie@example.com", "name": "Charlie"}
]

LoadRecipients[recipients=$recipients] |->
FILTER<HasValidEmail>[concurrent=true] |->
MAP<PersonalizeMessage>[concurrent=true] |->
FOREACH<SendEmail>[
    concurrent=true,
    continue_on_error=true,
    max_concurrency=5
] |->
LogResults
```

#### Example 5: Multi-Source Data Aggregation

```python
# Fetch from different sources and aggregate
{
    FetchFromDatabase |-> MAP<ParseDBRecord>
} ||
{
    FetchFromAPI * 3 |-> MAP<ParseAPIResponse>
} ||
{
    FetchFromCache |-> FILTER<IsFresh>
} |->
REDUCE<MergeDataSources> ->
ValidateCompleteness (
    0 -> FetchMissingData -> RetryAggregation,
    1 -> CacheResults -> ServeToClient
)
```

#### Example 6: Machine Learning Pipeline

```python
@train_split = 0.8
@epochs = 10

LoadDataset |->
FILTER<RemoveOutliers> |->
MAP<NormalizeFeatures>[concurrent=true] ->
SplitTrainTest[split_ratio=$train_split] ->
{
    TrainModel[epochs=$epochs] ->
    ValidateModel (
        0 -> TuneHyperparameters -> TrainModel,
        1 -> SaveModel
    )
} ||
{
    GenerateReport ->
    VisualizeResults
} ->
DeployModel
```

#### Example 7: Approval Workflow

```python
@approval_timeout = 86400  # 24 hours

SubmitRequest ->
AutoValidate (
    0 -> RejectImmediately,
    1 -> RequiresApproval (
        0 -> SendToSupervisor[timeout=$approval_timeout] (
            0 -> EscalateToManager,
            1 -> ApproveRequest,
            3 -> RequestMoreInfo |-> NotifySubmitter
        ),
        1 -> AutoApprove
    )
) ->
ExecuteApprovedAction ||
LogApproval ||
NotifyStakeholders
```

### Best Practices

#### 1. Use Descriptive Event Names

```python
# ✅ Good
ValidateCustomerCreditCard -> ChargeCustomerAccount

# ❌ Bad
Validate -> Charge
```

#### 2. Handle Errors Explicitly

```python
# ✅ Good - Explicit error handling
ProcessPayment (
    0 -> LogPaymentError -> NotifyCustomer,
    1 -> FulfillOrder
)

# ❌ Bad - No error handling
ProcessPayment -> FulfillOrder
```

#### 3. Use Variables for Configuration

```python
# ✅ Good - Configurable
@retries = $env.MAX_RETRIES ?? 3
@timeout = $env.TIMEOUT ?? 30.0
ProcessData[retry_attempts=$retries, timeout=$timeout]

# ❌ Bad - Hardcoded
ProcessData[retry_attempts=3, timeout=30.0]
```

#### 4. Group Related Operations

```python
# ✅ Good - Grouped context
{LoadData -> ProcessData -> SaveData}[
    executor="ThreadPoolExecutor",
    retry_attempts=2
]

# ❌ Bad - Repeated attributes
LoadData[executor="ThreadPoolExecutor", retry_attempts=2] ->
ProcessData[executor="ThreadPoolExecutor", retry_attempts=2] ->
SaveData[executor="ThreadPoolExecutor", retry_attempts=2]
```

#### 5. Add Comments for Complex Logic

```python
# Validate user input before processing
ValidateInput -> 

# Process in parallel for better performance
ProcessTypeA || ProcessTypeB || ProcessTypeC ->

# Aggregate results and commit transaction
AggregateResults -> CommitTransaction
```

#### 6. Use Appropriate Meta Events

```python
# ✅ Good - Use FOREACH for side effects
LoadUsers |-> FOREACH<SendNotification> |-> ContinueFlow

# ❌ Bad - Use MAP when results aren't needed
LoadUsers |-> MAP<SendNotification> |-> ContinueFlow
```

#### 7. Leverage Namespaces

```python
# ✅ Good - Explicit sources
pypi::StandardProcessor -> local::CustomValidator -> github::SharedUtility

# ❌ Risky - Ambiguous sources
StandardProcessor -> CustomValidator -> SharedUtility
```

#### 8. Use Null Coalescing for Safety

```python
# ✅ Good - Safe with defaults
@timeout = $env.TIMEOUT ?? 30
@retries = $env.MAX_RETRIES ?? 3

# ❌ Risky - May fail if undefined
@timeout = $env.TIMEOUT
@retries = $env.MAX_RETRIES
```

### Common Patterns

#### Pattern 1: Circuit Breaker

```python
CallExternalService[
    circuit_breaker_threshold=0.5,
    circuit_breaker_window=100
] (
    0 -> UseCache -> NotifyCircuitOpen,
    1 -> ProcessResponse
)
```

#### Pattern 2: Graceful Degradation

```python
FetchFromPrimary (
    0 -> FetchFromBackup (
        0 -> UseStaleCache,
        1 -> ContinueFlow
    ),
    1 -> ContinueFlow
)
```

#### Pattern 3: Scatter-Gather

```python
SplitRequest ->
ServiceA || ServiceB || ServiceC ->
AggregateResponses
```

#### Pattern 4: Saga Pattern (Distributed Transaction)

```python
Step1 (
    0 -> CompensateStep1,
    1 -> Step2 (
        0 -> CompensateStep2 -> CompensateStep1,
        1 -> Step3 (
            0 -> CompensateStep3 -> CompensateStep2 -> CompensateStep1,
            1 -> Complete
        )
    )
)
```

#### Pattern 5: Retry with Exponential Backoff

```python
@base_delay = 1.0

CallUnreliableService * 3 [
    retry_delay=$base_delay,
    backoff_strategy="exponential"
] (
    0 -> NotifyFailure,
    1 -> ProcessResponse
)
```

### Debugging Tips

#### 1. Start Simple

Test individual events before building complex pipelines:

```python
# Test event in isolation
ProcessData

# Then add complexity
LoadData -> ProcessData

# Then add error handling
LoadData -> ProcessData (
    0 -> HandleError,
    1 -> Continue
)
```

#### 2. Test with Small Batches

```python
# During development
MAP<ProcessItem>[batch_size=1, concurrent=false]

# In production
MAP<ProcessItem>[batch_size=100, concurrent=true]
```

#### 3. Use Descriptive Variable Names

```python
# ✅ Good
@api_timeout_seconds = 30
@max_retry_attempts = 3

# ❌ Bad
@t = 30
@r = 3
```

#### 4. Add Strategic Comments

```python
# Step 1: Validate incoming data
ValidateInput ->

# Step 2: Process in parallel (CPU-bound)
{TransformA || TransformB || TransformC}[executor="ProcessExecutor"] ->

# Step 3: Aggregate and persist
AggregateResults -> SaveToDatabase
```

### Common Pitfalls

#### ❌ Pitfall 1: Trying to mutate variables in events

```python
@counter = 0
IncrementCounter  # Cannot modify @counter from event
```

**Why:** Variables are immutable configuration, not state.

#### ❌ Pitfall 2: Expecting infinite loops with CFG mode

```python
@mode: "CFG"
A -> B -> A  # Executes A→B→A once, not infinite loop
```

**Why:** Each execution is discrete; no automatic cycling.

#### ❌ Pitfall 3: Nesting Meta Events

```python
MAP<FILTER<Process>>  # Invalid
```

**Why:** Meta Events are monadic; nesting is semantically unclear.

**Fix:** Chain them:
```pointy
MAP<Transform> |-> FILTER<Validate>
```

#### ❌ Pitfall 4: Not handling undefined environment variables

```python
@timeout = $env.TIMEOUT  # May fail if TIMEOUT is undefined
```

**Fix:** Use null coalescing:
```python
@timeout = $env.TIMEOUT ?? 30
```

#### ❌ Pitfall 5: Overusing concurrent execution

```python
# May overwhelm resources
MAP<HeavyTask>[concurrent=true, max_concurrency=1000]
```

**Fix:** Set reasonable limits:
```python
MAP<HeavyTask>[concurrent=true, max_concurrency=10]
```

---

## Part 6: Reference

### Operators Quick Reference

| Operator | Name | Example | Description |
|----------|------|---------|-------------|
| `->` | Sequential | `A -> B` | Execute B after A |
| `|->` | Pipe Result | `A |-> B` | Pass A's output to B |
| `||` | Parallel | `A || B` | Execute A and B simultaneously |
| `*` | Retry | `A * 3` | Retry A up to 3 times |
| `()` | Conditional | `A (0 -> B, 1 -> C)` | Branch based on descriptor |
| `{}` | Grouping | `{A -> B}` | Group events (sub-engine) |
| `[]` | Attributes | `A[retries=3]` | Configure event |
| `??` | Null Coalescing | `$env.VAR ?? 5` | Provide default value |
| `? :` | Ternary | `$x == 5 ? A : B` | Conditional assignment |

### Meta Events Quick Reference

| Mode | Input | Output | Use Case |
|------|-------|--------|----------|
| `MAP` | Collection | Collection | Transform each item |
| `FILTER` | Collection | Subset | Keep matching items |
| `REDUCE` | Collection | Single value | Aggregate items |
| `FOREACH` | Collection | Original | Side effects only |
| `FLATMAP` | Collection | Flattened | Transform and flatten |
| `FANOUT` | Any | Collection | Broadcast to N instances |

### Descriptor Codes

| Code | Meaning |
|------|---------|
| `0` | Failure/Error |
| `1` | Success |
| `2-9` | Custom conditions (defined by your events) |

### Comparison Operators

| Operator | Meaning |
|----------|---------|
| `==` | Equal to |
| `!=` | Not equal to |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal |
| `<=` | Less than or equal |

### Directive Reference

| Directive | Values | Default | Description |
|-----------|--------|---------|-------------|
| `@mode` | `"DAG"`, `"CFG"`, `"strict"`, `"flexible"` | `"CFG"` | Control event reuse |
| `@recursive-depth` | Number | 1000 | Max nesting depth (deprecated) |

### Standard Event Attributes

| Attribute | Type | Example | Description |
|-----------|------|---------|-------------|
| `executor` | String | `"ThreadPoolExecutor"` | Execution engine |
| `retry_attempts` | Integer | `3` | Number of retries |
| `result_evaluation_strategy` | String | `"ALL_MUST_SUCCEED"` | Success criteria |
| `executor_config` | String | `"{'host':'localhost'}"` | Executor configuration |

### Meta Event Attributes

**Meta-Level:**
- `batch_size` - Items per batch
- `concurrent` - Enable parallel execution
- `max_concurrency` - Max parallel tasks
- `count` - Number of instances (FANOUT)
- `initial_value` - Starting value (REDUCE)
- `collection` - Input collection
- `partial_success` - Allow partial failures

**Template-Level:**
- `retry_attempts` - Retry count per instance
- `executor` - Executor type

### Namespace Reference

| Namespace | Example | Description |
|-----------|---------|-------------|
| `local::` | `local::ProcessData` | Local project (default) |
| `pypi::` | `pypi::ValidateEmail` | Python Package Index |
| `github::` | `github::SendNotification` | GitHub repositories |

### Variable Reference Syntax

| Syntax | Example | Description |
|--------|---------|-------------|
| `@var = value` | `@retries = 3` | Declare variable |
| `$var` | `$retries` | Reference variable |
| `$env.VAR` | `$env.TIMEOUT` | Access environment variable |
| `$var ?? default` | `$env.TIMEOUT ?? 30` | Null coalescing |
| `condition ? A : B` | `$x == 5 ? 10 : 20` | Ternary expression |

---

## Part 7: Next Steps

### Integration with Volnux Runtime

This tutorial covers the Pointy Language syntax. To build and deploy complete workflows, you'll need to:

1. **Learn the Volnux Runtime** - Refer to the [Volnux Runtime Documentation](https://github.com/nshaibu/volnux/wiki)
   
2. **Define Events** - Implement your event logic in Python:
   ```python
   from volnux import Event
   
   class FetchData(Event):
       def process(self, *arg, **kwargs):
           # Your event logic here
           return True, result

   # Or with a function
   from volnux.decorators import event

   @event(name="FetchData")
   def fetch_data(self, *args, **kwargs):
       # your event logic
       return True, result
   ```

3. **Configure Runtime** - Set up `config.py` for your deployment

4. **Test and Deploy** - Use Volnux CLI tools

### Building Custom Events

Learn to implement events that integrate with Pointy workflows:
- Input/output type definitions
- Error handling and descriptors
- Integration with external systems
- Testing individual events

### Advanced Topics

- **Workflow Versioning** - Handle breaking changes in deployed workflows
- **Performance Optimization** - Tune batch sizes and concurrency
- **Monitoring and Alerting** - Leverage OpenTelemetry integration
- **Custom Executors** - Build specialized execution engines
- **Event Registry** - Publish and share events via namespaces

---

## Conclusion

Congratulations! You now have a comprehensive understanding of Pointy Language, from basic syntax to advanced Meta Events. You've learned:

✅ Core operators (`->`, `|->`, `||`, `*`)  
✅ Conditional branching with descriptors  
✅ Variables and environment configuration  
✅ Advanced directives (DAG/CFG modes)  
✅ Meta Events for data-driven workflows  
✅ Namespace system for event reuse  
✅ Best practices and common patterns  

**Next Steps:**
1. Try the Quick Start example
2. Build a simple workflow from the examples
3. Read the Volnux Runtime documentation
4. Join the community

Happy orchestrating! 🎯

---

*Pointy Language is part of the Volnux workflow orchestration framework.*  
*Version: 1.2.0 | Last Updated: December 2025*