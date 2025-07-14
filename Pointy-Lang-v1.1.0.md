# Pointy Language Specification v1.1.0

- **Version:** 1.1.0  
- **Status:** Implementation
- **Author:** nshaibu(github.com/nshaibu)
- **Date:** June 18, 2025

## Abstract

This document defines the Pointy Language Specification version 1.1.0. The Pointy Language is a domain-specific language for defining event-driven execution workflows, supporting parallel processing, configurable execution attributes, and flexible executor management.

## Table of Contents

1. [Introduction](#1-introduction)
2. [Lexical Elements](#2-lexical-elements)
3. [Syntax](#3-syntax)
4. [Event Attributes](#4-event-attributes)
5. [Execution Chains](#5-execution-chains)
6. [Grouping and Control Flow](#6-grouping-and-control-flow)
7. [Parallel Execution](#7-parallel-execution)
8. [Executor Selection](#8-executor-selection)
9. [Error Handling](#9-error-handling)
10. [Examples](#10-examples)
11. [Grammar](#11-grammar)

## 1. Introduction

The Pointy Language provides a declarative syntax for defining event execution workflows. It supports:

- Event attribute configuration
- Sequential and parallel execution chains
- Flexible executor assignment
- Retry mechanisms
- Conditional execution

### 1.1 Terminology

- **Event**: A single executable unit of work
- **Execution Chain**: A sequence of events that share the same execution context
- **Executor**: A runtime component responsible for executing events
- **Attribute**: Configuration parameter applied to events or execution chains

## 2. Lexical Elements

### 2.1 Identifiers

Event identifiers MUST be valid alphanumeric strings, optionally containing underscores.

```
event_identifier ::= letter (letter | digit | '_')*
letter ::= 'a'..'z' | 'A'..'Z'
digit ::= '0'..'9'
```

### 2.2 Operators

| Operator | Description | Precedence |
|----------|-------------|------------|
| `->` | Sequential execution | 1 |
| `\|\|` | Parallel execution | 2 |
| `[]` | Attribute assignment | 3 |
| `{}` | Grouping | 4 |
| `()` | Conditional grouping | 4 |

### 2.3 Literals

String literals MUST be enclosed in double quotes and support standard escape sequences.

```
string_literal ::= '"' (character | escape_sequence)* '"'
```

## 3. Syntax

### 3.1 Basic Event Declaration

```
event_name
```

### 3.2 Event with Attributes

```
event_name[attribute_list]
```

### 3.3 Sequential Chain

```
event_a -> event_b -> event_c
```

### 3.4 Parallel Execution

```
event_a || event_b || event_c
```

### 3.5 Grouped Execution

```
{event_a -> event_b}[attribute_list]
```

## 4. Event Attributes

Event attributes provide configuration parameters for events and execution chains. Attributes are specified using square bracket notation `[]`.

### 4.1 Attribute Syntax

```
attribute_list ::= '[' attribute (',' attribute)* ']'
attribute ::= attribute_name '=' attribute_value
attribute_name ::= identifier
attribute_value ::= string_literal | number | boolean
```

### 4.2 Standard Attributes

#### 4.2.1 `executor`

Specifies the executor type for event execution.

- **Type:** String  
- **Required:** No  
- **Default:** System default executor or Executor specified at event definition

**Example:**
```
A[executor="ThreadPoolExecutor"]
```

#### 4.2.2 `retries`

Defines the maximum number of retry attempts for failed events.

- **Type:** Integer  
- **Required:** No  
- **Default:** 0  
- **Range:** 0 ≤ retries ≤ 2147483647

**Example:**
```
A[retries=3]
```

#### 4.2.3 `executor_config`

Provides configuration parameters for the specified executor.

- **Type:** String (JSON object)  
- **Required:** No  
- **Default:** Empty configuration

**Example:**
```
A[executor="XMLRPCExecutor", executor_config="{'host':'localhost', 'port':8090}"]
```

### 4.2.4 `execution_evaluation_state`

Configuration for determining whether an execution was successful or unsuccessful.

- **Type:** ENUM
- **Possible Values:*** SUCCESS_ON_ALL_EVENTS_SUCCESS | FAILURE_FOR_PARTIAL_ERROR | SUCCESS_FOR_PARTIAL_SUCCESS | FAILURE_FOR_ALL_EVENTS_FAILURE 
- **Required:** No 
- **Default:** SUCCESS_ON_ALL_EVENTS_SUCCESS 

### 4.3 Attribute Inheritance

When attributes are applied to execution chains, all events within the chain inherit those attributes unless explicitly overridden.

**Example:**
```
{A -> B -> C}[retries=5, executor="ThreadPoolExecutor"]
```

In this example, events A, B, and C all inherit `retries=5` and `executor="ThreadPoolExecutor"`.

## 5. Execution Chains

An execution chain represents a collection of events that share the same execution context and attributes.

### 5.1 Chain Formation

Chains are formed by:
1. Sequential operators (`->`, `|->`) chains surrounding by explicit by curly braces. However, when sequential chains
    are not enclosed in curly braces, they are executed in separate execution contexts.
3. Explicit grouping with `{}`
4. Parallel execution groupings share the same execution context by default.

### 5.2 Chain Attributes

Attributes applied to chains affect all events within the chain scope.

```
{event_sequence}[chain_attributes]
```

## 6. Grouping and Control Flow

### 6.1 Explicit Grouping

Curly braces `{}` create explicit execution groups that can have shared attributes and execution contexts.

```
{A -> B -> C}[executor="ThreadPoolExecutor"]
```

### 6.2 Conditional Grouping

Parentheses `()` are reserved for conditional execution logic (implementation-specific).

### 6.3 Precedence Rules

1. Parentheses `()` - Highest precedence
2. Curly braces `{}`
3. Attribute assignment `[]`
4. Parallel execution `||`
5. Sequential execution `->` - Lowest precedence

## 7. Parallel Execution

Parallel execution allows multiple events or chains to execute concurrently.

### 7.1 Basic Parallel Execution

```
A || B || C
```

### 7.2 Parallel Chain Execution

```
{A -> B}[retries=3] || {C -> D}[retries=1]
```

### 7.3 Mixed Sequential and Parallel [Broadcast-Sink Pattern]

```
A -> B || C -> D
```

This executes A, then B and C in parallel, then D after both B and C complete.

## 8. Executor Selection

### 8.1 Selection Priority

The executor selection follows this priority order:

1. **Explicit Chain Executor**: Executor specified at the chain level
2. **First Compatible Event Executor**: First executor in the chain that supports the required execution mode
3. **Default System Executor**: Fallback to system default

### 8.2 Parallel Execution Requirements

For parallel execution chains, the selected executor MUST support concurrent execution. If no compatible executor is found, a runtime error MUST be raised.

### 8.3 Executor Compatibility Matrix

| Execution Mode | ThreadPoolExecutor | XMLRPCExecutor | ProcessExecutor |
|----------------|-------------------|----------------|-----------------|
| Sequential | ✓ | ✓ | ✓ |
| Parallel | ✓ | ✗ | ✓ |

## 9. Error Handling

### 9.1 Parse-time Errors

- Invalid syntax
- Malformed attribute values
- Circular dependencies

### 9.2 Runtime Errors

- Executor incompatibility
- Configuration errors
- Event execution failures

### 9.3 Error Propagation

When an event fails:
1. Retry according to `retries` attribute
2. If retries exhausted, fail the entire chain
3. Parallel chains continue execution of unaffected branches

## 10. Examples

### 10.1 Basic Event with Retries

```
DataProcessor[retries=3]
```

### 10.2 Sequential Chain with Shared Executor

```
{LoadData -> ProcessData -> SaveData}[executor="ThreadPoolExecutor", retries=2]
```

### 10.3 Parallel Processing with Different Executors

```
{DataExtract -> DataTransform}[executor="ThreadPoolExecutor"] || 
{ConfigLoad -> ConfigValidate}[executor="ProcessExecutor"]
```

### 10.4 Complex Mixed Execution

```
Initialize -> 
({DataProcessing -> Validation}[retries=3] || 
 {LogSetup -> MonitoringSetup}[executor="XMLRPCExecutor"]) -> 
Finalize[retries=1]
```

## 11. Grammar

```ebnf
program ::= execution_statement

execution_statement ::= 
    | sequential_statement
    | parallel_statement
    | grouped_statement
    | event_statement

sequential_statement ::= execution_statement '->' execution_statement

parallel_statement ::= execution_statement '||' execution_statement

grouped_statement ::= '{' execution_statement '}' attribute_list?

event_statement ::= identifier attribute_list?

attribute_list ::= '[' attribute (',' attribute)* ']'

attribute ::= identifier '=' (string_literal | number | boolean)

identifier ::= letter (letter | digit | '_')*

string_literal ::= '"' (character | escape_sequence)* '"'

number ::= digit+ ('.' digit+)?

boolean ::= 'true' | 'false'
```

---

**End of Specification**

This specification defines the complete syntax and semantics of the Pointy Extension Language version 1.1.0. Implementations MUST conform to all requirements specified herein marked with "MUST", "SHALL", or "REQUIRED". Optional features are indicated with "MAY" or "OPTIONAL".