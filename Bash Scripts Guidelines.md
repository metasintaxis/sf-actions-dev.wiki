# Bash Scripts Guidelines

**Industrial-grade standards for robust Salesforce CLI automation scripts.**

These guidelines establish comprehensive standards for writing maintainable, reliable, and scalable Bash scripts that integrate seamlessly with Salesforce CLI operations. Designed for enterprise environments where automation scripts must handle complex workflows, provide clear error reporting, and integrate reliably with CI/CD pipelines.

**Key Focus Areas:**

- **Reliability**: Error handling patterns that prevent silent failures
- **Maintainability**: Pure function design and clear separation of concerns  
- **Automation-friendly**: Clean stdout/stderr separation for pipeline integration
- **Salesforce-optimized**: Patterns for async operations, JSON processing, and CLI integration

**Target Audience:** DevOps engineers, automation developers, and teams building Salesforce deployment pipelines who need scripts that work consistently across different environments and scale with organizational growth.

## 1. Script Structure

**Required structure for all scripts:**

```bash
#!/bin/bash
set -euo pipefail

# Script metadata (required)
# @file script-name.sh
# @brief Brief description of what the script does
# @description Detailed description
# @usage ./script-name.sh -o <org> [--json]
# @exitcodes 0:Success 1:Error

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
source "${SCRIPT_DIR}/../lib/output-utils.sh"

# Global variables (parameters only)
TARGET_ORG=""
JSON_OUTPUT=false

show_usage() { ... }
parse_args() { ... }
validate_args() { ... }
check_dependencies() { ... }
main_logic() { ... }

main() {
    [ $# -eq 0 ] && { show_usage; exit 1; }
    parse_args "$@"
    validate_args
    check_dependencies
    main_logic
}

main "$@"
```

**Critical structural requirements:**

- **Metadata block**: Include `@file`, `@brief`, `@description`, `@usage`, `@exitcodes`
- **Strict mode**: `set -euo pipefail` catches errors early
- **Directory resolution**: Always resolve `SCRIPT_DIR` for reliable sourcing
- **Function order**: parse_args → validate_args → check_dependencies → main_logic
- **No-args check**: Show usage when called without arguments

## 2. Stream Handling

**Critical separation principles:**

- **stdout**: Final results, JSON output, structured data that scripts/automation consume
- **stderr**: Progress updates, debug traces, human-readable diagnostics only
- **Exit codes**: Primary error signaling mechanism—never parse stderr for errors

```bash
# Results and structured output → stdout
print_standard_json "OK" "Success message" "$DATA"
echo "deployment-id-12345"  # Consumable by calling scripts

# Progress and diagnostics → stderr  
echo "Processing... Job ID: $JOB_ID" >&2
echo "Debug: Variable X is set to $X" >&2

# Error handling via exit codes
RESULT=$(sf org display --json 2>/dev/null) || {
    echo "Error: Failed to query org" >&2
    exit 1
}

# Capture command output cleanly
if ! SF_OUTPUT=$(sf org list --json 2>/dev/null); then
    echo "Error: SF CLI command failed" >&2
    exit 1
fi
```

**Stream redirection best practices:**

- Suppress expected stderr: `2>/dev/null` for clean automation
- Preserve separation: Never mix result data with progress messages
- Reliable integration: Calling processes should capture stdout, ignore stderr

## 3. Variable Management

**Global scope**: Script parameters and configuration only  
**Local scope**: All other variables must be `local`

```bash
# Acceptable globals
TARGET_ORG=""
JSON_OUTPUT=false
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"

# Function with local variables
validate_component() {
    local component_id="$1"
    local component_json="$2"
    # ...
}

# AVOID: reinitializing globals in functions
parse_args() {
    JSON_OUTPUT=false  # Don't do this
}
```

**Naming conventions**:

- **UPPERCASE_SNAKE_CASE**: Global variables, constants, function arguments
- **lowercase**: Short-lived loop variables
- **Boolean flags**: Use `IS_`, `HAS_`, or `USE_` prefixes for clarity

**Additional requirements**:

- **Quote expansions**: Always use `"$VAR"` unless you intentionally want word splitting
- **Descriptive names**: Prefer `SOURCE_FILE` over `SF` for clarity
- **Arrays**: Use plural names (`FILES`, `USER_IDS`) and `_MAP` suffix for associative arrays
- **Function purity**: Functions should operate on arguments and local variables only
- **Global scope discipline**: Reduces accidental overwrites and improves maintainability

```bash
# Variable naming examples
LOG_FILE="output.log"
IS_DEBUG=true
declare -a FILES
declare -A USER_MAP

# Proper quoting and short-lived variables
for idx in "${!FILES[@]}"; do
    echo "${FILES[$idx]}"  # Always quote expansions
done
```

## 4. Function Conventions

**Write functions as pure as possible for testability and maintainability.**

