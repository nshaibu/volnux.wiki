## Welcome to Pointy Language!

Pointy Language is a powerful domain-specific language (DSL) designed for creating event-based workflows and pipeline orchestration. This tutorial will guide you from basic concepts to advanced features across all versions.

---

## Table of Contents

1. [[Getting Started (v1.0.0)](https://github.com/nshaibu/volnux/wiki/Pointy-Language-Tutorial/_edit#part-1-getting-started-v100)](#part-1-getting-started-v100)
2. [[Advanced Features (v1.1.0)](https://github.com/nshaibu/volnux/wiki/Pointy-Language-Tutorial/_edit#part-2-advanced-features-v110)](#part-2-advanced-features-v110)
3. [[Data Types & Variables (v1.1.1)](https://github.com/nshaibu/volnux/wiki/Pointy-Language-Tutorial/_edit#part-3-data-types--variables-v111)](#part-3-data-types--variables-v111)
4. [[Meta Events (v1.2.0)](https://github.com/nshaibu/volnux/wiki/Pointy-Language-Tutorial/_edit#part-4-meta-events-v120)](#part-4-meta-events-v120)
5. [[Real-World Examples](https://github.com/nshaibu/volnux/wiki/Pointy-Language-Tutorial/_edit#part-5-real-world-examples)](#part-5-real-world-examples)

---

## Part 1: Getting Started (v1.0.0)

### What is Pointy Language?

Pointy Language allows you to define workflows using an intuitive arrow-based syntax. Think of it as a visual way to connect tasks together, similar to drawing a flowchart but in code.

### Your First Pipeline

Let's start with the simplest possible workflow:

```pointy
ReceiveOrder
```

This represents a single event called `ReceiveOrder`. An **event** is a unit of work - a task that needs to be executed.

### Sequential Execution

Connect events with the arrow operator `->` to execute them in sequence:

```pointy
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

```pointy
FetchUserData || FetchPreferences || FetchHistory
```

All three events start simultaneously and run in parallel.

### Result Piping

Pass data between events using the pipe operator `|->`:

```pointy
FetchUserData |-> ProcessUserData |-> SaveToDatabase
```

The output of `FetchUserData` becomes the input for `ProcessUserData`, and so on.

### Conditional Branching

Handle different outcomes with descriptors (numeric codes):

```pointy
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

```pointy
ConnectToDatabase * 3
```

This will retry up to 3 times if the connection fails.

### Combining Operators

Build complex workflows by combining operators:

```pointy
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

```pointy
# Validate the order before processing
ValidateOrder -> ProcessOrder  # This step charges the customer
```

---

## Part 2: Advanced Features (v1.1.0)

### Event Attributes

Attributes configure how events execute. They're specified in square brackets:

```pointy
ProcessData[retries=3, executor="ThreadPoolExecutor"]
```

### Standard Attributes

#### 1. Executor Selection

Choose how events run:

```pointy
# Run in a thread pool
A[executor="ThreadPoolExecutor"]

# Run in a separate process
B[executor="ProcessExecutor"]

# Run via XML-RPC
C[executor="XMLRPCExecutor"]
```

#### 2. Retry Configuration

```pointy
UnreliableService[retries=5]
```

#### 3. Executor Configuration

Pass configuration to the executor:

```pointy
RemoteService[
    executor="XMLRPCExecutor",
    executor_config="{'host':'localhost', 'port':8090}"
]
```

#### 4. Execution Evaluation State

Control success/failure evaluation:

```pointy
ProcessBatch[execution_evaluation_state=SUCCESS_FOR_PARTIAL_SUCCESS]
```

**Options:**
- `SUCCESS_ON_ALL_EVENTS_SUCCESS` (default)
- `FAILURE_FOR_PARTIAL_ERROR`
- `SUCCESS_FOR_PARTIAL_SUCCESS`
- `FAILURE_FOR_ALL_EVENTS_FAILURE`

### Grouped Execution

Group events to share attributes using curly braces `{}`:

```pointy
{LoadData -> ProcessData -> SaveData}[
    retries=3,
    executor="ThreadPoolExecutor"
]
```

All three events inherit `retries=3` and use `ThreadPoolExecutor`.

### Execution Chains

Events connected by `->` within `{}` share the same execution context:

```pointy
# These run in the same context
{A -> B -> C}[executor="ThreadPoolExecutor"]

# These run in separate contexts
A -> B -> C
```

### Broadcast-Sink Pattern

Combine sequential and parallel execution:

```pointy
A -> B || C -> D
```

**Execution flow:**
1. `A` executes
2. `B` and `C` execute in parallel
3. `D` waits for both `B` and `C` to complete
4. `D` executes

### Parallel Chains

Different chains can run in parallel:

```pointy
{A -> B}[retries=3] || {C -> D}[retries=1]
```

### Complex Example

```pointy
Initialize -> 
{DataProcessing -> Validation}[retries=3] || 
{LogSetup -> MonitoringSetup}[executor="XMLRPCExecutor"] -> 
Finalize[retries=1]
```

---

## Part 3: Data Types & Variables (v1.1.1)

### Scalar Types

#### Integers
```pointy
@count = 42
@negative = -17
```

#### Floats
```pointy
@pi = 3.14159
@rate = 2.5
```

#### Booleans
```pointy
@enabled = true
@debug_mode = false
```

#### Strings
```pointy
@service_name = "UserAuthentication"
@environment = "production"
```

### Collection Types

#### Lists
```pointy
@numbers = [1, 2, 3, 4, 5]
@names = ["Alice", "Bob", "Charlie"]
@mixed = [1, "text", true, 3.14]
```

#### Maps (Dictionaries)
```pointy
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
```pointy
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

```pointy
@retries = 4
@timeout = 30.5
@debug = true
@service = "DataProcessor"
```

### Variable References

Reference variables with `$`:

```pointy
@max_retries = 3
@delay = 1.5

FetchData[retries=$max_retries, delay=$delay]
```

### Variable Assignment

Copy values between variables:

```pointy
@original = 10
@copy = $original
@backup = $copy
```

### Using Variables in Workflows

```pointy
@batch_size = 50
@retry_count = 3
@executor_type = "ThreadPoolExecutor"

{
    LoadData -> 
    ProcessData -> 
    SaveData
}[
    batch_size=$batch_size,
    retries=$retry_count,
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
```pointy
MODE<TemplateEvent>[attributes]
```

### MAP Mode

Execute a Template Event for each item in a collection:

```pointy
@items = [1, 2, 3, 4, 5]

LoadItems |-> MAP<ProcessItem> |-> SaveResults
```

**What happens:**
- `ProcessItem` runs 5 times (once per item)
- Each execution gets one item as input
- Results are collected into a list

**With attributes:**
```pointy
MAP<ProcessItem>[
    batch_size=10,
    concurrent=true,
    retries=3
]
```

### FILTER Mode

Keep only items that match a condition:

```pointy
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

```pointy
@numbers = [1, 2, 3, 4, 5]

LoadNumbers |-> REDUCE<Sum>[initial_value=0] -> DisplayTotal
```

**What happens:**
- Start with `initial_value` (0)
- Process first item: 0 + 1 = 1
- Process second item: 1 + 2 = 3
- Process third item: 3 + 3 = 6
- Continue until final result: 15

### FOREACH Mode

Execute for side effects without changing the data:

```pointy
@users = [{"id": 1}, {"id": 2}, {"id": 3}]

LoadUsers |-> FOREACH<SendNotification> |-> LogCompletion
```

**What happens:**
- `SendNotification` runs for each user
- Results are ignored
- Original `users` list passes through unchanged
- Useful for logging, notifications, updates

### FLATMAP Mode

Transform items and flatten nested results:

```pointy
@categories = ["electronics", "books", "clothing"]

LoadCategories |-> 
FLATMAP<FetchProductsInCategory> |-> 
ProcessAllProducts
```

**What happens:**
- `FetchProductsInCategory` returns a list for each category
- All lists are flattened into a single list
- Example: `[[prod1, prod2], [prod3], [prod4, prod5]]` → `[prod1, prod2, prod3, prod4, prod5]`

### FANOUT Mode

Broadcast the same input to N instances:

```pointy
@request = {"data": "payload"}

PrepareRequest |-> 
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

#### Template-Level (Inherited by instances)
- `retries`: Retry count per instance
- `executor`: Executor type
- `timeout`: Timeout per instance

```pointy
MAP<ProcessItem>[
    batch_size=10,        # Meta-level
    concurrent=true,      # Meta-level
    retries=3,           # Template-level
    executor="ThreadPoolExecutor"  # Template-level
]
```

### Chaining Meta Events

Combine multiple Meta Events:

```pointy
LoadData |-> 
MAP<Parse> |-> 
FILTER<Validate> |-> 
REDUCE<Aggregate> -> 
PublishResults
```

### Error Handling with Meta Events

```pointy
MAP<ProcessItem>[partial_success=true, retries=3] (
    0 -> HandleErrors,     # Some or all failed
    1 -> SaveResults      # All succeeded
)
```

**Options:**
- `partial_success=false` (default): Fail if any item fails
- `partial_success=true`: Succeed with partial results

### Important Restrictions

**No Nested Meta Events:**

```pointy
# ❌ INVALID - Cannot nest Meta Events
MAP<FILTER<ProcessItem>>

# ✅ VALID - Use sequential composition
MAP<Transform> -> FILTER<Validate>
```

### Complex Example

```pointy
@batch_size = 50
@retry_count = 3

# ETL Pipeline
FetchRawData |->
MAP<ParseRecord>[
    batch_size=$batch_size,
    concurrent=true,
    retries=$retry_count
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

```pointy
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

```pointy
# Order processing with payment validation
@retry_count = 3
@timeout = 30.0

ReceiveOrder ->
ValidateOrder[timeout=$timeout] (
    0 -> LogInvalidOrder -> NotifyCustomer,
    1 -> CheckInventory (
        0 -> SendOutOfStockNotice,
        1 -> ProcessPayment[retries=$retry_count] (
            0 -> RefundIfNeeded -> NotifyPaymentFailed,
            1 -> ReserveInventory -> 
                 ShipOrder || GenerateInvoice || UpdateAnalytics ->
                 SendConfirmationEmail
        )
    )
)
```

### Example 2: Data Processing Pipeline

```pointy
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

```pointy
@service_timeout = 5.0

# User registration across services
ValidateRegistration ->
{
    CreateUserAccount[timeout=$service_timeout] ||
    SetupUserProfile[timeout=$service_timeout] ||
    InitializePreferences[timeout=$service_timeout]
}[
    executor="ThreadPoolExecutor",
    retries=2
] (
    0 -> RollbackAll -> SendErrorEmail,
    1 -> GenerateWelcomeEmail || 
         SendWelcomeSMS || 
         CreateOnboardingTask ->
         ScheduleFollowUp
)
```

### Example 4: Batch Notification System

```pointy
@recipients = [
    {"email": "alice@example.com", "name": "Alice"},
    {"email": "bob@example.com", "name": "Bob"},
    {"email": "charlie@example.com", "name": "Charlie"}
]

LoadRecipients |->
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

```pointy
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

```pointy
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

```pointy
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

```pointy
# ✅ Good
ValidateCustomerCreditCard -> ChargeCustomerAccount

# ❌ Bad
Validate -> Charge
```

### 2. Handle Errors Explicitly

```pointy
# ✅ Good - Explicit error handling
ProcessPayment (
    0 -> LogPaymentError -> NotifyCustomer,
    1 -> FulfillOrder
)

# ❌ Bad - No error handling
ProcessPayment -> FulfillOrder
```

### 3. Use Variables for Configuration

```pointy
# ✅ Good - Configurable
@retries = 3
@timeout = 30.0
ProcessData[retries=$retries, timeout=$timeout]

# ❌ Bad - Hardcoded
ProcessData[retries=3, timeout=30.0]
```

### 4. Group Related Operations

```pointy
# ✅ Good - Grouped context
{LoadData -> ProcessData -> SaveData}[
    executor="ThreadPoolExecutor",
    retries=2
]

# ❌ Bad - Repeated attributes
LoadData[executor="ThreadPoolExecutor", retries=2] ->
ProcessData[executor="ThreadPoolExecutor", retries=2] ->
SaveData[executor="ThreadPoolExecutor", retries=2]
```

### 5. Add Comments for Complex Logic

```pointy
# Validate user input before processing
ValidateInput -> 

# Process in parallel for better performance
ProcessTypeA || ProcessTypeB || ProcessTypeC ->

# Aggregate results and commit transaction
AggregateResults -> CommitTransaction
```

### 6. Use Appropriate Meta Events

```pointy
# ✅ Good - Use FOREACH for side effects
LoadUsers |-> FOREACH<SendNotification> |-> ContinueFlow

# ❌ Bad - Use MAP when results aren't needed
LoadUsers |-> MAP<SendNotification> |-> ContinueFlow
```

### 7. Leverage Namespaces

```pointy
# ✅ Good - Explicit sources
pypi::StandardProcessor -> local::CustomValidator -> github::SharedUtility

# ❌ Risky - Ambiguous sources
StandardProcessor -> CustomValidator -> SharedUtility
```

---

## Debugging Tips

### 1. Start Simple

Test individual events before building complex pipelines:

```pointy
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

```pointy
# During development
MAP<ProcessItem>[batch_size=1, concurrent=false]

# In production
MAP<ProcessItem>[batch_size=100, concurrent=true]
```

---

## Common Patterns

### Pattern 1: Circuit Breaker

```pointy
CallExternalService[
    circuit_breaker_threshold=0.5,
    circuit_breaker_window=100
] (
    0 -> UseCache -> NotifyCircuitOpen,
    1 -> ProcessResponse
)
```

### Pattern 2: Graceful Degradation

```pointy
FetchFromPrimary (
    0 -> FetchFromBackup (
        0 -> UseStaleCache,
        1 -> ContinueFlow
    ),
    1 -> ContinueFlow
)
```

### Pattern 3: Scatter-Gather

```pointy
SplitRequest ->
ServiceA || ServiceB || ServiceC ->
AggregateResponses
```

### Pattern 4: Saga Pattern

```pointy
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