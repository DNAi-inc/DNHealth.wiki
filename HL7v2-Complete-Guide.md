# HL7 v2.x Complete Guide

## Overview

DNHealth provides comprehensive support for HL7 v2.x messages, including parsing, serialization, validation, and advanced processing features.

## Table of Contents

1. [Basic Usage](#basic-usage)
2. [Message Structure](#message-structure)
3. [Table Definitions](#table-definitions)
4. [Message Processing](#message-processing)
5. [Advanced Features](#advanced-features)
6. [Validation](#validation)
7. [CLI Tool](#cli-tool)

---

## Basic Usage

### Parsing Messages

```python
from dnhealth.dnhealth_hl7v2.parser import parse_hl7v2

message_text = """MSH|^~\\&|SendingApp|SendingFacility|ReceivingApp|ReceivingFacility|20240101120000||ADT^A01|12345|P|2.5\r
PID|||123456^^^MRN||DOE^JOHN||19800101|M\r"""

message = parse_hl7v2(message_text)
```

### Accessing Message Elements

```python
# Access segments
msh_segment = message.segments["MSH"][0]
pid_segment = message.segments["PID"][0]

# Access fields
message_type = msh_segment.field(9).value  # ADT^A01
patient_id = pid_segment.field(3).component(1).value  # 123456

# Access components
patient_name = pid_segment.field(5).component(1).value  # DOE
patient_given_name = pid_segment.field(5).component(2).value  # JOHN

# Access subcomponents
# Field format: component^component^component&subcomponent
```

### Serializing Messages

```python
from dnhealth.dnhealth_hl7v2.serializer import serialize_hl7v2

serialized = serialize_hl7v2(message)
```

---

## Message Structure

### Segments

HL7v2 messages consist of segments separated by carriage return characters (`\r`).

```python
# Get all segments of a type
pid_segments = message.segments["PID"]

# Get first segment of a type
pid = message.segments["PID"][0]

# Iterate over all segments
for segment in message.segments.values():
    for seg_instance in segment:
        print(seg_instance.name)
```

### Fields

Fields are separated by pipe characters (`|`) within segments.

```python
# Access field by index (1-based)
field_3 = segment.field(3)

# Access field value
field_value = segment.field(3).value

# Check if field exists
if segment.field(5).is_present():
    name = segment.field(5).value
```

### Components

Components are separated by caret characters (`^`) within fields.

```python
# Access component by index (1-based)
component_1 = field.component(1)

# Access component value
component_value = field.component(1).value

# Iterate over components
for i in range(1, field.component_count() + 1):
    comp = field.component(i)
    if comp.is_present():
        print(comp.value)
```

### Subcomponents

Subcomponents are separated by ampersand characters (`&`) within components.

```python
# Access subcomponent by index (1-based)
subcomponent_1 = component.subcomponent(1)

# Access subcomponent value
subcomponent_value = component.subcomponent(1).value
```

### Repetitions

Fields can have multiple repetitions separated by tilde characters (`~`).

```python
# Access repetition by index (0-based)
repetition_0 = field.repetition(0)
repetition_1 = field.repetition(1)

# Iterate over repetitions
for rep in field.repetitions():
    print(rep.value)
```

### Escape Sequences

DNHealth handles all HL7v2 escape sequences:
- `\F\` - Field separator
- `\S\` - Component separator
- `\T\` - Subcomponent separator
- `\R\` - Repetition separator
- `\E\` - Escape character
- `\.br\` - Line break
- `\.sp\` - Space
- `\.in\` - Indent
- `\.ti\` - Tab indent
- `\.ce\` - Center
- `\.sk\` - Skip
- `\.fi\` - Fill
- `\.nf\` - New field

---

## Table Definitions

### Accessing Tables

```python
from dnhealth.dnhealth_hl7v2.tables import get_table, get_table_code

# Get table definition
table_0001 = get_table("0001")  # Administrative Sex

# Get specific code from table
code_info = get_table_code("0001", "M")  # Male

# Check if code exists in table
is_valid = code_info is not None
```

### Table Validation

```python
from dnhealth.dnhealth_hl7v2.tables import validate_table_code

# Validate code against table
is_valid = validate_table_code("0001", "M")  # True
is_valid = validate_table_code("0001", "X")  # False
```

### Available Tables

DNHealth includes **618 table definitions** covering:
- Administrative tables (0001-0099)
- Patient administration tables (0100-0199)
- Order entry tables (0200-0299)
- Financial tables (0300-0399)
- And many more...

---

## Message Processing

### Batch Messages

```python
from dnhealth.dnhealth_hl7v2.batch import parse_batch_message, create_batch_message

# Parse batch message
batch = parse_batch_message(batch_text)

# Access batch header
batch_header = batch.batch_header_segment

# Access messages in batch
for message in batch.messages:
    process_message(message)

# Create batch message
batch_message = create_batch_message(messages, batch_id="BATCH001")
```

### ACK Processing

```python
from dnhealth.dnhealth_hl7v2.ack import generate_ack, parse_ack

# Generate acknowledgment
ack_message = generate_ack(
    original_message=message,
    ack_code="AA",  # Application Accept
    application_response="Message processed successfully"
)

# Parse acknowledgment
ack = parse_ack(ack_message)
ack_code = ack.ack_code  # AA, AE, AR
```

### Message Correlation

```python
from dnhealth.dnhealth_hl7v2.correlation import correlate_messages

# Correlate related messages
correlated = correlate_messages([message1, message2, message3])

# Access correlated groups
for group in correlated:
    print(f"Group: {group.id}")
    for msg in group.messages:
        print(f"  Message: {msg.message_type}")
```

### Query Support

```python
from dnhealth.dnhealth_hl7v2.query import create_query, parse_query_response

# Create query message
query = create_query(
    query_type="QBP",
    query_id="Q001",
    parameters={"PID.3": "123456"}
)

# Parse query response
response = parse_query_response(query_response_message)
results = response.results
```

---

## Advanced Features

### Streaming Parser

For large message files, use the streaming parser:

```python
from dnhealth.dnhealth_hl7v2.streaming_parser import StreamingParser

parser = StreamingParser()

# Parse file stream
with open("large_messages.hl7", "r") as f:
    for message in parser.parse_file(f):
        process_message(message)

# Parse string stream
for message in parser.parse_string(large_message_string):
    process_message(message)
```

### JSON Codec

Convert messages to/from JSON:

```python
from dnhealth.dnhealth_hl7v2.jsoncodec import to_json, from_json

# Convert to JSON
json_data = to_json(message)

# Convert from JSON
message = from_json(json_data)
```

### FTP Integration

```python
from dnhealth.dnhealth_hl7v2.ftp import FTPClient

# Create FTP client
ftp = FTPClient(
    host="ftp.example.com",
    username="user",
    password="pass"
)

# Send message
ftp.send_message(message, remote_path="/incoming/message.hl7")

# Receive messages
for message in ftp.receive_messages("/incoming/"):
    process_message(message)
```

### Parallel Processing

```python
from dnhealth.dnhealth_hl7v2.parallel import process_messages_parallel

# Process multiple messages in parallel
results = process_messages_parallel(
    messages=[msg1, msg2, msg3],
    processor=process_message,
    max_workers=4
)
```

### Message Diffing

```python
from dnhealth.dnhealth_hl7v2.diff import diff_messages

# Compare two messages
differences = diff_messages(message1, message2)

# Access differences
for diff in differences:
    print(f"Segment: {diff.segment_name}")
    print(f"Field: {diff.field_index}")
    print(f"Old Value: {diff.old_value}")
    print(f"New Value: {diff.new_value}")
```

### Message Merging

```python
from dnhealth.dnhealth_hl7v2.merge import merge_messages

# Merge multiple messages
merged = merge_messages([message1, message2, message3])

# Merged message contains all unique segments from all messages
```

### Version Support

```python
from dnhealth.dnhealth_hl7v2.version_utils import get_version, set_version

# Get message version
version = get_version(message)  # "2.5", "2.9.1", etc.

# Set message version
set_version(message, "2.9.1")
```

---

## Validation

### Structural Validation

```python
from dnhealth.dnhealth_hl7v2.message_validation import validate_message

# Validate message structure
errors = validate_message(message)

if errors:
    for error in errors:
        print(f"Error: {error}")
else:
    print("Message is valid")
```

### Segment Validation

```python
from dnhealth.dnhealth_hl7v2.segment_validation import validate_segment

# Validate segment against definition
errors = validate_segment(pid_segment)

# Check required fields
if errors:
    print("Segment validation failed")
```

### Table Code Validation

```python
from dnhealth.dnhealth_hl7v2.tables import validate_table_code

# Validate code in field against table
gender_code = pid_segment.field(8).value
is_valid = validate_table_code("0001", gender_code)  # Administrative Sex table
```

### Specification Compliance

```python
from dnhealth.dnhealth_hl7v2.specification_compliance import check_compliance

# Check compliance with HL7 specification
compliance_result = check_compliance(message)

if compliance_result.is_compliant:
    print("Message is compliant")
else:
    print(f"Compliance issues: {compliance_result.issues}")
```

---

## CLI Tool

### Basic Commands

```bash
# Pretty-print message
hl7v2tool pretty message.hl7

# Convert to JSON
hl7v2tool json message.hl7 > message.json

# Validate message
hl7v2tool validate message.hl7

# Round-trip test
hl7v2tool roundtrip message.hl7
```

### Advanced Options

```bash
# Specify version
hl7v2tool pretty message.hl7 --version 2.9.1

# Output format
hl7v2tool json message.hl7 --format pretty

# Validation level
hl7v2tool validate message.hl7 --level strict
```

---

## Best Practices

1. **Always validate messages** before processing
2. **Use streaming parser** for large files
3. **Handle escape sequences** properly
4. **Check field presence** before accessing
5. **Use table validation** for coded values
6. **Implement error handling** for parsing failures
7. **Log messages** for audit trails

---

*For more information, see the [Main Wiki](Home.md)*