```bash
# Pure extraction function - operates only on arguments
get_component_id() {
    local component_json="$1"
    echo "$component_json" | jq -r '.result.records[0].Id // empty'
}

# Validation function - may exit, includes error context
check_component_id() {
    local component_id="$1"
    local component_json="$2"  # Original data for error reporting
    local json_output="$3"
    
    if [ -z "$component_id" ] || [ "$component_id" = "null" ]; then
        local msg="Could not find component ID"
        if [ "$json_output" = true ]; then
            print_error_json "$msg" "$component_json" "ID_NOT_FOUND"
        else
            print_error_block "$msg" "$component_json" "ID_NOT_FOUND"
        fi
        exit 1
    fi
}

# AVOID: Functions that read/write arbitrary globals
bad_function() {
    # Don't access random global variables
    if [ "$SOME_GLOBAL" = "value" ]; then  # Anti-pattern
        ANOTHER_GLOBAL="modified"          # Anti-pattern
    fi
}
```

**Function design principles**:

- **Purity**: Operate on arguments and local variables only
- **Global access**: Only read/modify globals intended for script parameters or status
- **Self-contained**: All function logic should be independent and testable
- **Return strategy**: Use output for data, exit codes for errors
- **Local variables**: Always declare function variables as `local`

**Function type guidelines**:

- **Extraction functions**: Pure, focused, handle edge cases with `// empty`, never exit
- **Validation functions**: Accept extracted value first, include original data for error context
- **Action functions**: May modify global status, perform side effects, may exit
- **Utility functions**: Pure helpers that transform or process data

**Benefits of pure functions**:

- **Testability**: Can be tested in isolation
- **Maintainability**: Changes don't create unexpected side effects  
- **Predictability**: Same inputs always produce same outputs
- **Reusability**: Can be used in different contexts safely

## 5. Error Handling

**Exit codes indicate success/failure, not stderr parsing.**

```bash
# Command execution with status capture
local output status=0
output=$(sf org display --json 2>/dev/null) || status=$?

# Early return pattern
validate_deployment() {
    local deploy_output="$1"
    if echo "$deploy_output" | jq -e '.status' | grep -q "ERROR"; then
        echo "$deploy_output"
        return 0  # Early return, don't exit script
    fi
    echo "$deploy_output"
}
```

**Function return strategy**:

- **Data functions**: Return data via stdout, never exit
- **Validation functions**: May exit on error with clear error messages
- **Action functions**: May exit on critical errors, use early return for recoverable issues

```bash
# Data function - returns data, never exits
get_component_id() {
    local component_json="$1"
    echo "$component_json" | jq -r '.result.records[0].Id // empty'
}

# Validation function - may exit with error context
check_component_id() {
    local component_id="$1"
    local component_json="$2"
    local json_output="$3"
    
    if [ -z "$component_id" ] || [ "$component_id" = "null" ]; then
        local msg="Could not find component ID"
        if [ "$json_output" = true ]; then
            print_error_json "$msg" "$component_json" "ID_NOT_FOUND"
        else
            print_error_block "$msg" "$component_json" "ID_NOT_FOUND"
        fi
        exit 1
    fi
}

# Action function - early return for recoverable errors
start_deployment() {
    local deploy_output
    deploy_output=$(sf project deploy start --async --json)
    local status=$?
    
    if [ $status -ne 0 ] || echo "$deploy_output" | jq -e '.status' | grep -q "ERROR"; then
        echo "$deploy_output"  # Return error output for caller to handle
        return 0  # Early return, don't exit script
    fi
    echo "$deploy_output"
}
```

**Error propagation patterns**:

```bash
# Capture both output and exit status
local component_json fetch_status=0
component_json=$(fetch_component_data "$OBJECT" "$FIELD" "$VALUE") || fetch_status=$?
check_fetch_result "$fetch_status" "$component_json" "$JSON_OUTPUT"

# Command execution with conditional error handling
if ! final_result=$(sf org display --json 2>/dev/null); then
    echo "Error: Failed to query org" >&2
    exit 1
fi

# Multiple command coordination
deploy_output=$(start_deployment "$SOURCE_DIR" "$TARGET_ORG")
if echo "$deploy_output" | jq -e '.status' | grep -q "ERROR"; then
    # Handle deployment start failure
    output_error_and_exit "$deploy_output"
fi
```

**Key principles**:

- **Exit codes first**: Use exit codes to signal errors, not stderr content
- **Context preservation**: Include original data in error messages for debugging
- **Graceful degradation**: Use early returns for recoverable errors
- **Clear separation**: Data functions don't exit, validation functions may exit
- **Error context**: Always provide actionable error messages with relevant details

## 6. Extract-then-Validate Pattern

**Separate data extraction from validation for robust error handling.**

