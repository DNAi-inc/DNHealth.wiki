# Utilities Complete Reference

## Overview

DNHealth provides a comprehensive set of utility modules for production-grade healthcare integration. All utilities include proper error handling, logging, and timestamp tracking.

## Table of Contents

1. [Error Handling](#error-handling)
2. [Logging](#logging)
3. [Configuration Management](#configuration-management)
4. [Validation Pipeline](#validation-pipeline)
5. [Retry Logic](#retry-logic)
6. [Error Recovery](#error-recovery)
7. [Message Routing](#message-routing)
8. [Message Transformation](#message-transformation)
9. [Queue Management](#queue-management)
10. [Database Integration](#database-integration)
11. [Memory Optimization](#memory-optimization)
12. [Performance Profiling](#performance-profiling)
13. [Audit Logging](#audit-logging)
14. [I/O Utilities](#io-utilities)
15. [Network Utilities](#network-utilities)
16. [Documentation Generator](#documentation-generator)

---

## Error Handling

### Exception Hierarchy

DNHealth provides a comprehensive exception hierarchy:

```python
from dnhealth.errors import (
    DNHealthError,           # Base exception
    HL7v2ParseError,         # HL7v2 parsing errors
    HL7v3ParseError,         # HL7v3 parsing errors
    FHIRParseError,          # FHIR parsing errors
    FHIRValidationError      # FHIR validation errors
)
```

### Base Exception: DNHealthError

```python
from dnhealth.errors import DNHealthError

try:
    # Your code
    pass
except DNHealthError as e:
    print(f"Error: {e.message}")
    print(f"Error Code: {e.error_code}")
    print(f"JSONPath: {e.jsonpath}")
    print(f"XPath: {e.xpath}")
    print(f"Details: {e.details}")
    print(f"Timestamp: {e.timestamp}")
    
    # Convert to dictionary
    error_dict = e.to_dict()
```

### HL7v2 Parse Error

```python
from dnhealth.errors import HL7v2ParseError

try:
    message = parse_hl7v2(invalid_message)
except HL7v2ParseError as e:
    print(f"Parse error at line {e.line_number}")
    print(f"Segment: {e.segment}")
    print(f"Field: {e.field_number}")
    print(f"Error Code: {e.error_code}")
    # Error codes: PARSE_001, PARSE_002, PARSE_003, PARSE_004, PARSE_005
```

### HL7v3 Parse Error

```python
from dnhealth.errors import HL7v3ParseError

try:
    message = parse_hl7v3(invalid_xml)
except HL7v3ParseError as e:
    print(f"Parse error at XPath: {e.xpath}")
    print(f"Element: {e.element}")
    print(f"Line: {e.line_number}")
    print(f"Error Code: {e.error_code}")
    # Error codes: PARSE_101, PARSE_102, PARSE_103, PARSE_104, PARSE_105
```

### FHIR Parse Error

```python
from dnhealth.errors import FHIRParseError

try:
    resource = parse_fhir_json(invalid_json)
except FHIRParseError as e:
    print(f"Parse error at JSONPath: {e.jsonpath}")
    print(f"Resource Type: {e.resource_type}")
    print(f"Field: {e.field}")
    print(f"Error Code: {e.error_code}")
    # Error codes: PARSE_201, PARSE_202, PARSE_203, PARSE_204, PARSE_205
```

### FHIR Validation Error

```python
from dnhealth.errors import FHIRValidationError

try:
    validate_resource(resource)
except FHIRValidationError as e:
    print(f"Validation error: {e.message}")
    print(f"Resource Type: {e.resource_type}")
    print(f"Field: {e.field}")
    print(f"JSONPath: {e.jsonpath}")
    print(f"FHIRPath: {e.fhirpath}")
    print(f"Error Code: {e.error_code}")
    # Error codes: VALID_201, VALID_202, VALID_203, VALID_204, VALID_205
```

---

## Logging

### Setup Logging

```python
from dnhealth.util.logging import setup_logging, get_logger

# Setup logging configuration
setup_logging(
    level="INFO",
    format="%(asctime)s - %(name)s - %(levelname)s - %(message)s",
    file_path="dnhealth.log"
)

# Get logger for module
logger = get_logger(__name__)

# Use logger
logger.debug("Debug message")
logger.info("Info message")
logger.warning("Warning message")
logger.error("Error message", exc_info=True)
```

### Logger Features

- **Structured Logging**: Consistent log format across all modules
- **Timestamp Tracking**: All logs include timestamps
- **Error Context**: Automatic exception context in error logs
- **File and Console Output**: Configurable output destinations

---

## Configuration Management

### Config Class

```python
from dnhealth.util.config import Config, get_config

# Create config instance
config = Config()

# Set configuration values
config.set("database.url", "sqlite:///dnhealth.db")
config.set("logging.level", "INFO")
config.set("timeout.default", 300)

# Get configuration values
db_url = config.get("database.url")
log_level = config.get("logging.level", default="DEBUG")

# Load from file
config.load_from_file("config.json")

# Save to file
config.save_to_file("config.json")

# Get global config instance
global_config = get_config()
```

### Configuration Features

- **Hierarchical Keys**: Dot-notation for nested configuration
- **Default Values**: Support for default values
- **File Persistence**: Load/save from JSON files
- **Environment Variables**: Support for environment variable overrides

---

## Validation Pipeline

### Creating Validation Pipeline

```python
from dnhealth.util.validation_pipeline import (
    ValidationPipeline,
    ValidationRule,
    ValidationResult,
    ValidationSeverity
)

# Create pipeline
pipeline = ValidationPipeline()

# Add validation rules
pipeline.add_rule(ValidationRule(
    name="required_fields",
    validate=lambda resource: check_required_fields(resource),
    severity=ValidationSeverity.ERROR,
    description="Check required fields"
))

pipeline.add_rule(ValidationRule(
    name="data_types",
    validate=lambda resource: check_data_types(resource),
    severity=ValidationSeverity.WARNING,
    description="Validate data types"
))

# Run validation
result = pipeline.validate(resource)

# Check results
if result.is_valid:
    print("Resource is valid")
else:
    for issue in result.issues:
        print(f"{issue.severity}: {issue.message} at {issue.path}")
```

### Validation Severity Levels

- **ERROR**: Critical validation failure
- **WARNING**: Non-critical validation issue
- **INFO**: Informational validation note

---

## Retry Logic

### Retry Handler

```python
from dnhealth.util.retry import (
    RetryHandler,
    RetryStrategy,
    RetryCondition,
    retry
)

# Create retry handler
handler = RetryHandler(
    max_attempts=3,
    strategy=RetryStrategy.EXPONENTIAL_BACKOFF,
    base_delay=1.0,
    max_delay=60.0
)

# Retry function
@retry(max_attempts=3, backoff_factor=2.0)
def send_message(message):
    # Your code that may fail
    return result

# Use retry handler
result = handler.execute(
    func=send_message,
    args=[message],
    condition=RetryCondition.on_exception(NetworkError)
)
```

### Retry Strategies

- **FIXED_DELAY**: Fixed delay between retries
- **EXPONENTIAL_BACKOFF**: Exponential backoff delay
- **LINEAR_BACKOFF**: Linear backoff delay

---

## Error Recovery

### Recovery Strategies

```python
from dnhealth.util.recovery import (
    ErrorRecovery,
    RecoveryStrategy,
    recover_from_error
)

# Create recovery handler
recovery = ErrorRecovery()

# Add recovery strategy
recovery.add_strategy(
    error_type=NetworkError,
    strategy=RecoveryStrategy.RETRY,
    max_attempts=3
)

# Recover from error
try:
    result = risky_operation()
except Exception as e:
    recovered = recover_from_error(e, recovery)
    if recovered:
        result = recovered
    else:
        raise
```

### Recovery Strategies

- **RETRY**: Retry the operation
- **FALLBACK**: Use fallback value/function
- **SKIP**: Skip the operation
- **LOG_AND_CONTINUE**: Log error and continue

---

## Message Routing

### Message Router

```python
from dnhealth.util.routing import (
    MessageRouter,
    RoutingRule,
    MessageType
)

# Create router
router = MessageRouter()

# Add routing rules
router.add_rule(RoutingRule(
    pattern="ADT^A01",
    handler=handle_patient_admission,
    priority=1
))

router.add_rule(RoutingRule(
    pattern="ADT^A08",
    handler=handle_patient_update,
    priority=2
))

# Route message
result = router.route(message)

# Route by type
result = router.route_by_type(message, MessageType.HL7V2)
```

### Routing Features

- **Pattern Matching**: Support for message type patterns
- **Priority-Based**: Rules with priorities
- **Multiple Handlers**: Support for multiple handlers per pattern
- **Type-Specific Routing**: Route by message type

---

## Message Transformation

### Message Transformer

```python
from dnhealth.util.transformation import (
    MessageTransformer,
    TransformationRule
)

# Create transformer
transformer = MessageTransformer()

# Add transformation rules
transformer.add_rule(TransformationRule(
    name="normalize_dates",
    condition=lambda msg: msg.message_type == "ADT",
    transform_func=normalize_date_fields,
    priority=1
))

# Transform message
transformed = transformer.transform(message)
```

### Transformation Features

- **Conditional Transformation**: Transform based on conditions
- **Priority-Based**: Rules with priorities
- **Chain Transformations**: Multiple transformations in sequence
- **Version Conversion**: Convert between message versions

---

## Queue Management

### Message Queue

```python
from dnhealth.util.queue import (
    MessageQueue,
    QueueOrder,
    QueuedMessage
)

# Create queue
queue = MessageQueue(
    max_size=1000,
    order=QueueOrder.FIFO
)

# Enqueue message
queue.enqueue(message, priority=1)

# Dequeue message
message = queue.dequeue()

# Check queue status
is_empty = queue.is_empty()
size = queue.size()

# Peek at next message
next_message = queue.peek()
```

### Queue Features

- **FIFO/LIFO**: First-in-first-out or last-in-first-out
- **Priority Queue**: Priority-based ordering
- **Size Limits**: Configurable maximum size
- **Thread-Safe**: Thread-safe operations

---

## Database Integration

### Message Database

```python
from dnhealth.util.database import (
    MessageDatabase,
    MessageType as DBMessageType,
    DatabaseError
)

# Create database
db = MessageDatabase(
    connection_string="sqlite:///dnhealth.db"
)

# Store message
db.store_message(
    message=message,
    message_type=DBMessageType.HL7V2,
    metadata={"source": "hospital_a"}
)

# Retrieve message
message = db.get_message(message_id)

# Search messages
results = db.search_messages(
    message_type=DBMessageType.HL7V2,
    filters={"message_type": "ADT^A01"}
)

# Delete message
db.delete_message(message_id)
```

### Database Features

- **Multiple Backends**: SQLite, PostgreSQL, MySQL support
- **Message Storage**: Store HL7v2, HL7v3, and FHIR messages
- **Metadata Support**: Store additional metadata
- **Search Capabilities**: Search stored messages

---

## Memory Optimization

### Memory Optimization Tools

```python
from dnhealth.util.memory_optimization import (
    ObjectPool,
    WeakValueCache,
    MemoryEfficientList,
    cleanup_memory,
    get_memory_usage,
    MemoryMonitor
)

# Object pool for reuse
pool = ObjectPool(create_func=create_message, max_size=100)
message = pool.acquire()
pool.release(message)

# Weak value cache
cache = WeakValueCache(max_size=1000)
cache.set("key", large_object)
cached = cache.get("key")

# Memory-efficient list
efficient_list = MemoryEfficientList()
efficient_list.append(item)

# Cleanup memory
cleanup_memory()

# Get memory usage
usage = get_memory_usage()
print(f"Memory used: {usage.used_mb} MB")

# Monitor memory
monitor = MemoryMonitor()
monitor.start()
# ... operations ...
monitor.stop()
report = monitor.get_report()
```

### Memory Features

- **Object Pooling**: Reuse objects to reduce allocations
- **Weak References**: Automatic cleanup of unused objects
- **Memory Monitoring**: Track memory usage
- **Efficient Data Structures**: Memory-efficient collections

---

## Performance Profiling

### Performance Profiler

```python
from dnhealth.util.profiling import (
    PerformanceProfiler,
    profile_operation,
    time_function
)

# Create profiler
profiler = PerformanceProfiler()

# Profile operation
with profiler.profile("parse_message"):
    message = parse_hl7v2(text)

# Get profiling results
results = profiler.get_results()
for operation, stats in results.items():
    print(f"{operation}: {stats.duration_ms}ms, {stats.call_count} calls")

# Decorator for function profiling
@time_function
def process_message(msg):
    # Your code
    pass

# Profile specific operation
@profile_operation("message_processing")
def process_batch(messages):
    # Your code
    pass
```

### Profiling Features

- **Operation Timing**: Measure operation duration
- **Call Counting**: Count function calls
- **Memory Profiling**: Track memory usage during operations
- **Statistical Analysis**: Min, max, average, total statistics

---

## Audit Logging

### Audit Logger

```python
from dnhealth.util.audit import (
    AuditLogger,
    AuditEventType
)

# Create audit logger
audit_logger = AuditLogger(
    log_file="audit.log",
    format="json"
)

# Log audit events
audit_logger.log_event(
    event_type=AuditEventType.RESOURCE_ACCESS,
    resource_type="Patient",
    resource_id="123",
    user="doctor",
    action="read",
    result="success"
)

audit_logger.log_event(
    event_type=AuditEventType.RESOURCE_CREATE,
    resource_type="Observation",
    resource_id="456",
    user="nurse",
    action="create",
    result="success"
)

# Query audit logs
events = audit_logger.query_events(
    resource_type="Patient",
    user="doctor",
    start_time="2024-01-01",
    end_time="2024-01-31"
)
```

### Audit Event Types

- **RESOURCE_ACCESS**: Resource access events
- **RESOURCE_CREATE**: Resource creation events
- **RESOURCE_UPDATE**: Resource update events
- **RESOURCE_DELETE**: Resource deletion events
- **RESOURCE_READ**: Resource read events
- **PARSE_OPERATION**: Parsing operations
- **SERIALIZE_OPERATION**: Serialization operations
- **VALIDATION_OPERATION**: Validation operations
- **SEARCH_OPERATION**: Search operations
- **BATCH_OPERATION**: Batch operations
- **CACHE_OPERATION**: Cache operations
- **ERROR**: Error events
- **SYSTEM_EVENT**: System events

---

## I/O Utilities

### File I/O

```python
from dnhealth.util.io import (
    read_text_file,
    write_text_file,
    read_json_file,
    write_json_file,
    read_xml_file,
    write_xml_file
)

# Read text file
content = read_text_file("message.hl7")

# Write text file
write_text_file("output.hl7", content)

# Read JSON file
data = read_json_file("config.json")

# Write JSON file
write_json_file("output.json", data, indent=2)

# Read XML file
xml_data = read_xml_file("message.xml")

# Write XML file
write_xml_file("output.xml", xml_data, pretty=True)
```

### I/O Features

- **Text Files**: Read/write text files with encoding support
- **JSON Files**: Read/write JSON with validation
- **XML Files**: Read/write XML with pretty printing
- **Error Handling**: Comprehensive error handling

---

## Network Utilities

### File Download

```python
from dnhealth.util.net import download_file, download_with_cache

# Download file
content = download_file(
    url="https://example.com/test-data.hl7",
    timeout=30,
    retries=3
)

# Download with caching
cached_content = download_with_cache(
    url="https://example.com/test-data.hl7",
    cache_dir=Path("./cache"),
    timeout=30
)
```

### Network Features

- **Retry Logic**: Automatic retry on failure
- **Caching**: Cache downloaded files
- **Timeout Support**: Configurable timeouts
- **Error Handling**: Comprehensive error handling

---

## Documentation Generator

### API Documentation Generator

```python
from dnhealth.util.documentation_generator import APIDocumentationGenerator

# Create generator
generator = APIDocumentationGenerator(
    source_dir="./src/dnhealth",
    output_dir="./docs/api"
)

# Generate documentation
generator.generate()

# Generate for specific module
generator.generate_module("dnhealth.dnhealth_fhir")

# Generate for specific class
generator.generate_class("dnhealth.dnhealth_fhir.resources.Patient")
```

### Documentation Features

- **Module Documentation**: Extract module docstrings
- **Class Documentation**: Extract class docstrings
- **Function Documentation**: Extract function signatures and docstrings
- **Cross-References**: Generate cross-references between modules
- **Format Support**: Multiple output formats (Markdown, HTML, etc.)

---

## Official Validation

### Official HL7/FHIR Validation

```python
from dnhealth.validation import (
    validate_hl7v2_tables_against_official,
    validate_hl7v3_codesystems_against_official,
    validate_valuesets_against_official,
    validate_profiles_against_official,
    validate_search_parameters_against_official,
    validate_extensions_against_official,
    run_official_test_cases,
    validate_internationalization,
    run_all_official_validations
)

# Validate HL7v2 tables
result = validate_hl7v2_tables_against_official()

# Validate HL7v3 code systems
result = validate_hl7v3_codesystems_against_official()

# Validate FHIR value sets
result = validate_valuesets_against_official()

# Validate FHIR profiles
result = validate_profiles_against_official()

# Validate search parameters
result = validate_search_parameters_against_official()

# Validate extensions
result = validate_extensions_against_official()

# Run official test cases
results = run_official_test_cases()

# Validate internationalization
result = validate_internationalization()

# Run all validations
results = run_all_official_validations()
```

### Validation Features

- **Official Compliance**: Validate against official HL7/FHIR specifications
- **Comprehensive Coverage**: Validate tables, code systems, value sets, profiles
- **Test Case Execution**: Run official test cases
- **Internationalization**: Validate i18n support

---

*For more information, see the [Main Wiki](Home.md)*
