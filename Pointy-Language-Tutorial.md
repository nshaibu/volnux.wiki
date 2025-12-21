## Welcome to Pointy Language!

Pointy Language is a powerful domain-specific language (DSL) designed for creating event-based workflows and pipeline orchestration. This tutorial will guide you from basic concepts to advanced features across all versions.

---

## Table of Contents

1. [Getting Started (v1.0.0)](#part-1-getting-started-v100)
2. [Advanced Features (v1.1.0)](#part-2-advanced-features-v110)
3. [Data Types & Variables (v1.1.1)](#part-3-data-types--variables-v111)
4. [Meta Events (v1.2.0)](#part-4-meta-events-v120)
5. [Real-World Examples](#part-5-real-world-examples)

---

## Part 1: Getting Started (v1.0.0)

### What is Pointy Language?

Pointy Language allows you to define workflows using an intuitive arrow-based syntax. Think of it as a visual way to connect tasks together, similar to drawing a flowchart but in code.

### Your First Pipeline

Let's start with the simplest possible workflow:

```python
ReceiveOrder
```

This represents a single event called `ReceiveOrder`. An **event** is a unit of work - a task that needs to be executed.

### Sequential Execution

Connect events with the arrow operator `->` to execute them in sequence:

```python
ReceiveOrder -> ValidateInventory -> ProcessPayment -> FulfillOrder
```

**What happens here:**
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
- Must appear **before** any event expressions
- Affect the entire workflow globally

### Directive Syntax

The basic syntax for directives is:

```
@directive_name:value
```

**Examples:**
```python
@mode:"DAG"
@recursive-depth:3000
```

### The Two Core Directives

#### 1. Mode Directive (`@mode`)

The mode directive tells Pointy how to interpret the structure of your workflow.

##### Syntax

```python
@mode:"DAG"   # or
@mode:"CFG"
```

##### DAG Mode

**DAG** stands for "Directed Acyclic Graph" - fancy way of saying "no loops allowed."

```python
@mode:"DAG"

FetchData -> ProcessData -> SaveData -> SendNotification
```

**What DAG mode prevents:**
```python
@mode:"DAG"

A -> B (
    0 -> C,
    1 -> A  # ERROR! This creates a cycle back to A
)
```

##### CFG Mode (Default)

**CFG** stands for "Control Flow Graph" - this mode allows loops and cycles.

```python
@mode:"CFG"

InitCounter -> ProcessItem (
    0 -> Finalize,                    # Exit condition
    1 -> TransformItem -> IncCounter -> ProcessItem  # Loop
)
```

##### Choosing Between DAG and CFG

| Scenario | Recommended Mode | Why |
|----------|------------------|-----|
| Data pipeline | DAG | Linear flow, no loops/repetition needed |
| ETL process | DAG | Sequential extract, transform, load |
| Polling with retries | CFG | Needs to loop until success/event re-usability |
| Batch processor with pagination | CFG | Loop through pages |
| Approval workflow | DAG | Linear approval chain |
| Game loop | CFG | Continuous state transitions |

### 2. Recursive Depth Directive (`@recursive-depth`)

This directive controls how deep your workflow can nest before the parser gives up. 

**NOTE:** This directive will be deprecated as the runtime algorithm has been changed to be iterative and hence does not require any recursion

#### Syntax
```python
@recursive-depth:number
```

**Default:** 1000 (implementation-specific)

##### What Is Recursion Depth?

Think of it as how many "levels deep" your workflow can go. Each time you nest conditionals or have events call other events, you go one level deeper.

##### Example: Why You Might Need More Depth

```python
@mode:"DAG"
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

#### Production Workflow Example

```python
@mode:"DAG"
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

@mode:"DAG"  # ERROR: Directive must come first!
```

**✅ Fix:**
```python
@mode:"DAG"

LoadData -> ProcessData
```

#### ❌ Mistake 2: Using DAG Mode with Loops

```python
@mode:"DAG"

# This will cause an error!
StartLoop -> ProcessItem (
    0 -> EndLoop,
    1 -> DoWork -> StartLoop  # ERROR: Cycle in DAG mode!
)
```

**✅ Fix:**
```python
@mode:"CFG"  # Use CFG mode for repetition 

StartLoop -> ProcessItem (
    0 -> EndLoop,
    1 -> DoWork -> StartLoop  # OK in CFG mode
)
```

#### ❌ Mistake 3: Specifying the Same Directive Twice

```python
@mode:"DAG"
@recursive-depth:2000
@mode:"CFG"  # WARNING: Duplicate directive!
```

**What happens:** The last value wins (`CFG`), but you'll get a warning.

**✅ Fix:** Specify each directive only once.

#### ❌ Mistake 4: Invalid Mode Values

```pointy
@mode:"GRAPH"  # ERROR: Invalid mode value!
```

**✅ Fix:** Use only `"DAG"` or `"CFG"`.

---

### Event Attributes

Attributes configure how events execute. They're specified in square brackets:

```python
ProcessData[retry_attempts=3, executor="ThreadPoolExecutor"]
```

### Standard Attributes

#### 1. Executor Selection

Choose how events run:

```python
# Run in a thread pool
A[executor="ThreadPoolExecutor"]

# Run in a separate process
B[executor="ProcessExecutor"]

# Run via XML-RPC
C[executor="XMLRPCExecutor"]
```

#### 2. Retry Configuration

```python
UnreliableService[retries=5]
```

#### 3. Executor Configuration

Pass configuration to the executor:

```python
RemoteService[
    executor="XMLRPCExecutor",
    executor_config="{'host':'localhost', 'port':8090}"
]
```

#### 4. Execution Evaluation State

Control success/failure evaluation:

```python
ProcessBatch[result_evaluation_strategy="ALL_MUST_SUCCEED"]
```

**Options:**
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

**Execution flow:**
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

Meta Events are powerful abstractions for dynamic, data-driven workflows. They allow you to process collections of data with familiar *functional programming patterns*.

### What are Meta Events?

A Meta Event wraps a Template Event and executes it multiple times based on input data. Think of it as a loop or map operation, but declarative.

**Syntax:**
```python
MODE<TemplateEvent>[attributes]
```

### MAP Mode

Execute a Template Event for each item in a collection:

```python
@items = [1, 2, 3, 4, 5]

LoadItems[items=$items] |-> MAP<ProcessItem> |-> SaveResults
```

**What happens:**
- `ProcessItem` runs 5 times (once per item)
- Each execution gets one item as input
- Results are collected into a list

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
- `IsAdult` runs for each user
- Returns descriptor 1 (include) or 0 (exclude)
- Output contains only users where `IsAdult` returned 1

### REDUCE Mode

Combine all items into a single result:

```python
@numbers = [1, 2, 3, 4, 5]

REDUCE<Sum>[initial_value=0, collection=$numbers] -> DisplayTotal
```

**What happens:**
- Start with `initial_value` (0)
- Process first item: 0 + 1 = 1
- Process second item: 1 + 2 = 3
- Process third item: 3 + 3 = 6
- Continue until final result: 15

### FOREACH Mode

Execute for side effects without changing the data:

```python
@users = [{"id": 1}, {"id": 2}, {"id": 3}]

LoadUsers[collection=$users] |-> FOREACH<SendNotification> |-> LogCompletion
```

**What happens:**
- `SendNotification` runs for each user
- Results are ignored
- Original `users` list passes through unchanged
- Useful for logging, notifications, updates

### FLATMAP Mode

Transform items and flatten nested results:

```python
@categories = ["electronics", "books", "clothing"]

LoadCategories[collection=$categories] |-> 
FLATMAP<FetchProductsInCategory> |-> 
ProcessAllProducts
```

**What happens:**
- `FetchProductsInCategory` returns a list for each category
- All lists are flattened into a single list
- Example: `[[prod1, prod2], [prod3], [prod4, prod5]]` → `[prod1, prod2, prod3, prod4, prod5]`

### FANOUT Mode

Broadcast the same input to N instances:

```python
@request = {"data": "payload"}

PrepareRequest[request=$request] |-> 
FANOUT<SendToReplica>[count=3, concurrent=true] -> 
AggregateResponses
```

**What happens:**
- Same request sent to 3 replicas
- All execute in parallel
- Results collected from all instances

### Meta Event Attributes

#### Meta-Level (Control the Meta Event)
- `batch_size`: Items per batch
- `concurrent`: Enable parallel execution
- `max_concurrency`: Max parallel tasks
- `count`: Number of instances (FANOUT only)
- `initial_value`: Starting value (REDUCE only)
- `collection`: Collection of items to be passed to meta events in pointy

#### Template-Level (Inherited by instances)
- `retry_attempts`: Retry count per instance
- `executor`: Executor type
- `timeout`: Timeout per instance

```python
MAP<ProcessItem>[
    batch_size=10,        # Meta-level
    concurrent=true,      # Meta-level
    retry_attempts=3,           # Template-level
    executor="ThreadPoolExecutor"  # Template-level
]
```

### Chaining Meta Events

Combine multiple Meta Events:

```python
LoadData |-> 
MAP<Parse> |-> 
FILTER<Validate> |-> 
REDUCE<Aggregate> -> 
PublishResults
```

### Error Handling with Meta Events

```python
MAP<ProcessItem>[partial_success=true, retry_attempts=3] (
    0 -> HandleErrors,     # Some or all failed
    1 -> SaveResults      # All succeeded
)
```

**Options:**
- `partial_success=false` (default): Fail if any item fails
- `partial_success=true`: Succeed with partial results

### Important Restrictions

**No Nested Meta Events:**

```python
# ❌ INVALID - Cannot nest Meta Events
MAP<FILTER<ProcessItem>>

# ✅ VALID - Use sequential composition
MAP<Transform> -> FILTER<Validate>
```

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

### Namespace System

Differentiate events from different sources:

```python
# Load from PyPI package
pypi::LoadData -> pypi::ProcessData

# Load from GitHub repo
github::FetchConfig -> github::ApplyConfig

# Load from local project (default)
local::ValidateInput -> ProcessLocally

# Mixed sources
pypi::FetchUserData || github::FetchPreferences || local::FetchHistory
```

**Namespace syntax:** `namespace::EventName`

**Supported sources:**
- `local` - Local project (default)
- `pypi` - Python Package Index
- `github` - GitHub repositories
- Custom registries

---

## Part 5: Real-World Examples

### Example 1: E-Commerce Order Processing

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

### Example 2: Data Processing Pipeline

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

### Example 3: Microservice Orchestration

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

### Example 4: Batch Notification System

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

### Example 5: Multi-Source Data Aggregation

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

### Example 6: Machine Learning Pipeline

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

### Example 7: Approval Workflow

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

---

## Best Practices

### 1. Use Descriptive Event Names

```python
# ✅ Good
ValidateCustomerCreditCard -> ChargeCustomerAccount

# ❌ Bad
Validate -> Charge
```

### 2. Handle Errors Explicitly

```python
# ✅ Good - Explicit error handling
ProcessPayment (
    0 -> LogPaymentError -> NotifyCustomer,
    1 -> FulfillOrder
)

# ❌ Bad - No error handling
ProcessPayment -> FulfillOrder
```

### 3. Use Variables for Configuration

```python
# ✅ Good - Configurable
@retries = 3
@timeout = 30.0
ProcessData[retry_attempts=$retries, timeout=$timeout]

# ❌ Bad - Hardcoded
ProcessData[retry_attempts=3, timeout=30.0]
```

### 4. Group Related Operations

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

### 5. Add Comments for Complex Logic

```python
# Validate user input before processing
ValidateInput -> 

# Process in parallel for better performance
ProcessTypeA || ProcessTypeB || ProcessTypeC ->

# Aggregate results and commit transaction
AggregateResults -> CommitTransaction
```

### 6. Use Appropriate Meta Events

```python
# ✅ Good - Use FOREACH for side effects
LoadUsers |-> FOREACH<SendNotification> |-> ContinueFlow

# ❌ Bad - Use MAP when results aren't needed
LoadUsers |-> MAP<SendNotification> |-> ContinueFlow
```

### 7. Leverage Namespaces

```python
# ✅ Good - Explicit sources
pypi::StandardProcessor -> local::CustomValidator -> github::SharedUtility

# ❌ Risky - Ambiguous sources
StandardProcessor -> CustomValidator -> SharedUtility
```

---

## Debugging Tips

### 1. Start Simple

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

### 2. Test with Small Batches

```python
# During development
MAP<ProcessItem>[batch_size=1, concurrent=false]

# In production
MAP<ProcessItem>[batch_size=100, concurrent=true]
```

---

## Common Patterns

### Pattern 1: Circuit Breaker

```python
CallExternalService[
    circuit_breaker_threshold=0.5,
    circuit_breaker_window=100
] (
    0 -> UseCache -> NotifyCircuitOpen,
    1 -> ProcessResponse
)
```

### Pattern 2: Graceful Degradation

```python
FetchFromPrimary (
    0 -> FetchFromBackup (
        0 -> UseStaleCache,
        1 -> ContinueFlow
    ),
    1 -> ContinueFlow
)
```

### Pattern 3: Scatter-Gather

```python
SplitRequest ->
ServiceA || ServiceB || ServiceC ->
AggregateResponses
```

### Pattern 4: Saga Pattern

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

---

## Quick Reference

### Operators

| Operator | Name | Example | Description |
|----------|------|---------|-------------|
| `->` | Sequential | `A -> B` | Execute B after A |
| `\|->` | Pipe Result | `A \|-> B` | Pass A's output to B |
| `\|\|` | Parallel | `A \|\| B` | Execute A and B simultaneously |
| `*` | Retry | `A * 3` | Retry A up to 3 times |
| `()` | Conditional | `A (0 -> B, 1 -> C)` | Branch based on descriptor |
| `{}` | Grouping | `{A -> B}` | Group events |
| `[]` | Attributes | `A[retries=3]` | Configure event |

### Meta Events

| Mode | Input | Output | Use Case |
|------|-------|--------|----------|
| `MAP` | Collection | Collection | Transform each item |
| `FILTER` | Collection | Subset | Keep matching items |
| `REDUCE` | Collection | Single value | Aggregate items |
| `FOREACH` | Collection | Original | Side effects only |
| `FLATMAP` | Collection | Flattened | Transform and flatten |
| `FANOUT` | Any | Collection | Broadcast to N instances |

### Descriptors

| Code | Meaning |
|------|---------|
| 0 | Failure/Error |
| 1 | Success |
| 2-9 | Custom conditions |

---

## Next Steps

Now that you've completed this tutorial, you can:

1. **Practice**: Build simple pipelines and gradually increase complexity
2. **Experiment**: Try different combinations of operators and Meta Events
3. **Integrate**: Connect with Python event implementations
4. **Optimise**: Use profiling and monitoring to tune performance
5. **Scale**: Deploy production workflows with confidence

Happy orchestrating! 🎯