```bash
# Step 1: Extract (pure function)
get_job_id() {
    local output="$1"
    echo "$output" | jq -r '.result.id // .result.scratchOrgInfo.Id // empty'
}

# Step 2: Validate (handles errors and exits)
check_job_id() {
    local job_id="$1"
    local output="$2"
    local json_mode="$3"
    
    if [ -z "$job_id" ] || [ "$job_id" = "null" ]; then
        local msg="Could not extract job ID from command output"
        if [ "$json_mode" = true ]; then
            print_error_json "$msg" "$output" "NO_JOB_ID"
        else
            print_error_block "$msg" "$output" "NO_JOB_ID"
        fi
        exit 1
    fi
}

# Usage
JOB_ID=$(get_job_id "$CREATE_OUTPUT")
check_job_id "$JOB_ID" "$CREATE_OUTPUT" "$JSON_OUTPUT"
```

**Key benefits**:

- **Clear separation**: Extraction logic separate from validation logic
- **Reusability**: Extraction functions work in multiple contexts
- **Testability**: Each function can be tested independently
- **Maintainability**: Changes don't affect each other
- **Context-aware errors**: Validation provides detailed error messages

**Critical anti-pattern to avoid**:

```bash
# DON'T: Combine extraction and validation
if [ -z "$(echo "$JSON" | jq -r '.result.id // empty')" ]; then
    echo "Error: Could not find ID"
    exit 1  # Caller code never runs!
fi

# DON'T: Functions that exit immediately
get_and_validate_id() {
    local json="$1"
    local id
    id=$(echo "$json" | jq -r '.result.id // empty')
    [ -z "$id" ] && exit 1  # Script terminates, no cleanup possible
    echo "$id"
}
```

## 7. Asynchronous Command Pattern

**Three-phase pattern for long-running Salesforce operations:**

1. **Start**: Execute with `--async`
2. **Monitor**: Show progress to stderr  
3. **Capture**: Get final result with `report`

```bash
# Phase 1: Start
start_deployment() {
    sf project deploy start --source-dir "$1" --target-org "$2" --async --json
}

# Phase 2: Monitor (stderr)
show_progress() {
    local job_id="$1"
    echo "Deployment started. Job ID: $job_id" >&2
    sf project deploy resume --job-id "$job_id" --wait 30 >&2
}

# Phase 3: Capture (stdout)
get_final_result() {
    local job_id="$1"
    local fallback_output="$2"
    
    # Preferred: Use report for final status
    if ! sf project deploy report --job-id "$job_id" --json 2>/dev/null; then
        # Fallback to resume
        if ! sf project deploy resume --job-id "$job_id" --json 2>/dev/null; then
            # Last resort: original output
            echo "$fallback_output"
        fi
    fi
}
```

**Supported async commands**:

- `sf project deploy start --async` → `sf project deploy resume --job-id <ID>`
- `sf org create scratch --async` → `sf org resume scratch --job-id <ID>`
- `sf data import bulk --async` → `sf data import bulk resume --job-id <ID>`
- `sf data export bulk --async` → `sf data export bulk resume --job-id <ID>`

**Stream redirection strategy**:

```bash
# Progress monitoring → stderr (for human operators)
sf project deploy resume --job-id "$JOB_ID" --wait 30 >&2

# Result capture → stdout (for automation/processing)
FINAL_JSON=$(sf project deploy report --job-id "$JOB_ID" --json 2>/dev/null)
```

**Key benefits**:

- **Progress visibility**: Users see real-time progress without interfering with result capture
- **Clean automation**: Final JSON result is cleanly captured for processing
- **Error isolation**: Noise from resume command is suppressed during result capture
- **Robust fallbacks**: Multiple strategies for capturing final results

**Job ID handling pattern**:

```bash
# Extract job ID using Extract-then-Validate pattern
JOB_ID=$(get_job_id "$DEPLOY_OUTPUT")
check_job_id "$JOB_ID" "$DEPLOY_OUTPUT" "$JSON_OUTPUT"

# Job ID extraction function
get_job_id() {
    local output="$1"
    echo "$output" | jq -r '.result.id // .result.scratchOrgInfo.Id // empty'
}
```

**Complete async operation flow**:

1. **Start** async operation and capture initial output
2. **Extract and validate** job ID from start output
3. **Monitor** progress via resume command to stderr
4. **Capture** final result via report command to stdout
5. **Fallback** to resume or original output if report fails

## 8. Dependencies and JSON Processing

**Required tools**: `jq`, `sf`

```bash
check_dependencies() {
    command -v jq >/dev/null 2>&1 || {
        print_error_json "jq is required but not installed" "" "MISSING_DEPENDENCY"
        exit 1
    }
}

# Safe JSON processing
echo "$data" | jq -r '.result.records[0].Id // empty'

# JSON validation
echo "$output" | jq empty 2>/dev/null || handle_invalid_json
```

---

**Key Principles**:

- **Strict mode**: Always use `set -euo pipefail`
- **Pure functions**: Extract-then-validate pattern
- **Stream separation**: Results to stdout, progress to stderr
- **Global scope**: Parameters only, everything else local
- **Error handling**: Exit codes, not message parsing
- **Async operations**: Start → Monitor → Capture pattern
